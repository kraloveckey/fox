# Linux Security Architecture: Namespaces, eBPF, PAM, AppArmor/SELinux & Auditd

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Linux / Advanced Architecture & Hardening` · **Reading Time:** `~6 min`  
> **Topics:** `namespaces`, `cgroups-v2`, `seccomp-bpf`, `ebpf`, `pam`, `apparmor`, `selinux`, `auditd`, `sysctl-hardening`  
>
> Advanced Linux security architecture and defensive auditing reference covering kernel namespaces, cgroups v2, seccomp-bpf, eBPF observability, PAM stack semantics, AppArmor & SELinux Mandatory Access Control, auditd syscall monitoring, and sysctl hardening.

---

## Overview

- [1. Kernel Isolation Primitives: Namespaces, `cgroups v2` & `seccomp-bpf`](#1-kernel-isolation-primitives-namespaces-cgroups-v2--seccomp-bpf)
  - [`eBPF` Observability Architecture](#ebpf-observability-architecture)
- [2. Pluggable Authentication Modules (`PAM`) Architecture](#2-pluggable-authentication-modules-pam-architecture)
- [3. Mandatory Access Control: AppArmor & SELinux](#3-mandatory-access-control-apparmor--selinux)
  - [AppArmor (Debian / Ubuntu / SUSE)](#apparmor-debian--ubuntu--suse)
  - [SELinux (RHEL / Rocky / Alma / Fedora)](#selinux-rhel--rocky--alma--fedora)
- [4. Linux Audit Framework (`auditd`)](#4-linux-audit-framework-auditd)
- [5. Kernel & `sysctl` Hardening Baseline](#5-kernel--sysctl-hardening-baseline)

---

## 1. Kernel Isolation Primitives: Namespaces, `cgroups v2` & `seccomp-bpf`

Modern Linux containerization and service sandboxing are built directly out of three orthogonal kernel mechanisms:

| Mechanism | Kernel Responsibility | Inspection Command |
| :--- | :--- | :--- |
| **Namespaces** | Virtualize *what a process can see* (`mnt`, `pid`, `net`, `ipc`, `uts`, `user`, `cgroup`, `time`) | `lsns` / `ls -l /proc/<pid>/ns/` |
| **`cgroups v2`** | Meter and limit *how much hardware resource* a process tree can consume (CPU, RAM, PIDs, I/O) | `systemd-cgls` / `systemd-cgtop` |
| **`seccomp-bpf`** | Filter *which system calls and arguments* a thread is permitted to invoke in the kernel | `grep ^Seccomp /proc/<pid>/status` (`0`=off, `1`=strict, `2`=filter) |

```shell
# List all active namespaces on the host and their owning processes
sudo lsns

# Verify whether unprivileged user namespaces are restricted on the kernel
sysctl kernel.unprivileged_userns_clone user.max_user_namespaces 2>/dev/null

# Inspect cgroups v2 unified hierarchy and active controllers
cat /sys/fs/cgroup/cgroup.controllers
systemd-cgtop -n 1

# Check Seccomp and NoNewPrivs status of a running daemon
grep -E "^(NoNewPrivs|Seccomp|CapEff|CapBnd)" /proc/<pid>/status
```

### `eBPF` Observability Architecture

Extended Berkeley Packet Filter (`eBPF`) runs verified, JIT-compiled bytecode inside the kernel in response to tracepoints, `kprobes`, `LSM` hooks, and XDP network events – powering modern Linux security agents (`Tetragon`, `Falco`, `Tracee`) and low-overhead performance tracing.

```shell
# List currently loaded eBPF programs and maps on the system (requires root / CAP_BPF)
sudo bpftool prog show
sudo bpftool map show

