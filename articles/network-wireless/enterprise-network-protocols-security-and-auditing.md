# Enterprise Network Protocols: Security Architecture, Auditing & Hardening

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Network & Wireless / Infrastructure Protocols` · **Reading Time:** `~5 min`  
> **Topics:** `smb-signing`, `nfsv4-kerberos`, `snmpv3`, `ldaps-channel-binding`, `dns-axfr-dnssec`, `rdp-nla`, `tls13`  
>
> Architectural security and auditing reference for core enterprise protocols (`SMB`, `NFS`, `SNMP`, `LDAP/LDAPS`, `DNS`, `SSH`, `RDP`, `TLS`): protocol mechanics, high-risk misconfigurations, non-destructive verification commands, and hardening baselines.

---

## Overview

- [1. Protocol Security Assessment & Hardening Matrix](#1-protocol-security-assessment--hardening-matrix)
- [2. Non-Destructive Protocol Auditing & Verification Commands](#2-non-destructive-protocol-auditing--verification-commands)
  - [SMB Signing, Dialect & Access Verification](#smb-signing-dialect--access-verification)
  - [NFS Export Policy Auditing](#nfs-export-policy-auditing)
  - [SNMP Version & Configuration Auditing](#snmp-version--configuration-auditing)
  - [LDAP / LDAPS & TLS Posture Auditing](#ldap--ldaps--tls-posture-auditing)
  - [DNS Zone Transfer (`AXFR`) & Security Configuration Checks](#dns-zone-transfer-axfr--security-configuration-checks)

---

## 1. Protocol Security Assessment & Hardening Matrix

Enterprise internal networks rely on foundational file-sharing, directory, management, and naming protocols whose legacy defaults often prioritize backwards compatibility over cryptographic integrity.

| Protocol | Default Port(s) | Common High-Risk Misconfigurations | Secure Architecture & Remediation |
| :--- | :---: | :--- | :--- |
| **SMB** | `445/tcp` | SMBv1 enabled; **SMB Signing not required** (enabling MitM relay); anonymous/guest null sessions | Disable SMBv1; enforce **SMB Signing (`RequireSecuritySignature`)** and SMBv3 Encryption on sensitive shares |
| **NFS** | `2049/tcp` | World-exported shares (`*`); **`no_root_squash`** (trusting client UID 0 as server root); UID spoofing on AUTH_SYS (NFSv3) | Enforce `root_squash` (default); restrict exports to explicit VLANs; migrate to **NFSv4 with Kerberos (`sec=krb5p`)** |
| **SNMP** | `161/udp` | SNMPv1/v2c with plaintext default community strings (`public`, `private`) or RW MIB access exposing configs/ARP/processes | Disable SNMPv1/v2c; enforce **SNMPv3 `authPriv`** (SHA-2 + AES) with strict read-only MIB views and management ACLs |
| **LDAP / LDAPS** | `389/tcp`, `636/tcp` | Anonymous bind leaking directory attributes; missing **LDAP Signing** and **LDAPS Channel Binding** (enabling relay to LDAP/ADCS) | Require **LDAP Signing (`LdapServerIntegrity=2`)** and **LDAPS Channel Binding (`LdapEnforceChannelBinding=2`)** |
| **DNS** | `53/udp,tcp` | Unrestricted Zone Transfers (`AXFR`) to arbitrary hosts; open recursion; dynamic updates (`nsupdate`) without Kerberos `GSS-TSIG` | Restrict `allow-transfer` to secondary NS IPs with TSIG keys; enforce **Secure-Only Dynamic Updates** in AD DNS |
| **SSH** | `22/tcp` | Password auth brute-force, `PermitRootLogin yes`, outdated legacy algorithms (`ssh-rsa` SHA-1, `cbc` ciphers), exposed agent forwarding | Ed25519/ECDSA keys or SSH Certificates, `PermitRootLogin no`, modern AEAD ciphers (`chacha20-poly1305`, `aes256-gcm`) |
| **RDP** | `3389/tcp` | Network Level Authentication (**NLA**) disabled; exposed directly to internet without VPN/RD Gateway; NTLM hash exposure on compromised jump hosts | Enforce **NLA + TLS**, require MFA/RD Gateway, use **RestrictedAdmin** / **Remote Credential Guard** for administrative sessions |
| **TLS / HTTPS** | `443/tcp` | TLS 1.0/1.1 enabled, weak cipher suites, self-signed/expired certs, missing HSTS or mTLS on internal service-to-service APIs | Enforce **TLS 1.2+ / TLS 1.3**, AEAD ECDHE suites, automated ACME certificate lifecycle, and mTLS for zero-trust microservices |

---

## 2. Non-Destructive Protocol Auditing & Verification Commands

### SMB Signing, Dialect & Access Verification

```shell
# Verify SMB dialect (SMBv1 vs SMBv2/3) and whether SMB Signing is enabled vs required
nmap -p 445 --script smb-protocols,smb2-security-mode <target_ip>

# Check Windows Server SMB signing & encryption configuration via PowerShell
# Get-SmbServerConfiguration | Select EnableSMB1Protocol, EnableSecuritySignature, RequireSecuritySignature, EncryptData
```

### NFS Export Policy Auditing

```shell
# Inspect exported NFS directories and allowed client subnets
showmount -e <target_ip>
nmap -p 111,2049 --script nfs-showmount,nfs-ls <target_ip>

# On the NFS server itself, audit /etc/exports for unsafe 'no_root_squash' or wildcard '*' rules
grep -vE "^\s*(#|$)" /etc/exports /etc/exports.d/*.exports 2>/dev/null
```

### SNMP Version & Configuration Auditing

```shell
# Check supported SNMP protocol versions and whether v3 authentication is enforced
nmap -sU -p 161 --script snmp-info <target_ip>

# Test authenticated SNMPv3 query (authPriv with SHA-256 and AES)
snmpwalk -v3 -l authPriv -u <snmp_user> -a SHA-256 -A '<AuthPass>' -x AES -X '<PrivPass>' <target_ip> system
```

### LDAP / LDAPS & TLS Posture Auditing

```shell
# Check LDAP rootDSE metadata (namingContexts, supportedSASLMechanisms, TLS support)
ldapsearch -x -H ldap://<target_ip> -b "" -s base "(objectclass=*)" namingContexts supportedSASLMechanisms

# Verify LDAPS (636) or HTTPS (443) TLS protocol versions, cipher suites, and certificate validity
testssl.sh --protocols --std --server-defaults <target_ip>:636
```

### DNS Zone Transfer (`AXFR`) & Security Configuration Checks

```shell
# Verify that unauthorized AXFR zone transfers are properly refused by authoritative name servers
dig @<nameserver_ip> <domain.corp> AXFR

# Validate DNSSEC chain of trust (+dnssec) and CAA certificate issuance restrictions
dig <domain.com> SOA CAA DNSKEY +dnssec +multi
```

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
