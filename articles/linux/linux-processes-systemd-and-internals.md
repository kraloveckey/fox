# Linux Processes, /proc Internals, Systemd Sandboxing & Capabilities

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Linux / Intermediate Architecture` · **Reading Time:** `~6 min`  
> **Topics:** `procfs`, `strace`, `lsof`, `signals`, `systemd`, `journalctl`, `shared-libraries`, `linux-capabilities`  
>
> Intermediate deep dive into Linux runtime internals: inspecting `/proc/<pid>/`, tracing syscalls with `strace`, `systemd` unit administration & security sandboxing, dynamic linker resolution (`ld.so`), and the Linux Capabilities model.

---

## Overview

- [1. Process Architecture & the `/proc` Virtual Filesystem](#1-process-architecture--the-proc-virtual-filesystem)
  - [Practical Process Inspection Commands](#practical-process-inspection-commands)
  - [Tracing System Calls & Library Calls (`strace` & `ltrace`)](#tracing-system-calls--library-calls-strace--ltrace)
- [2. Signals, Job Control & Process States](#2-signals-job-control--process-states)
- [3. `systemd` Services, Timers & Sandboxing](#3-systemd-services-timers--sandboxing)
  - [Managing & Auditing Units](#managing--auditing-units)
  - [Querying Structured Logs with `journalctl`](#querying-structured-logs-with-journalctl)
  - [Hardening `systemd` Units (`systemd-analyze security`)](#hardening-systemd-units-systemd-analyze-security)
- [4. Shared Libraries & Dynamic Linking (`ld.so`)](#4-shared-libraries--dynamic-linking-ldso)
- [5. Linux Capabilities Security Model](#5-linux-capabilities-security-model)

---

## 1. Process Architecture & the `/proc` Virtual Filesystem

On Linux, every running process and thread is represented in the kernel by a `task_struct` and exposed in real time under `/proc/<pid>/`.

```text
/proc/<pid>/
├── cmdline      # Null-separated command-line arguments passed to execve()
├── exe          # Symbolic link to the actual executed binary on disk (shows '(deleted)' if unlinked)
├── cwd          # Symbolic link to the process's current working directory
├── environ      # Initial environment variables at process creation (null-separated)
├── status       # Human-readable UIDs (Real/Effective/Saved), capabilities bitmasks, VmRSS, threads
├── maps         # Virtual memory regions, permissions (r-xp, rw-p), and mapped shared libraries
├── fd/          # Open file descriptors (0=stdin, 1=stdout, 2=stderr, sockets, pipes, files)
├── cgroup       # Control group hierarchy membership
└── ns/          # Namespace pointers (mnt, pid, net, ipc, uts, user, cgroup)
```

### Practical Process Inspection Commands

```shell
# Full process tree with PID, user, arguments, and parent-child hierarchy
ps auxwf

# Custom ps columns: PID, PPID, real/effective user, state, elapsed time, and command
ps -eo pid,ppid,ruid,euid,user,stat,etime,args --sort=pid

# Inspect a specific process's /proc metadata cleanly
tr '\0' ' ' < /proc/<pid>/cmdline; echo
tr '\0' '\n' < /proc/<pid>/environ
ls -la /proc/<pid>/exe /proc/<pid>/cwd /proc/<pid>/fd/

# List all open files, UNIX sockets, and network connections held by a process
sudo lsof -p <pid>

# Identify processes holding open deleted binaries or unlinked log files
sudo lsof +L1
```

### Tracing System Calls & Library Calls (`strace` & `ltrace`)

```shell
# Trace file-related syscalls of a command and follow child processes (-f)
strace -f -e trace=file,process -s 256 ./my_service --check-config

# Attach to a running daemon PID and summarize syscall latency and error counts
sudo strace -c -p <pid>

# Trace dynamic library calls (e.g., getenv, strcmp, SSL_write)
ltrace -s 128 ./binary
```

---

## 2. Signals, Job Control & Process States

| State | Meaning | Common Cause |
| :---: | :--- | :--- |
| `R` | Running or runnable (on run queue) | Active CPU execution |
| `S` | Interruptible sleep | Waiting for socket/pipe/timer event |
| `D` | Uninterruptible sleep | Waiting on kernel disk/NFS block I/O (ignores `SIGKILL` until I/O returns) |
| `T` | Stopped | Paused via `SIGSTOP` / `Ctrl+Z` or attached debugger (`ptrace`) |
| `Z` | Zombie (defunct) | Terminated, waiting for parent process to read exit status via `wait()` |

| Signal | Number | Behavior |
| :--- | :---: | :--- |
| `SIGHUP` | `1` | Terminal hangup; conventionally tells daemons (`nginx`, `sshd`) to reload config |
| `SIGINT` | `2` | Interactive interrupt (`Ctrl+C`) |
| `SIGTERM` | `15` | Graceful termination request (default of `kill <pid>`) – can be caught for cleanup |
| `SIGKILL` | `9` | Immediate kernel termination (`kill -9 <pid>`) – cannot be caught or ignored |
| `SIGSTOP` / `SIGCONT` | `19` / `18` | Pause / resume execution |

---

## 3. `systemd` Services, Timers & Sandboxing

### Managing & Auditing Units

```shell
# List all active services and their states
systemctl list-units --type=service --state=running

