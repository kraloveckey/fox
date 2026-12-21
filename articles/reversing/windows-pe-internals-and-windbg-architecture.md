# Windows PE32+ Anatomy, PEB/TEB, Kernel Call Path & WinDbg Reference

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Reversing & Binary Architecture / Windows` · **Reading Time:** `~5 min`  
> **Topics:** `pe32-plus`, `iat-eat`, `peb-teb`, `ntdll-syscalls`, `eprocess`, `kernel-callbacks`, `irp-ioctl`, `windbg`  
>
> Deep architectural reference for Windows binaries and internals: PE32+ headers & Data Directories, PEB/TEB runtime structures, the Win32-to-ntoskrnl syscall & IRP path, documented kernel notification callbacks, and essential WinDbg inspection commands.

---

## Overview

- [1. Portable Executable (`PE32+`) Format Anatomy](#1-portable-executable-pe32-format-anatomy)
  - [Critical Data Directories](#critical-data-directories)
- [2. Process Environment Block (`PEB`) & Thread Environment Block (`TEB`)](#2-process-environment-block-peb--thread-environment-block-teb)
- [3. Windows User-Mode to Kernel-Mode Call Path](#3-windows-user-mode-to-kernel-mode-call-path)
  - [Kernel Executive Structures & Driver Telemetry Callbacks](#kernel-executive-structures--driver-telemetry-callbacks)
- [4. `WinDbg` Debugging & Crash-Dump Analysis Reference](#4-windbg-debugging--crash-dump-analysis-reference)
  - [Symbol Configuration](#symbol-configuration)
  - [Essential `WinDbg` Commands (User-Mode & Kernel-Mode)](#essential-windbg-commands-user-mode--kernel-mode)

---

## 1. Portable Executable (`PE32+`) Format Anatomy

Windows executables (`.exe`), dynamic-link libraries (`.dll`), and kernel drivers (`.sys`) all share the **Portable Executable (PE)** format (`PE32` for x86, `PE32+` for x64).

```text
Offset 0x0000
┌────────────────────────────────────────────────────────┐
│ IMAGE_DOS_HEADER ("MZ" = 0x5A4D)                       │ ──► e_lfanew (Offset 0x3C) points to NT Headers
├────────────────────────────────────────────────────────┤
│ DOS Stub ("This program cannot be run in DOS mode.")   │
├────────────────────────────────────────────────────────┤
│ IMAGE_NT_HEADERS64 ("PE\0\0" = 0x00004550)             │
│  ├── IMAGE_FILE_HEADER (Machine, NumberOfSections...)  │
│  └── IMAGE_OPTIONAL_HEADER64                           │
│       ├── AddressOfEntryPoint, ImageBase, Subsystem    │
│       ├── DllCharacteristics (DYNAMIC_BASE/ASLR, NX)   │
│       └── DataDirectory[16] (Export, Import, Reloc...) │
├────────────────────────────────────────────────────────┤
│ IMAGE_SECTION_HEADER Array                             │
│  ├── .text   (Executable code, IMAGE_SCN_MEM_EXECUTE)  │
│  ├── .rdata  (Read-only data, Import/Export tables)    │
│  ├── .data   (Initialized mutable globals)             │
│  ├── .pdata  (x64 Exception handling unwind info)      │
│  ├── .rsrc   (Icons, manifests, version info)          │
│  └── .reloc  (Base relocation fixups for ASLR)         │
└────────────────────────────────────────────────────────┘
```

### Critical Data Directories

| Index | Directory Entry | Role in Execution & Analysis |
| :---: | :--- | :--- |
| `0` | **Export Directory (`EAT`)** | Functions exported by a DLL (`Name`, `Ordinal`, `RVA` – or forwarder string like `NTDLL.RtlAllocHeap`) |
| `1` | **Import Directory (`ILT` / `IAT`)** | External DLL dependencies; Windows loader resolves API addresses into the **Import Address Table (`IAT`)** at load time |
| `4` | **Security Directory** | Authenticode PKCS#7 digital signature (uses raw file offset rather than RVA) |
| `5` | **Base Relocation Table (`.reloc`)** | List of absolute pointer offsets adjusted when ASLR loads the image away from its preferred `ImageBase` |
| `9` | **TLS Directory** | Thread Local Storage initialization callbacks (executed *before* `AddressOfEntryPoint` – always inspect during malware triage!) |
| `12` | **IAT Directory** | Direct pointer and size of the runtime Import Address Table |

---

## 2. Process Environment Block (`PEB`) & Thread Environment Block (`TEB`)

Every user-mode Windows process has a **`PEB`** structure mapped in user space (pointed to on x64 by `GS:[0x60]`), and every thread has a **`TEB`** (`GS:[0x30]`):

| Structure & Field | Offset (x64) | Significance |
| :--- | :---: | :--- |
| `PEB.BeingDebugged` | `+0x002` | `1` when a user-mode debugger is attached (`IsDebuggerPresent()` reads this byte directly) |
| `PEB.ImageBaseAddress` | `+0x010` | Base virtual address of the main executable image |
| `PEB.Ldr` (`_PEB_LDR_DATA`) | `+0x018` | Doubly linked lists of all loaded DLL modules (`InLoadOrderModuleList`, `InMemoryOrderModuleList`, `InInitializationOrderModuleList`) |
| `PEB.ProcessParameters` | `+0x020` | `_RTL_USER_PROCESS_PARAMETERS` holding `ImagePathName`, `CommandLine`, `CurrentDirectory`, and `Environment` |
| `TEB.ThreadLocalStoragePointer` | `+0x058` | Per-thread TLS array pointer |
| `TEB.LastErrorValue` | `+0x068` | Backing field for `GetLastError()` |

---

## 3. Windows User-Mode to Kernel-Mode Call Path

```text
User Application
   │  Calls documented Win32 API: CreateFileW(...)
   ▼
