# Linux Fundamentals: Filesystem, CLI Mastery, Permissions & SSH

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Linux / Beginner to Intermediate` · **Reading Time:** `~8 min`  
> **Topics:** `fhs`, `permissions`, `suid-sgid`, `posix-acls`, `chattr`, `cli-streams`, `awk-grep-jq`, `ssh-hardening`  
>
> Structured foundation covering the Linux Filesystem Hierarchy Standard (FHS), user/shadow identity mechanics, octal & special permissions (SUID/SGID/Sticky), POSIX ACLs, extended attributes, text-processing pipelines, tmux, and SSH bastion hardening.

---

## Overview

- [1. Filesystem Hierarchy Standard (FHS)](#1-filesystem-hierarchy-standard-fhs)
- [2. Users, Groups & Identity Management](#2-users-groups--identity-management)
  - [Inspecting Identity Context](#inspecting-identity-context)
  - [Understanding `/etc/shadow` Entries](#understanding-etcshadow-entries)
  - [Managing Users & Sudo Least Privilege](#managing-users--sudo-least-privilege)
- [3. Permissions, Special Bits, ACLs & Extended Attributes](#3-permissions-special-bits-acls--extended-attributes)
  - [Standard Octal & Symbolic Permissions](#standard-octal--symbolic-permissions)
  - [POSIX Access Control Lists (ACLs)](#posix-access-control-lists-acls)
  - [Extended Filesystem Attributes (`chattr` / `lsattr`)](#extended-filesystem-attributes-chattr--lsattr)
- [4. CLI Text Processing, Streams & Search Mastery](#4-cli-text-processing-streams--search-mastery)
  - [Stream Redirection & Pipelines](#stream-redirection--pipelines)
  - [High-Value `find`, `grep`, `awk`, `sed` & `jq` Recipes](#high-value-find-grep-awk-sed--jq-recipes)
  - [Terminal Multiplexing (`tmux`) Essentials](#terminal-multiplexing-tmux-essentials)
- [5. SSH Administration, Bastions & Hardening](#5-ssh-administration-bastions--hardening)
  - [Modern Key Generation & Client Configuration (`~/.ssh/config`)](#modern-key-generation--client-configuration-sshconfig)
  - [Hardening `/etc/ssh/sshd_config`](#hardening-etcsshsshd_config)

---

## 1. Filesystem Hierarchy Standard (FHS)

Understanding where Linux stores configuration, runtime state, virtual kernel interfaces, and logs is the foundation of both system administration and security auditing.

```text
/
├── bin -> usr/bin          # Essential user command binaries
├── sbin -> usr/sbin        # System & administrative binaries
├── etc/                    # Host-specific system-wide configuration files
├── home/                   # Standard user home directories
├── root/                   # Home directory for the root (UID 0) account
├── var/                    # Variable data: logs (/var/log), spools, databases, caches
├── tmp/                    # World-writable temporary files (Sticky Bit 1777, often tmpfs)
├── run/                    # Volatile runtime data since last boot (PID files, UNIX sockets)
├── opt/                    # Add-on / third-party application packages
├── usr/                    # Read-only userland programs, libraries (/usr/lib), local builds (/usr/local)
├── dev/                    # Device nodes (block/character devices, /dev/null, /dev/shm, /dev/pts)
├── proc/                   # Virtual pseudo-filesystem exposing process & kernel structures
└── sys/                    # Virtual sysfs exposing kernel objects, hardware & cgroup hierarchy
```

| Directory / File | Security & Operational Significance |
| :--- | :--- |
| `/etc/passwd` | User account metadata (`username:x:UID:GID:comment:home:shell`). World-readable (`0644`). |
| `/etc/shadow` | Salted password hashes (`$y$` yescrypt / `$6$` SHA-512) and aging policies. Readable only by `root`/`shadow` (`0640` or `0600`). |
| `/etc/group` | Group definitions and supplementary memberships. |
| `/etc/sudoers` & `/etc/sudoers.d/` | Delegated privilege rules. Always edit via `visudo` to prevent syntax lockouts. |
| `/etc/fstab` | Static filesystem mount table and mount security flags (`nosuid`, `nodev`, `noexec`). |
| `/dev/shm` | RAM-backed shared memory (`tmpfs`). Commonly audited for unexpected executables if mounted without `noexec`. |
| `/var/log/` | `auth.log` / `secure` (authentication), `syslog` / `messages`, `kern.log`, `audit/audit.log`. |

---

## 2. Users, Groups & Identity Management

### Inspecting Identity Context

```shell
# Display effective and real UID, GID, and supplementary groups (plus SELinux context if enabled)
id