# Check whether unprivileged BPF syscalls are disabled (recommended: 1 or 2)
sysctl kernel.unprivileged_bpf_disabled
```

---

## 2. Pluggable Authentication Modules (`PAM`) Architecture

Linux userland authentication (`login`, `sshd`, `sudo`, `su`, `polkit`) delegates credential verification and session setup to `/etc/pam.d/*`.

| Module Type | Purpose |
| :--- | :--- |
| `auth` | Verifies user identity (passwords, SSH/FIDO2 hardware tokens, TOTP MFA) |
| `account` | Checks account validity (expiration, time-of-day access, group restrictions `pam_access.so`) |
| `password` | Enforces password complexity (`pam_pwquality.so`) and updates hashes |
| `session` | Configures session environment (`pam_limits.so`, `pam_systemd.so`, home creation, audit logging) |

| Control Flag | Stack Evaluation Semantics |
| :--- | :--- |
| `required` | Failure ultimately rejects auth, **but** remaining modules in stack still run (prevents oracle leaks) |
| `requisite` | Failure aborts authentication **immediately** without running subsequent modules |
| `sufficient` | Success immediately grants auth (provided no prior `required` module failed) |
| `optional` | Result ignored unless it is the only module in the stack |

```shell
# Audit PAM configuration files for unexpected modifications or non-standard .so modules
ls -la /etc/pam.d/
grep -rnvE "^\s*(#|$)" /etc/pam.d/common-* /etc/pam.d/sshd /etc/pam.d/sudo 2>/dev/null

# Verify integrity of installed PAM shared libraries against package manager checksums
dpkg -V libpam-modules libpam-runtime 2>/dev/null || rpm -Va 'pam*' 2>/dev/null
```

---

## 3. Mandatory Access Control: AppArmor & SELinux

Discretionary Access Control (DAC – `rwx` & ACLs) trusts processes running as an owner or `root`. **Mandatory Access Control (MAC)** confines even `UID 0` daemons to centrally enforced policy profiles.

### AppArmor (Debian / Ubuntu / SUSE)

AppArmor confines programs by **file path** profiles stored in `/etc/apparmor.d/`.

```shell
# Show loaded profiles in enforce vs complain mode and confined PIDs
sudo aa-status

# Switch a profile between complain (log-only) and enforce (block + log) modes
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx

# Inspect kernel audit denials generated by AppArmor
sudo journalctl -k | grep -i 'apparmor="DENIED"'
```

### SELinux (RHEL / Rocky / Alma / Fedora)

SELinux enforces **Type Enforcement** labels (`user:role:type:mls_level`) on every process, file, and port.

```shell
# Check SELinux operational mode (Enforcing, Permissive, Disabled)
sestatus
getenforce

# Inspect SELinux security contexts on files (-Z), processes (ps -eZ), and listening ports (ss -Z)
ls -laZ /var/www/html
ps -eZ | grep httpd
sudo semanage port -l | grep http_port_t

# Restore default policy labels on a directory tree after moving files
sudo restorecon -Rv /var/www/html

# Diagnose SELinux AVC denials from audit logs in plain language
sudo ausearch -m AVC,USER_AVC -ts recent
sudo ausearch -m AVC -ts recent | audit2why

# Inspect and toggle SELinux policy booleans persistently (-P)
getsebool -a | grep httpd_can_network
sudo setsebool -P httpd_can_network_connect on
```

---

## 4. Linux Audit Framework (`auditd`)

The kernel audit subsystem records security-relevant syscalls, file accesses, privilege transitions, and authentication events independent of `syslog`.

```shell
# View active kernel audit rules and daemon status
sudo auditctl -l
sudo auditctl -s
```

Example high-signal rules (`/etc/audit/rules.d/50-security.rules`):

```text
# Monitor identity & privilege configuration changes
-w /etc/passwd -p wa -k identity_changes
-w /etc/shadow -p wa -k identity_changes
-w /etc/group -p wa -k identity_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /etc/sudoers.d/ -p wa -k sudoers_changes
-w /etc/ssh/sshd_config -p wa -k sshd_config_changes

# Log privileged command executions (execve) by root or elevated UID transitions
-a always,exit -F arch=b64 -S execve -C uid!=euid -F euid=0 -k setuid_exec

# Monitor kernel module loading and unloading
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -k kernel_modules
```

```shell
# Reload rules from /etc/audit/rules.d/ and search by rule key (-k)
sudo augenrules --load
sudo ausearch -k identity_changes -i
sudo aureport --summary
sudo aureport -au --failed
```

---

## 5. Kernel & `sysctl` Hardening Baseline

```shell
# Audit current runtime values of critical kernel security sysctls
sysctl \
  kernel.randomize_va_space \
  kernel.kptr_restrict \
  kernel.dmesg_restrict \
  kernel.yama.ptrace_scope \
  kernel.unprivileged_bpf_disabled \
  kernel.perf_event_paranoid \
  fs.suid_dumpable \
  fs.protected_hardlinks \
  fs.protected_symlinks \
  fs.protected_fifos \
  fs.protected_regular \
  net.ipv4.conf.all.rp_filter \
  net.ipv4.conf.all.accept_redirects \
  net.ipv4.tcp_syncookies
```

| `sysctl` Key | Recommended | Security Effect |
| :--- | :---: | :--- |
| `kernel.randomize_va_space` | `2` | Full ASLR for stack, heap (`brk`), VDSO, and shared libraries |
| `kernel.kptr_restrict` | `2` | Masks kernel symbol addresses in `/proc/kallsyms` even from privileged readers |
| `kernel.dmesg_restrict` | `1` | Restricts reading kernel ring buffer (`dmesg`) to `CAP_SYSLOG` |
| `kernel.yama.ptrace_scope` | `1` or `2` | Prevents processes from `ptrace`-attaching to non-child processes of the same UID |
| `kernel.unprivileged_bpf_disabled` | `2` | Blocks unprivileged `bpf()` syscalls |
| `fs.suid_dumpable` | `0` | Prevents core dumps from SUID/privileged binaries leaking sensitive memory |
| `fs.protected_symlinks` / `hardlinks` | `1` | Mitigates `/tmp` TOCTOU symlink and hardlink privilege escalation races |
| `net.ipv4.tcp_syncookies` | `1` | Protects listening TCP sockets against SYN flood queue exhaustion |

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
