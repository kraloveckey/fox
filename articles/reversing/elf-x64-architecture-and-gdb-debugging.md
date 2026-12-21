# Linux ELF64 Internals, x86-64 Calling Conventions, Mitigations & GDB Debugging

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Reversing & Binary Architecture / Linux` · **Reading Time:** `~6 min`  
> **Topics:** `elf64`, `x86-64-abi`, `plt-got`, `checksec`, `nx-pie-relro-canary`, `gdb`, `readelf`, `objdump`  
>
> Architectural guide to Linux 64-bit ELF binaries: virtual memory layout, sections vs segments, System V AMD64 registers & stack frames, modern compiler mitigations (`NX`, `Canaries`, `PIE`, `Full RELRO`, `CET`), and static/dynamic debugging with `readelf`, `objdump`, and `gdb`.

---

## Overview

- [1. ELF64 Binary Anatomy](#1-elf64-binary-anatomy)
  - [Key ELF Inspection Commands](#key-elf-inspection-commands)
- [2. x86-64 Registers & System V AMD64 Calling Convention](#2-x86-64-registers--system-v-amd64-calling-convention)
  - [Stack Frame Layout During a Function Call](#stack-frame-layout-during-a-function-call)
- [3. Binary Compiler Mitigations (`checksec`)](#3-binary-compiler-mitigations-checksec)
- [4. `GDB` Dynamic Debugging Reference](#4-gdb-dynamic-debugging-reference)

---

## 1. ELF64 Binary Anatomy

The **Executable and Linkable Format (ELF)** is the standard binary container on Linux for executables, shared libraries (`.so`), core dumps, and relocatable object files (`.o`). An ELF file provides two dual views of the same bytes:
- **Section Headers** (used by static linkers and debuggers like `objdump`, `gdb`)
- **Program Headers / Segments** (used by the OS kernel loader and `ld-linux.so` at runtime to map memory pages)

```text
High Virtual Addresses
┌──────────────────────────────────────────┐
│ Kernel Space                             │
├──────────────────────────────────────────┤ 0x00007fffffffffff
│ Stack (grows downward ↓, RW-, NX)        │ Local variables, saved RBP, return addresses, argv/envp
├──────────────────────────────────────────┤
│ Shared Libraries & mmap() regions        │ libc.so.6, ld-linux-x86-64.so.2 (ASLR randomized)
├──────────────────────────────────────────┤
│ Heap (grows upward ↑, RW-, NX)           │ brk() / sbrk() / malloc() arenas
├──────────────────────────────────────────┤
│ .bss   (Uninitialized globals, RW-)      │ Zero-initialized at load time
│ .data  (Initialized globals, RW-)        │ Mutable global/static variables
│ .got / .got.plt (Global Offset Table)    │ Resolved runtime pointers (RO under Full RELRO)
├──────────────────────────────────────────┤
│ .rodata (Read-only constants, R--)       │ String literals, jump tables
│ .plt / .text (Executable code, R-X)      │ Machine instructions & dynamic stub trampolines
│ ELF Header & Program Headers             │ Magic: 7F 45 4C 46 ("\x7fELF")
└──────────────────────────────────────────┘
Low Virtual Addresses
```

### Key ELF Inspection Commands

```shell
# Identify architecture, linking mode (dynamically vs statically linked), BuildID, and strip state
file ./target_binary

# Inspect ELF Header, Program Segments (-l), Sections (-S), Dynamic tags (-d), and Symbols (-s)
readelf -h -l -S ./target_binary
readelf -d ./target_binary
readelf -Ws ./target_binary | head -n 40

# Disassemble executable sections using clean Intel assembly syntax
objdump -d -M intel ./target_binary | less

# Extract printable ASCII and UTF-16LE strings with section file offsets
strings -a -t x ./target_binary | head -n 40
strings -el ./target_binary | head -n 20
```

---

## 2. x86-64 Registers & System V AMD64 Calling Convention

On 64-bit Linux (`System V AMD64 ABI`), integer and pointer arguments are passed in registers before spilling onto the stack:

| Role | Register(s) | Preservation Rule |
| :--- | :--- | :--- |
| **Arguments 1 → 6** | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` | Caller-saved (volatile) |
| **Floating-Point Args 1 → 8** | `XMM0` – `XMM7` | Caller-saved |
| **Return Value** | `RAX` (and `RDX` for 128-bit returns) | Caller-saved |
| **Syscall Number (Linux `syscall`)** | `RAX` (args in `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9`) | Kernel clobbers `RCX` & `R11` |
| **Stack Pointer** | `RSP` (must be 16-byte aligned before `CALL`) | Callee-saved |
| **Frame / Base Pointer** | `RBP` | Callee-saved (non-volatile) |
| **General Callee-Saved** | `RBX`, `R12`, `R13`, `R14`, `R15` | Must be restored by callee before `RET` |
| **Instruction Pointer** | `RIP` | Updated by `CALL` / `RET` / jumps |