# Show currently logged-in sessions and active TTYs
who -a
w

# Inspect login history (/var/log/wtmp) and failed login attempts (/var/log/btmp)
last -aiF | head -n 20
sudo lastb -a | head -n 20

# Check account password aging and expiration policy
sudo chage -l <username>
```

### Understanding `/etc/shadow` Entries

```text
alice:$y$j9T$SaltString$HashValue...:19720:0:99999:7:::
│     │                              │     │ │     └── Warn 7 days before expiry
│     │                              │     │ └──────── Max days valid (99999 = never expires)
│     │                              │     └────────── Min days between changes
│     │                              └──────────────── Days since Jan 1, 1970 of last change
│     └─────────────────────────────────────────────── Hash ($y$ = yescrypt, $6$ = SHA-512, ! or * = locked)
└───────────────────────────────────────────────────── Username
```

### Managing Users & Sudo Least Privilege

```shell
# Create a user with home directory and bash shell
sudo useradd -m -s /bin/bash -G sudo,adm analyst

# Create a dedicated service account without interactive login shell
sudo useradd -r -s /usr/sbin/nologin app_svc

# Safely validate sudoers configuration syntax
sudo visudo -cf /etc/sudoers

# List commands permitted for the current user under sudo
sudo -l
```

---

## 3. Permissions, Special Bits, ACLs & Extended Attributes

### Standard Octal & Symbolic Permissions

Every file has three permission triads (`Owner`, `Group`, `Others`) plus a leading special-mode digit:

```text
Mode:  4750   (-rwsr-x---)
       │││└── Others: --- (0) -> no access
       ││└─── Group:  r-x (5) -> read (4) + execute (1)
       │└──── Owner:  rwx (7) -> read (4) + write (2) + execute (1)
       └───── Special: 4 = SUID, 2 = SGID, 1 = Sticky Bit
```

| Special Bit | Octal | On Executables | On Directories |
| :--- | :---: | :--- | :--- |
| **SUID** | `4000` (`u+s`) | Process runs with **file owner's effective UID** | Ignored on most Linux filesystems |
| **SGID** | `2000` (`g+s`) | Process runs with **file group's effective GID** | New files inside inherit the directory's group |
| **Sticky Bit** | `1000` (`+t`) | No effect on modern Linux | Only file owner (or `root`) can delete/rename files (`/tmp` = `1777`) |

```shell
# Set directory permissions with SGID so team files inherit group ownership
chmod 2770 /srv/shared_project
chown root:engineering /srv/shared_project

# Audit all SUID and SGID binaries across the filesystem
find / -perm /6000 -type f -exec ls -ld {} + 2>/dev/null

# Check default file creation mask (DefaultFileMode = 0666 & ~umask; DirMode = 0777 & ~umask)
umask
```

### POSIX Access Control Lists (ACLs)

When standard `owner:group:other` permissions are too coarse, POSIX ACLs grant fine-grained per-user or per-group access (indicated by a trailing `+` in `ls -l`, e.g., `-rw-r-----+`).

```shell
# Read full ACL entries on a file or directory
getfacl /var/log/nginx/access.log

# Grant read-only access on a file to a specific auditing user without changing group ownership
sudo setfacl -m u:auditor:r /var/log/nginx/access.log

# Set default ACLs on a directory so newly created files inherit the rule
sudo setfacl -d -m g:analysts:rx /srv/reports

# Strip all extended ACL entries
sudo setfacl -b /srv/reports
```

### Extended Filesystem Attributes (`chattr` / `lsattr`)

```shell
# Inspect ext4/xfs attributes ('i' = immutable, 'a' = append-only)
lsattr /etc/resolv.conf

