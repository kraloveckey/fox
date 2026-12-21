# 🦊 Fox Articles, Playbooks & Technical Deep Dives

**[← Back to Fox Main Cheat Sheet](../README.md)**

<h1 align="center">
  <a href="../README.md"><img src="../.assets/fox.png" width="200" alt="Fox Articles, Playbooks & Deep Dives"></a>
</h1>

> [!IMPORTANT]
> Collection of **70 technical guides, field notes, Linux manuals, and architecture references** organized across **10 domains**. Each document includes a clickable **Overview** table of contents, commands, and diagrams.

> [!TIP]
> **Suggested Learning & Assessment Progression:**  
> `Linux & Network Foundations` → `Infrastructure & Phishing` → `Web / Mobile / Cloud / AD Assessment` → `Privilege Escalation & Code Review` → `Binary Internals, C2, Loaders & EDR Architecture`

---

## Overview

- [⚔️ 1. Red Team, C2, Loaders & EDR Internals (22)](#-1-red-team-c2-loaders--edr-internals)
- [🏰 2. Active Directory & Enterprise Infrastructure (11)](#-2-active-directory--enterprise-infrastructure)
- [🐧 3. Linux Fundamentals, Internals, Networking & Hardening (4)](#-3-linux-fundamentals-internals-networking--hardening)
- [🔑 4. Privilege Escalation & Container Breakouts (4)](#-4-privilege-escalation--container-breakouts)
- [🔬 5. Reversing, Binary Architecture & Debugging (2)](#-5-reversing-binary-architecture--debugging)
- [🌐 6. Modern Web & API Exploitation (18)](#-6-modern-web--api-exploitation)
- [📱 7. Mobile Security & Source Code Review (2)](#-7-mobile-security--source-code-review)
- [☁️ 8. Cloud, Kubernetes & CI/CD Supply Chain (4)](#-8-cloud-kubernetes--cicd-supply-chain)
- [📡 9. Network Protocols, Wireless & Hardware Security (2)](#-9-network-protocols-wireless--hardware-security)
- [🧠 10. AI, LLM & Autonomous Agent Security (1)](#-10-ai-llm--autonomous-agent-security)

---

## ⚔️ 1. Red Team, C2, Loaders & EDR Internals

**[`^        back to top        ^`](#overview)**

> Long-form offensive architecture manuals, EDR/kernel reverse-engineering teardowns, and hands-on C++/Windows labs with screenshots.

### Architecture, Tradecraft & EDR Research Deep Dives

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Red Team Infrastructure The Full Picture: From Domain to Beacon](./red-team/red-team-infrastructure-the-full-picture.md)** | `~32 min` | End-to-end Red Team infrastructure engineering: domain categorization, CDN fronting/relays, multi-layer HTTP/DNS redirectors, malleable C2 profiles, Terraform automation, and mail server deliverability (SPF/DKIM/DMARC). |
| **[The Art of Phishing – Part One: Infrastructure, Domains & Server Hardening](./red-team/the-art-of-phishing-part-one.md)** | `~9 min` | Practical guide to phishing infrastructure: campaign architecture, domain & aged/expired domain selection, ASN/IP reputation checks, Apache & SSL hardening, and redirector OPSEC. |
| **[The Art of Phishing – Part Two: Cloning, Detection & Evasion](./red-team/the-art-of-phishing-part-two.md)** | `~5 min` | Website cloning tradecraft, 4 cloning workflows (SingleFile, Cobalt Strike, HTTrack, manual), 6 modern defensive detection mechanisms (Canary Tokens, Push Security, DOM watermarks), and evasion techniques. |
| **[Initial Access: Modern Intrusion Techniques](./red-team/initial-access-the-art-of-getting-in.md)** | `~37 min` | Field manual on Red Team Initial Access mapped to MITRE ATT&CK (TA0001): payload delivery, spearphishing, AiTM MFA bypass, device code phishing, password spraying, vishing, physical access, and supply-chain tradecraft. |
| **[Beacon as You've Never Seen it Before](./red-team/beacon-as-youve-never-seen-it-before.md)** | `~13 min` | Deep dive into C2 Beacons: architecture, egress vs peer-to-peer communication, in-memory execution, the evolution of Reflective DLL and prepended/Kayn-style loaders, and key detection vectors. |
| **[Shellcode Loaders: Advanced Execution & Evasion Tradecraft](./red-team/shellcode-loaders-the-art-of-execution.md)** | `~28 min` | Complete guide to in-memory payload execution: Classic Shellcode Loaders, Reflective DLL Injection, .NET CLR Hosting, PIC Loaders, and a deep dive into Crystal Palace (PICO architecture, module overloading, Draugr stack spoofing, Ekko sleep masking). |
| **[Persistence: Advanced Red Team Persistence Techniques](./red-team/persistence-the-art-of-staying-in.md)** | `~60 min` | In-depth reference on post-exploitation persistence across Windows, Linux, macOS, Active Directory (Golden/Diamond/Sapphire tickets, DCShadow, DSRM), Cloud, and Kubernetes – mapped to MITRE ATT&CK TA0003. |
| **[Security Controls: Modern EDR & Windows Protection Bypass](./red-team/sec-controls-the-art-of-breaking-through.md)** | `~56 min` | Modern Windows & enterprise security controls teardown and bypass tradecraft: Defender, AMSI, ETW, AppLocker, WDAC, Credential Guard, PPL, direct/indirect syscalls, call-stack spoofing, sleep obfuscation, and BYOVD. |
| **[EDR Tradecraft: Internals, Detection, Evasion & Advanced Research](./red-team/edr-internals-research-and-bypass.md)** | `~70 min` | Architectural manual on modern EDR sensors and evasion engineering: kernel callbacks, minifilters, WFP, ETW-TI, userland hooking, syscall gates (FreshyCalls, RecycledGate, SysWhispers4), VEH patchless AMSI/ETW bypass, and an 8-phase EDR research methodology. |
| **[Inside the Falcon How CrowdStrike Catches You](./red-team/inside-the-falcon-how-crowdstrike-catches-you.md)** | `~41 min` | Reverse-engineering teardown of an enterprise EDR sensor (CrowdStrike Falcon): kernel callback sources, WFP network engine, file-system minifilter, cspcm4 broker, user-mode RPC/AMSI/DNS telemetry, cloud detection rules, and architectural blind spots. |
| **[WESP: MS's New Way to Build EDRs](./red-team/wesp-ms-new-way-to-build-edrs.md)** | `~19 min` | Reverse-engineering teardown of Windows Endpoint Security Platform (WESP / wesp.sys): Microsoft's built-in Rust kernel minifilter, 45 telemetry event types, BDD rule engine, espclient.dll user-mode SDK, and PPL/token authorization. |
| **[The 9-Second Window](./red-team/the-9-second-window.md)** | `~10 min` | Kernel reverse-engineering case study of a boot-time fail-open race condition in an EDR driver: how an unarmed registry callback window between DriverEntry and user-mode service startup allows full tamper-protection bypass. |

### Hands-On Tradecraft, Injection & Credential Labs (with Code & Screenshots)

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[ClickFix, FileFix & Modern Payload Delivery](./red-team/clickfix-filefix-and-modern-delivery.md)** | `~25 min` | Up-to-date 2025–2026 user-assisted execution and delivery tradecraft: ClickFix Run-dialog lures, FileFix Explorer address-bar MOTW bypass, HTML smuggling, weaponized Office vectors, and Windows download/execute cradles. |
| **[LSASS Credential Dumping & Custom MiniDumpWriteDump Labs](./red-team/lsass-credential-dumping-labs.md)** | `~12 min` | Hands-on credential dumping labs with step-by-step commands, screenshots, and custom C++ MiniDumpWriteDump code for offline Mimikatz extraction. |
| **[DPAPI Secrets, SAM Registry & Domain Controller VSS Extraction](./red-team/dpapi-sam-and-ntds-extraction-labs.md)** | `~8 min` | Practical walkthroughs and C++ implementations for decrypting Windows DPAPI secrets, extracting local credentials, and dumping Domain Controller hashes via WMIC and Volume Shadow Copies. |
| **[Process Hollowing & PE Base Relocations Lab (C++)](./red-team/process-hollowing-and-pe-relocations-lab.md)** | `~13 min` | Complete C++ walkthrough of Process Hollowing: creating a suspended host process, unmapping its image, mapping a PE payload, fixing `.reloc` base relocation tables, and resuming execution. |
| **[Module Stomping (DLL Hollowing) & Early Bird APC Injection Labs](./red-team/module-stomping-and-early-bird-apc-labs.md)** | `~6 min` | Hands-on C++ injection labs demonstrating backed-memory execution via Module Stomping (overwriting benign DLL `.text` sections) and Early Bird APC Queue injection before main thread initialization. |
| **[Userland API Unhooking: Refreshing ntdll.dll `.text` in C++](./red-team/ntdll-unhooking-from-disk-lab.md)** | `~3 min` | Step-by-step C++ lab with debugger screenshots showing how to remove user-mode EDR inline hooks by mapping a clean copy of `ntdll.dll` from disk and overwriting the hooked `.text` section. |
| **[Parent PID (PPID) & PEB Command-Line Argument Spoofing Labs](./red-team/ppid-and-process-argument-spoofing-labs.md)** | `~6 min` | Evading process-tree and command-line telemetry: spoofing parent processes via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` and rewriting `CommandLine` inside the remote PEB prior to thread resume. |
| **[Windows Access Token Manipulation & Impersonation Lab (C++)](./red-team/windows-access-token-manipulation-lab.md)** | `~4 min` | Hands-on C++ implementation of Windows primary and impersonation token theft: enabling `SeDebugPrivilege`, opening target process tokens, duplicating tokens, and spawning SYSTEM processes. |
| **[RDP Session Hijacking & Stealthy RDP Persistence](./red-team/rdp-hijacking-and-persistence-tradecraft.md)** | `~4 min` | Hijacking active or disconnected Windows RDP sessions without knowing user plaintext passwords using `tscon.exe` as SYSTEM, paired with modern RDP persistence techniques. |
| **[Cobalt Strike, Mythic C2 & Mimikatz Operator Reference](./red-team/c2-frameworks-and-mimikatz-reference.md)** | `~24 min` | Consolidated field reference for Cobalt Strike beacon commands & kits, Mythic C2 workflows, and high-frequency Mimikatz credential/ticket commands. |

---

## 🏰 2. Active Directory & Enterprise Infrastructure

**[`^        back to top        ^`](#overview)**

> Up-to-date Active Directory & enterprise network playbooks – including Windows Server 2025 dMSA (BadSuccessor), ADCS ESC1–ESC17, Timeroasting, Coercion/Relaying, SCCM/MECM, and Ligolo-ng pivoting.

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Active Directory Enumeration, BloodHound & Domain Reconnaissance](./active-directory/ad-enumeration-and-bloodhound.md)** | `~30 min` | Complete Active Directory reconnaissance reference: BloodHound collection, LDAP/PowerView queries, GPOs, privileged groups, AD-Integrated DNS, MachineAccountQuota, AD Recycle Bin, RODC, and Linux-joined AD hosts. |
| **[Kerberos Attacks: Kerberoasting, AS-REP Roasting, Timeroasting & Tickets](./active-directory/kerberos-attacks-and-roasting.md)** | `~16 min` | Modern Kerberos offensive tradecraft: Kerberoasting, AS-REP Roasting, Timeroasting (NTP hash extraction), TGT/TGS ticket forging, S4U2Self/S4U2Proxy, and Bronze Bit. |
| **[Kerberos Delegation Abuse: Unconstrained, Constrained & RBCD](./active-directory/kerberos-delegation-playbooks.md)** | `~7 min` | Exploiting every form of Active Directory Kerberos Delegation: Unconstrained Delegation TGT capture, Constrained Delegation with/without protocol transition, and Resource-Based Constrained Delegation (RBCD). |
| **[ADCS Exploitation Manual: ESC1 through ESC17 & Golden Certificates](./active-directory/adcs-certificate-services-esc1-esc17.md)** | `~32 min` | Complete Active Directory Certificate Services (ADCS) playbook covering PKI enumeration, template/CA/HTTP/RPC misconfigurations from ESC1 all the way through ESC17, and Golden Certificate persistence. |
| **[Windows Server 2025 dMSA (BadSuccessor), Shadow Credentials, LAPS & gMSA](./active-directory/dmsa-badsuccessor-and-modern-credentials.md)** | `~16 min` | Up-to-date Active Directory credential escalation vectors: Windows Server 2025 dMSA (BadSuccessor) privilege escalation, KeyCredentialLink Shadow Credentials, LAPS v1/v2 & gMSA password reading, Pre-Created Computer accounts, GPP, and DSRM. |
| **[Authentication Coercion, NTLM Relaying & Kerberos Relaying](./active-directory/coercion-and-ntlm-kerberos-relaying.md)** | `~27 min` | Forcing machine/user authentication over RPC/SMB/WebDAV and relaying NTLM or Kerberos authentication to LDAP, LDAPS, ADCS, SMB, and MSSQL. |
| **[ACL/ACE Object Abuse, Pass-the-Hash/Key & NTDS.dit Extraction](./active-directory/acl-ace-abuse-hashes-and-ntds.md)** | `~23 min` | Exploiting DACL permissions (GenericAll, GenericWrite, WriteDacl, WriteOwner, ForceChangePassword), Pass-the-Hash / OverPass-the-Hash / Pass-the-Key, SMB Share hunting, DCOM lateral movement, and Domain Controller NTDS.dit dumping. |
| **[SCCM / MECM, WSUS, MDT & PXE Enterprise Deployment Attacks](./active-directory/sccm-wsus-mdt-deployment-attacks.md)** | `~14 min` | Compromising enterprise management and deployment infrastructure: SCCM/MECM NAA credentials, client push & admin takeover, WSUS malicious update injection, MDT, SCOM, and PXE boot media. |
| **[Domain & Forest Trusts, ADFS & High-Impact AD CVEs](./active-directory/domain-trusts-adfs-and-cves.md)** | `~21 min` | Cross-domain and cross-forest escalation via trust tickets, SID History & ExtraSids, PAM trusts, ADFS Golden SAML, and critical AD vulnerabilities (NoPAC, ZeroLogon, PrintNightmare, PrivExchange, ResetNightmare). |
| **[Microsoft SQL Server (MSSQL) Enumeration, Links & RCE in AD](./active-directory/mssql-server-pentesting-in-ad.md)** | `~13 min` | Attacking MSSQL in Active Directory environments: SPN discovery, impersonation (`EXECUTE AS`), `xp_cmdshell` & OLE/CLR command execution, UNC coercion, and crawling linked SQL servers across forest boundaries. |
| **[Network Pivoting, Port Forwarding & Ligolo-ng Tunneling](./active-directory/network-pivoting-and-ligolo-tunneling.md)** | `~9 min` | Complete methodology and command reference for multi-hop network pivoting across segmented internal networks using Ligolo-ng TUN interfaces, Chisel, SSH dynamic/reverse tunnels, Netsh, and SOCKS proxies. |

---

## 🐧 3. Linux Fundamentals, Internals, Networking & Hardening

**[`^        back to top        ^`](#overview)**

> Complete beginner-to-advanced Linux track: FHS, permissions/ACLs & CLI pipelines, `/proc` & `systemd` sandboxing, Linux Capabilities, `iproute2`/`nftables` networking, and kernel isolation (`Namespaces`, `eBPF`, `PAM`, `AppArmor`/`SELinux`, `auditd`).

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Linux Fundamentals: Filesystem, CLI Mastery, Permissions & SSH](./linux/linux-fundamentals-cli-and-permissions.md)** | `~8 min` | Structured foundation covering the Linux Filesystem Hierarchy Standard (FHS), user/shadow identity mechanics, octal & special permissions (SUID/SGID/Sticky), POSIX ACLs, extended attributes, text-processing pipelines, tmux, and SSH bastion hardening. |
| **[Linux Processes, /proc Internals, Systemd Sandboxing & Capabilities](./linux/linux-processes-systemd-and-internals.md)** | `~6 min` | Intermediate deep dive into Linux runtime internals: inspecting `/proc/<pid>/`, tracing syscalls with `strace`, `systemd` unit administration & security sandboxing, dynamic linker resolution (`ld.so`), and the Linux Capabilities model. |
| **[Linux Networking, Socket Diagnostics, Packet Capture & Firewalls](./linux/linux-networking-firewalls-and-diagnostics.md)** | `~5 min` | Practical Linux networking manual covering `iproute2`, network namespaces, `ss` and `/proc/net/tcp` socket inspection, DNS & TLS diagnostics, `tcpdump` BPF filters, and Netfilter (`nftables` / `iptables`) firewall architecture. |
| **[Linux Security Architecture: Namespaces, eBPF, PAM, AppArmor/SELinux & Auditd](./linux/linux-security-auditing-kernel-and-mac.md)** | `~6 min` | Advanced Linux security architecture and defensive auditing reference covering kernel namespaces, cgroups v2, seccomp-bpf, eBPF observability, PAM stack semantics, AppArmor & SELinux Mandatory Access Control, auditd syscall monitoring, and sysctl hardening. |

---

## 🔑 4. Privilege Escalation & Container Breakouts

**[`^        back to top        ^`](#overview)**

> Step-by-step local privilege escalation and environment breakout checklists for Windows, Linux, Docker containers, and restricted shells.

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Windows Privilege Escalation – Complete Field Checklist](./privilege-escalation/windows-privilege-escalation.md)** | `~36 min` | Windows local privilege escalation checklist: automated enumeration, token privileges (`GodPotato`, `PrintSpoofer`), misconfigured services, unquoted paths, scheduled tasks, AlwaysInstallElevated, registry ACLs, and credential hunting. |
| **[Linux Privilege Escalation – Complete Field Checklist](./privilege-escalation/linux-privilege-escalation.md)** | `~18 min` | Linux local privilege escalation checklist: `sudo` & GTFOBins abuse, SUID/SGID binaries, Linux Capabilities, cron jobs, wildcard injection, writable `/etc/passwd` & systemd units, NFS `no_root_squash`, and kernel exploitation. |
| **[Docker Pentesting & Container Escape Techniques](./privilege-escalation/docker-and-container-escape.md)** | `~7 min` | Enumerating container runtimes and breaking out to the underlying Linux host via exposed `docker.sock`, `--privileged` mode, dangerous Linux capabilities (`CAP_SYS_ADMIN`, `CAP_SYS_MODULE`), cgroups `release_agent`, and host filesystem mounts. |
| **[Restricted Linux Shells, Jail Escapes & Environment Breakouts](./privilege-escalation/restricted-shells-and-breakout.md)** | `~6 min` | Escaping `rbash`, restricted PATH/environment shells, editors (`vim`, `less`, `man`), language interpreters, SSH command restrictions, and chroot environments. |

---

## 🔬 5. Reversing, Binary Architecture & Debugging

**[`^        back to top        ^`](#overview)**

> Low-level binary internals and debugger workflows for Linux ELF64 (`x86-64 ABI`, mitigations, `GDB`) and Windows `PE32+` (`PEB`/`TEB`, syscalls, kernel callbacks, `WinDbg`).

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Linux ELF64 Internals, x86-64 Calling Conventions, Mitigations & GDB Debugging](./reversing/elf-x64-architecture-and-gdb-debugging.md)** | `~6 min` | Architectural guide to Linux 64-bit ELF binaries: virtual memory layout, sections vs segments, System V AMD64 registers & stack frames, modern compiler mitigations (`NX`, `Canaries`, `PIE`, `Full RELRO`, `CET`), and static/dynamic debugging with `readelf`, `objdump`, and `gdb`. |
| **[Windows PE32+ Anatomy, PEB/TEB, Kernel Call Path & WinDbg Reference](./reversing/windows-pe-internals-and-windbg-architecture.md)** | `~5 min` | Deep architectural reference for Windows binaries and internals: PE32+ headers & Data Directories, PEB/TEB runtime structures, the Win32-to-ntoskrnl syscall & IRP path, documented kernel notification callbacks, and essential WinDbg inspection commands. |

---

## 🌐 6. Modern Web & API Exploitation

**[`^        back to top        ^`](#overview)**

> Payloads, filter bypasses, and testing workflows for modern Web applications, SSO/OAuth/JWT, GraphQL, HTTP/2 Request Smuggling, Race Conditions, CSPT, ORM Leaks, and server-side injections.

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[JWT (JSON Web Token) Exploitation Playbook](./web-api/jwt-json-web-token-attacks.md)** | `~15 min` | Testing and exploiting JSON Web Tokens: `alg: none`, RSA-to-HMAC key confusion, weak secret cracking, `kid` path traversal/SQLi, and `jku`/`jwk`/`x5u` header key injection. |
| **[OAuth 2.0, OIDC & SAML Authentication Attacks](./web-api/oauth-and-saml-attacks.md)** | `~8 min` | Attacking modern SSO and federated authentication flows: OAuth `redirect_uri` & token theft, missing `state`, scope escalation, and SAML XML Signature Wrapping (XSW) & assertion tampering. |
| **[GraphQL Reconnaissance & Exploitation Playbook](./web-api/graphql-injection.md)** | `~11 min` | Enumerating and exploiting GraphQL APIs: introspection queries, schema reconstruction when introspection is disabled (Clairvoyance), query batching brute-force, field directives, and resolver injections. |
| **[HTTP Request Smuggling (CL.TE, TE.CL & HTTP/2 Desync)](./web-api/http-request-smuggling.md)** | `~9 min` | Exploiting front-end / back-end HTTP parsing discrepancies across HTTP/1.1 (`CL.TE`, `TE.CL`, `TE.TE`) and HTTP/2 downgrade (`H2.CL`, `H2.TE`), plus reverse-proxy routing misconfigurations. |
| **[Race Conditions & Single-Packet Attack Playbook](./web-api/race-conditions.md)** | `~4 min` | Detecting and exploiting multi-threaded & asynchronous race conditions: limit-overrun attacks (coupons, balances, votes), HTTP/2 single-packet synchronization, and partial-construction TOCTOU states. |
| **[Client-Side & Server-Side Prototype Pollution](./web-api/prototype-pollution.md)** | `~5 min` | Exploiting JavaScript `__proto__` and `constructor.prototype` pollution on both client-side DOM gadgets (leading to XSS) and Node.js server-side runtimes (leading to auth bypass and RCE via `child_process`). |
| **[Modern Web Attacks: Client-Side Path Traversal (CSPT) & ORM Leaks](./web-api/client-side-path-traversal-and-orm-leak.md)** | `~7 min` | Up-to-date 2025–2026 web vulnerability classes: chaining Client-Side Path Traversal (CSPT) into CSRF/XSS/ATO, and extracting sensitive fields character-by-character through relational ORM filter/startswith side-channels. |
| **[Server-Side Request Forgery (SSRF) & Cloud IMDS Exploitation](./web-api/ssrf-and-cloud-metadata.md)** | `~12 min` | Bypassing URL parsers and IP blacklists to achieve internal network pivoting, cloud instance metadata credential theft (AWS IMDSv1/v2, GCP, Azure, DigitalOcean), protocol smuggling (`gopher://`), and DNS Rebinding. |
| **[Server-Side Template Injection (SSTI) to RCE](./web-api/ssti-server-side-template-injection.md)** | `~6 min` | Fingerprinting template engines and escalating Server-Side Template Injection to Remote Code Execution across Python (Jinja2, Mako, Tornado), PHP (Twig, Smarty), Java (Freemarker, Velocity, Thymeleaf), Ruby (ERB), and Node.js. |
| **[XML External Entity (XXE) Injection Playbook](./web-api/xxe-xml-external-entity.md)** | `~14 min` | Exploiting XML parsers for arbitrary file read, SSRF, and RCE: classic external entities, blind out-of-band parameter entities via external DTDs, error-based XXE, and hidden XML surfaces (`SVG`, `DOCX`, `XLSX`, `SOAP`). |
| **[Insecure Deserialization Across Languages](./web-api/insecure-deserialization.md)** | `~3 min` | Exploiting unsafe object deserialization in Java (`ysoserial`), PHP (`phpggc`, `phar://`), .NET (`ysoserial.net`, ViewState), Python (`pickle`, `PyYAML`), Ruby (`Marshal`), and Node.js. |
| **[SQL Injection (SQLi) – Union, Error, Blind & Filter Bypass](./web-api/sql-injection-playbook.md)** | `~20 min` | SQL Injection payloads and WAF/filter bypasses across MySQL, PostgreSQL, MSSQL, Oracle, and SQLite – including file read/write and OS command execution primitives. |
| **[NoSQL Injection (MongoDB) & LDAP Injection](./web-api/nosql-and-ldap-injection.md)** | `~8 min` | Bypassing authentication and extracting data blind via MongoDB operator injection (`$ne`, `$gt`, `$regex`, JavaScript `$where`) and Active Directory / web LDAP filter injection. |
| **[Cross-Site Scripting (XSS), Filter Evasion & DOM Clobbering](./web-api/xss-and-dom-clobbering.md)** | `~16 min` | Modern XSS exploitation vectors, context-specific polyglots, WAF & Content-Security-Policy (CSP) bypasses, SVG/MathML payloads, and HTML DOM Clobbering. |
| **[OS Command Injection & Shell Filter Bypass](./web-api/command-injection.md)** | `~9 min` | Executing arbitrary OS commands on Linux and Windows targets, out-of-band DNS/HTTP data exfiltration, and bypassing space, slash, quote, and keyword blacklists (`$IFS`, brace expansion, wildcards, variable slicing). |
| **[File Upload Bypass, LFI to RCE & Path Traversal](./web-api/file-upload-and-lfi-traversal.md)** | `~22 min` | Bypassing extension, MIME, and magic-byte upload filters (polyglots, `.htaccess`, `.user.ini`, SVG/ZIP slip) and escalating Local File Inclusion (LFI) to RCE via PHP filter chains, `/proc/self/environ`, session files, and log poisoning. |
| **[CORS Misconfigurations, CSRF, Mass Assignment & Account Takeover](./web-api/cors-csrf-and-account-takeover.md)** | `~19 min` | Chaining client-side and business-logic flaws into full Account Takeover: arbitrary origin reflection & `null` origin CORS, SameSite cookie & CSRF bypasses, password reset poisoning, IDOR, Mass Assignment, and Open Redirects. |
| **[API Key Verification & Supply-Chain Dependency Confusion](./web-api/api-keys-and-dependency-confusion.md)** | `~6 min` | Validating leaked third-party API tokens/keys quickly during assessments, exploiting exposed `.git` repositories, and executing supply-chain Dependency Confusion attacks against private internal package names. |

---

## 📱 7. Mobile Security & Source Code Review

**[`^        back to top        ^`](#overview)**

> Android APK & iOS IPA security architecture aligned with OWASP MASVS, TLS pinning mechanics, and multi-language white-box source code auditing (`ripgrep` / taint tracking).

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Mobile Application Security Architecture & Auditing (Android, iOS & OWASP MASVS)](./mobile/android-and-ios-security-assessment.md)** | `~5 min` | Android and iOS security testing guide aligned with OWASP MASVS: APK & IPA internals, exported components, deep links, WebView & Info.plist configuration review, Keystore/Keychain data protection, and TLS SPKI pinning. |
| **[Secure Source Code Review Methodology & Multi-Language Sink Hunting](./mobile/secure-source-code-review-methodology.md)** | `~5 min` | Practical white-box source code auditing handbook: 5-phase review workflow, dangerous execution/deserialization/SQL/path/SSRF/TOCTOU sinks paired with secure remediations, and ready-to-run `ripgrep` sink-hunting queries across Python, JS/TS, Java, Go, PHP, and C#. |

---

## ☁️ 8. Cloud, Kubernetes & CI/CD Supply Chain

**[`^        back to top        ^`](#overview)**

> Assessing AWS, Azure / Microsoft Entra ID, Kubernetes clusters, and modern CI/CD pipelines (GitHub Actions, GitLab CI, Azure DevOps, and enterprise secrets).

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[AWS Cloud Pentesting Playbook: IAM, Metadata, S3, EC2, Lambda & SSM](./cloud-cicd/aws-pentesting-playbook.md)** | `~24 min` | End-to-end AWS offensive security reference: credential & token enumeration, IAM privilege escalation paths, EC2 & IMDSv2 metadata, S3 bucket exploitation, Lambda persistence/backdoors, SSM command execution, DynamoDB, and Cognito. |
| **[Azure & Microsoft Entra ID Pentesting Playbook](./cloud-cicd/azure-and-entra-id-playbook.md)** | `~43 min` | Azure & Entra ID testing playbook: token & tenant enumeration, Conditional Access bypasses, Azure AD Connect credential extraction, Managed Identities, KeyVault, Microsoft Intune, Storage Blobs, Automation Runbooks, VMs, and Persistence. |
| **[Kubernetes Cluster Pentesting & Pod Breakout Playbook](./cloud-cicd/kubernetes-pentesting.md)** | `~9 min` | Attacking Kubernetes clusters from compromised pods or leaked kubeconfigs: ServiceAccount JWT abuse, RBAC privilege escalation (`create pods`, `secrets`, `impersonate`), unauthenticated Kubelet API RCE, `etcd` secret dumping, and node breakouts. |
| **[CI/CD Pipeline Exploitation (GitHub Actions, GitLab CI, Azure DevOps) & Secrets](./cloud-cicd/cicd-pipelines-and-secrets.md)** | `~14 min` | Modern CI/CD & software supply-chain exploitation: GitHub Actions `pull_request_target` pwn requests, `GITHUB_TOKEN` & OIDC token abuse, self-hosted runner takeover, GitLab CI & Azure DevOps pipelines, package managers, and enterprise secrets hunting. |

---

## 📡 9. Network Protocols, Wireless & Hardware Security

**[`^        back to top        ^`](#overview)**

> Enterprise protocol security auditing (`SMB`, `NFS`, `SNMP`, `LDAP/LDAPS`, `DNS`, `SSH`, `RDP`, `TLS`) plus wireless (`WPA2`/`WPA3-SAE`/`802.1X`, `BLE`, `RFID`) and hardware/boot protections (`TPM 2.0`, `LUKS2`, `BitLocker`).

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[Enterprise Network Protocols: Security Architecture, Auditing & Hardening](./network-wireless/enterprise-network-protocols-security-and-auditing.md)** | `~5 min` | Architectural security and auditing reference for core enterprise protocols (`SMB`, `NFS`, `SNMP`, `LDAP/LDAPS`, `DNS`, `SSH`, `RDP`, `TLS`): protocol mechanics, high-risk misconfigurations, non-destructive verification commands, and hardening baselines. |
| **[Wireless (WPA2/WPA3/802.1X, BLE, RFID) & Physical/Boot Security Architecture](./network-wireless/wireless-wpa3-ble-rfid-and-hardware-security.md)** | `~5 min` | Architectural breakdown of wireless and physical security controls: WPA2-PSK vs WPA3-SAE & 802.1X EAP-TLS, Bluetooth Low Energy (BLE) GATT & LE Secure Connections, RFID/NFC smartcards (LF/Mifare Classic vs DESFire EV3), 802.1X/MACsec wired NAC, DMA/USB defenses, and TPM 2.0 + LUKS2/BitLocker full-disk encryption. |

---

## 🧠 10. AI, LLM & Autonomous Agent Security

**[`^        back to top        ^`](#overview)**

> Testing Large Language Models, RAG applications, and tool-using AI agents for Direct/Indirect Prompt Injection, System Prompt Extraction, and Function-Call Hijacking.

| Guide / Playbook | Time | Summary |
| :--- | :---: | :--- |
| **[AI, LLM & Autonomous Agent Pentesting: Prompt Injection & Tool Hijacking](./ai-llm/llm-prompt-injection-and-agent-attacks.md)** | `~14 min` | Up-to-date offensive security playbook for Large Language Models, RAG pipelines, and tool-using AI Agents: system prompt extraction, direct & indirect prompt injection, special token injection, function-call/tool hijacking, markdown/image data exfiltration, cross-agent poisoning, and automated scanning (`garak`, `julius`). |