### Stack Frame Layout During a Function Call

```text
Higher Addresses
┌────────────────────────────────────┐
│ Caller's Frame & Arg 7+ (if any)   │
├────────────────────────────────────┤
│ Saved Return Address (pushed CALL) │  ◄── [RBP + 8]
├────────────────────────────────────┤
│ Saved Caller RBP (push rbp)        │  ◄── RBP points here
├────────────────────────────────────┤
│ Stack Canary (fs:0x28, if enabled) │  ◄── [RBP - 8]
├────────────────────────────────────┤
│ Local Variables & Buffers          │  ◄── [RBP - 16 ... RSP]
└────────────────────────────────────┘  ◄── RSP points here
Lower Addresses
```

---

## 3. Binary Compiler Mitigations (`checksec`)

Modern toolchains (`gcc` / `clang`) enforce layered compile-time and link-time defenses to prevent memory corruption bugs from becoming exploitable:

| Mitigation | Compiler Flag | What It Protects |
| :--- | :--- | :--- |
| **NX (No-eXecute / DEP)** | Default (`-z noexecstack`) | Marks stack and heap memory pages non-executable (`PT_GNU_STACK` = `RW-`) |
| **Stack Canary** | `-fstack-protector-strong` | Places a random secret cookie (`fs:0x28`) before saved `RBP`/`RIP`; aborts via `__stack_chk_fail` if altered |
| **PIE (Position-Independent Executable)** | `-fPIE -pie` | Allows the kernel's ASLR to randomize the main binary's base load address on every execution |
| **Full RELRO** | `-Wl,-z,relro,-z,now` | Resolves all dynamic symbols at startup and marks the entire Global Offset Table (`.got`) **Read-Only** |
| **FORTIFY_SOURCE** | `-D_FORTIFY_SOURCE=3 -O2` | Replaces unsafe libc calls (`memcpy`, `strcpy`, `sprintf`) with bounds-checked variants when buffer sizes are known |
| **CFI / CET (`IBT` & Shadow Stack)** | `-fcf-protection=full` | Hardware-assisted Control-Flow Enforcement verifying indirect jump/call targets (`endbr64`) and return addresses |

```shell
# Verify binary mitigations using checksec or pwn checksec
checksec --file=./target_binary
```

---

## 4. `GDB` Dynamic Debugging Reference

```shell
# Launch GDB quietly with Intel disassembly flavor
gdb -q -ex "set disassembly-flavor intel" ./target_binary
```

| GDB Command | Purpose |
| :--- | :--- |
| `info functions` / `disassemble main` | List symbols and disassemble a specific function |
| `break main` / `break *0x4011a4` | Set breakpoint by symbol name or exact virtual address |
| `watch *0x7fffffffe120` / `rwatch ...` | Hardware write/read watchpoint pausing execution whenever memory changes |
| `catch syscall execve` | Break whenever the process invokes a specific Linux system call |
| `run arg1 arg2` / `start` | Start program (`start` places a temporary breakpoint at `main` and runs) |
| `ni` / `si` | Step **Next Instruction** (step over `CALL`) / **Step Instruction** (step into `CALL`) |
| `continue` (`c`) / `finish` | Resume execution / run until current function returns and print return value |
| `info registers` (`i r`) | Display all general-purpose CPU registers and `EFLAGS` |
| `info proc mappings` | Display all virtual memory mappings and page permissions of the debugged process |
| `bt` / `frame 2` | Print call-stack backtrace across frames / switch active frame context |
| `x/20gx $rsp` | Examine 20 giant-words (8-byte hex values) starting at `$rsp` |
| `x/10i $rip` | Examine next 10 machine instructions starting at `$rip` |
| `x/s 0x402010` | Print null-terminated ASCII string at address |

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