# Inspect the full unit definition (including drop-in overrides) and load path
systemctl cat nginx.service
systemctl status nginx.service

# List all scheduled systemd timers with next/last trigger timestamps
systemctl list-timers --all

# Check traditional cron schedules across system and user crontabs
ls -la /etc/crontab /etc/cron.* /var/spool/cron/crontabs/
```

### Querying Structured Logs with `journalctl`

```shell
# Follow live logs of a specific unit
journalctl -u ssh.service -f

# Filter logs by time window and priority (err and higher: 0..3)
journalctl --since "2 hours ago" -p err..emerg

# Show kernel ring buffer messages from the current boot (equivalent to dmesg)
journalctl -k -b 0

# Output logs as JSON for automated parsing
journalctl -u nginx.service -n 50 -o json | jq .
```

### Hardening `systemd` Units (`systemd-analyze security`)

`systemd` provides built-in namespace, capability, and syscall sandboxing directives for services:

```shell
# Score the exposure level of all running services (0.0 SAFE -> 10.0 UNSAFE)
systemd-analyze security

# Detailed security exposure breakdown for a specific service
systemd-analyze security nginx.service
```

Example hardened service unit (`/etc/systemd/system/webapp.service`):

```ini
[Unit]
Description=Internal Web Application
After=network-online.target

[Service]
User=webapp
Group=webapp
WorkingDirectory=/opt/webapp
ExecStart=/opt/webapp/bin/server --port 8080
Restart=on-failure

# Sandboxing & privilege containment
NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
SystemCallArchitectures=native
SystemCallFilter=@system-service

[Install]
WantedBy=multi-user.target
```

---

## 4. Shared Libraries & Dynamic Linking (`ld.so`)

When a dynamically linked ELF executable starts, the Linux dynamic linker (`/lib64/ld-linux-x86-64.so.2`) resolves required `.so` libraries in strict precedence order:

1. `DT_RPATH` embedded in the binary (if `DT_RUNPATH` is absent)
2. `LD_LIBRARY_PATH` environment variable *(ignored by `ld.so` for `SUID`/`SGID` binaries in secure-execution mode)*
3. `DT_RUNPATH` embedded in the binary
4. Cache `/etc/ld.so.cache` (built from `/etc/ld.so.conf` and `/etc/ld.so.conf.d/*.conf` via `ldconfig`)
5. Default system paths (`/lib`, `/lib64`, `/usr/lib`, `/usr/lib64`)

```shell
# Inspect shared libraries required by a binary
ldd /usr/bin/curl

# Safely inspect ELF dynamic tags (NEEDED, RPATH, RUNPATH) without executing code
readelf -d /usr/bin/curl | grep -E "NEEDED|RPATH|RUNPATH"

# Audit /etc/ld.so.preload and linker search directories for writable paths
ls -la /etc/ld.so.preload /etc/ld.so.conf /etc/ld.so.conf.d/ 2>/dev/null
ldconfig -p | head -n 30
```

> [!WARNING]
> Never run `ldd` on an untrusted binary: on some implementations `ldd` invokes the binary's interpreter directly. Use `objdump -p <binary> | grep NEEDED` or `readelf -d <binary>` instead.

---

## 5. Linux Capabilities Security Model

Linux divides omnipotent `root` (`UID 0`) privileges into ~41 distinct **Capabilities** (`man 7 capabilities`) so daemons like `ping` or web servers binding port `443` do not require full `SUID root`.

| Capability | Granted Privilege & Auditing Risk |
| :--- | :--- |
| `CAP_NET_BIND_SERVICE` | Bind TCP/UDP ports below `1024` (safe replacement for running web servers as root) |
| `CAP_NET_RAW` | Open raw & packet sockets (`ping`, `tcpdump`) |
| `CAP_DAC_READ_SEARCH` | Bypass file read and directory search permission checks across the filesystem |
| `CAP_DAC_OVERRIDE` | Bypass file read, write, and execute DAC permission checks |
| `CAP_SETUID` / `CAP_SETGID` | Arbitrarily change process UIDs/GIDs (equivalent to full root escalation if placed on an interpreter) |
| `CAP_SYS_PTRACE` | Debug/inspect memory of arbitrary processes (`ptrace`, `process_vm_readv`) |
| `CAP_SYS_MODULE` | Load and unload Linux kernel modules (`.ko`) |
| `CAP_SYS_ADMIN` | Broad administrative catch-all (`mount`, namespaces, BPF, quotas – treat as near-root) |

```shell
# Recursively scan the filesystem for binaries assigned file capabilities
getcap -r / 2>/dev/null

# Grant ONLY low-port binding capability to a binary instead of running as root
sudo setcap 'cap_net_bind_service=+ep' /opt/webapp/bin/server

# Remove all file capabilities from a binary
sudo setcap -r /opt/webapp/bin/server

# Decode a running process's hexadecimal CapEff bitmask from /proc/<pid>/status
grep ^Cap /proc/self/status
capsh --decode=00000000a80425fb
```

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