kernel32.dll / KernelBase.dll
   │  Validates Win32 flags, converts DOS path ("C:\...") to NT path ("\??\C:\...")
   ▼
ntdll.dll (Lowest User-Mode Layer)
   │  Loads System Service Number (SSN) into EAX, executes `syscall` instruction
   ═══════════════════════ Ring 3 / Ring 0 Boundary ═══════════════════════
ntoskrnl.exe (KiSystemCall64)
   │  Looks up SSN in System Service Descriptor Table (KeServiceDescriptorTable / SSDT)
   ▼
NtCreateFile (Executive Subsystem: I/O Manager, Object Manager, Security Reference Monitor)
   │  Builds I/O Request Packet (IRP_MJ_CREATE) and dispatches through File System Minifilter Stack
   ▼
FilterManager (FltMgr.sys) ──► Security/AV Minifilters ──► NTFS.sys ──► Storage Stack
```

### Kernel Executive Structures & Driver Telemetry Callbacks

Legitimate endpoint security drivers (and crash-dump debugging) rely on documented kernel structures and notification routines:
- **`_EPROCESS`**: Kernel representation of a process (`UniqueProcessId`, `ActiveProcessLinks` doubly linked list, `Token` `_EX_FAST_REF`, `Protection` PPL level, `SeAuditProcessCreationInfo`).
- **Documented Kernel Callbacks**:
  - `PsSetCreateProcessNotifyRoutineEx` (process creation/termination telemetry)
  - `PsSetCreateThreadNotifyRoutine` (thread creation telemetry)
  - `PsSetLoadImageNotifyRoutine` (PE/DLL/driver image mapping telemetry)
  - `ObRegisterCallbacks` (pre/post handle creation & duplication filtering)
  - `CmRegisterCallbackEx` (Registry operation filtering)
  - `FltRegisterFilter` (File-system minifilter I/O inspection)

---

## 4. `WinDbg` Debugging & Crash-Dump Analysis Reference

### Symbol Configuration

```text
# Configure Microsoft public symbol server with local cache in WinDbg
.symfix C:\Symbols
.reload /f
```

### Essential `WinDbg` Commands (User-Mode & Kernel-Mode)

| Command | Purpose |
| :--- | :--- |
| `lm` / `lmvm <module>` | List loaded modules and detailed version/timestamp/path metadata |
| `!peb` / `!teb` | Formatted dump of the current process's PEB (loaded DLLs, command line, env) or thread's TEB |
| `!dh <BaseAddr>` | Dump complete PE headers, Data Directories, and Section Headers of a loaded image |
| `dt nt!_PEB` / `dt nt!_EPROCESS <addr>` | Display exact C struct layout and field offsets from PDB symbols |
| `k` / `kp` / `kv` | Display current thread's call stack backtrace |
| `~* k` | Dump call stacks across all threads in a user-mode process |
| `u <addr> L15` / `uf <symbol>` | Unassemble 15 instructions at address / unassemble entire function |
| `db` / `dd` / `dq` / `da` / `du <addr>` | Dump memory as bytes, dwords, qwords, ASCII string, or UTF-16 Unicode string |
| `bp kernelbase!CreateFileW` | Software breakpoint on an API symbol |
| `ba w4 <addr>` | Hardware breakpoint triggering on a 4-byte memory write |
| `!process 0 0` / `!process <addr> 7` | *(Kernel)* List all active processes or inspect full threads/handles of a process |
| `!drvobj \Driver\<Name> 7` | *(Kernel)* Inspect a kernel driver object and its `MajorFunction` IRP dispatch table |
| `!analyze -v` | Automated root-cause exception or BSOD bugcheck analysis |

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