# Make a critical config file immutable (even root cannot modify/delete until -i is run)
sudo chattr +i /etc/AuthorizedConfig.conf

# Make a log file append-only
sudo chattr +a /var/log/critical_audit.log
```

---

## 4. CLI Text Processing, Streams & Search Mastery

### Stream Redirection & Pipelines

```shell
# Redirect both stdout (FD 1) and stderr (FD 2) to a file
command > output.log 2>&1
# Shorthand in bash/zsh:
command &> output.log

# Discard stderr noise while searching
find /etc -name "*.conf" 2>/dev/null

# Write pipeline output simultaneously to terminal and file
journalctl -u ssh -n 100 | tee ssh_recent.log

# Preserve exit codes across pipelines in scripts
set -euo pipefail
```

### High-Value `find`, `grep`, `awk`, `sed` & `jq` Recipes

```shell
# Find files modified in the last 15 minutes excluding virtual filesystems
find / -not \( -path "/proc/*" -o -path "/sys/*" -o -path "/run/*" \) -mmin -15 -type f 2>/dev/null

# Find world-writable files and directories lacking the sticky bit
find / -xdev -type d \( -perm -0002 -a ! -perm -1000 \) 2>/dev/null
find / -xdev -type f -perm -0002 2>/dev/null

# Fast recursive regex search ignoring binary files and .git
grep -rnI --exclude-dir=.git -E "(PermitRootLogin|PasswordAuthentication|AllowUsers)" /etc/ssh/

# Extract top 10 client IPs from an access log using awk
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -n 10

# Print users with UID >= 1000 (standard human accounts) from /etc/passwd
awk -F: '$3 >= 1000 && $3 < 65534 {printf "%-15s UID=%-6s SHELL=%s\n", $1, $3, $7}' /etc/passwd

# Filter structured JSON output cleanly with jq
jq -r '.items[] | select(.active == true) | "\(.id)\t\(.name)"' data.json
```

### Terminal Multiplexing (`tmux`) Essentials

| Shortcut (Default `Ctrl+b`) | Action |
| :--- | :--- |
| `tmux new -s work` / `tmux a -t work` | Start or re-attach to named persistent session `work` |
| `Ctrl+b c` / `Ctrl+b ,` | Create new window / rename current window |
| `Ctrl+b %` / `Ctrl+b "` | Split pane vertically / horizontally |
| `Ctrl+b [Arrow]` / `Ctrl+b z` | Navigate panes / toggle pane fullscreen zoom |
| `Ctrl+b [` | Enter scrollback & copy mode (`q` to exit) |
| `Ctrl+b d` | Detach cleanly while keeping background tasks running |

---

## 5. SSH Administration, Bastions & Hardening

### Modern Key Generation & Client Configuration (`~/.ssh/config`)

```shell
# Generate modern Ed25519 keypair with 100 KDF rounds
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519_prod -C "admin@workstation"
chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519_prod
```

```ssh-config
# ~/.ssh/config – Clean multi-hop bastion access via ProxyJump (-J)
Host bastion
    HostName 203.0.113.10
    User opsadmin
    Port 22
    IdentityFile ~/.ssh/id_ed25519_prod
    IdentitiesOnly yes
    ForwardAgent no

Host internal-db
    HostName 10.20.30.15
    User dbadmin
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519_prod
    IdentitiesOnly yes
```

> [!TIP]
> Prefer `ProxyJump` (`ssh -J bastion internal-db`) over `ForwardAgent yes`. SSH Agent Forwarding exposes a UNIX domain socket (`$SSH_AUTH_SOCK`) on the intermediate jump host that any root user on that host can query while your session is active.

### Hardening `/etc/ssh/sshd_config`

```shell
# Validate effective sshd configuration and test syntax before reloading
sudo sshd -t
sudo sshd -T | grep -E "^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|allowusers|x11forwarding)"
```

Recommended baseline directives in `/etc/ssh/sshd_config.d/99-hardening.conf`:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
MaxAuthTries 3
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding local
ClientAliveInterval 300
ClientAliveCountMax 2
```

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
