# Linux Networking, Socket Diagnostics, Packet Capture & Firewalls

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Linux / Intermediate Networking` · **Reading Time:** `~5 min`  
> **Topics:** `iproute2`, `ss`, `proc-net-tcp`, `resolvectl`, `dig`, `tcpdump`, `netfilter`, `nftables`, `iptables`  
>
> Practical Linux networking manual covering `iproute2`, network namespaces, `ss` and `/proc/net/tcp` socket inspection, DNS & TLS diagnostics, `tcpdump` BPF filters, and Netfilter (`nftables` / `iptables`) firewall architecture.

---

## Overview

- [1. Modern Network Configuration (`iproute2`)](#1-modern-network-configuration-iproute2)
- [2. Socket, Port & Service Diagnostics (`ss` & `/proc/net`)](#2-socket-port--service-diagnostics-ss--procnet)
  - [Decoding `/proc/net/tcp` Without Tools](#decoding-procnettcp-without-tools)
- [3. DNS, Name Resolution & TLS Diagnostics](#3-dns-name-resolution--tls-diagnostics)
- [4. Packet Capture & Analysis (`tcpdump`)](#4-packet-capture--analysis-tcpdump)
- [5. Linux Firewalls: Netfilter, `nftables`, `iptables` & `ufw`](#5-linux-firewalls-netfilter-nftables-iptables--ufw)
  - [Auditing & Configuring `nftables` (Modern Default)](#auditing--configuring-nftables-modern-default)
  - [Auditing `iptables` & `ufw`](#auditing-iptables--ufw)

---

## 1. Modern Network Configuration (`iproute2`)

Modern Linux distributions replace legacy `net-tools` (`ifconfig`, `route`, `arp`, `netstat`) with **`iproute2`** (`ip`, `ss`, `bridge`, `tc`), which communicates directly with the kernel over Netlink sockets.

```shell
# Show interfaces, link state, MAC addresses, and IPv4/IPv6 CIDR assignments
ip -br link show
ip -br -c addr show

# Show main routing table and check which interface/gateway routes to a specific IP
ip route show
ip route get 10.20.30.40

# Inspect the ARP / IPv6 Neighbor Discovery cache (REACHABLE, STALE, FAILED)
ip neigh show

# Inspect isolated Linux Network Namespaces (used by containers, VPNs, virtual routers)
sudo ip netns list
sudo ip netns exec <ns_name> ip -br addr
```

---

## 2. Socket, Port & Service Diagnostics (`ss` & `/proc/net`)

```shell
# List all listening (-l) TCP (-t) and UDP (-u) sockets with numeric ports (-n) and owning PIDs (-p)
sudo ss -tulnp

# Show all established TCP connections with timer, congestion window, and internal socket info
sudo ss -ti state established

# Filter sockets by port or destination subnet using ss filter expressions
sudo ss -tnp '( sport = :443 or dport = :443 )'
sudo ss -tn dst 10.0.0.0/8

# Inspect UNIX domain sockets listening on the host (Docker, systemd, DBs, agents)
sudo ss -xlnp
```

### Decoding `/proc/net/tcp` Without Tools

On minimal containers lacking `ss`, `netstat`, and `lsof`, `/proc/net/tcp` exposes active sockets in little-endian hexadecimal (`IP:PORT` and `st=0A` for `TCP_LISTEN`):

```shell
# Decode listening IPv4 TCP ports purely with awk from /proc/net/tcp
awk 'NR>1 && $4=="0A" {
  split($2, a, ":");
  ip = sprintf("%d.%d.%d.%d", "0x"substr(a[1],7,2), "0x"substr(a[1],5,2), "0x"substr(a[1],3,2), "0x"substr(a[1],1,2));
  port = sprintf("%d", "0x"a[2]);
  printf "LISTEN %s:%d (uid=%s inode=%s)\n", ip, port, $8, $10
}' /proc/net/tcp
```

---

## 3. DNS, Name Resolution & TLS Diagnostics

```shell
# Check name resolution order (files, resolve, dns, myhostname)
grep ^hosts: /etc/nsswitch.conf

# Inspect systemd-resolved per-interface DNS servers, search domains, and DNSSEC state
resolvectl status

# Query specific record types with clean answer output and trace delegation from root servers
dig +noall +answer example.com A AAAA MX TXT
dig @1.1.1.1 example.com ANY +short
dig +trace example.com

# Reverse PTR lookup
dig -x 93.184.216.34 +short

# Inspect TLS handshake, certificate chain, SANs, validity dates, and negotiated cipher
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Test HTTP/HTTPS endpoint forcing a custom IP resolution without editing /etc/hosts
curl -iskv --resolve app.internal.corp:443:10.10.20.5 https://app.internal.corp/health
```

---

## 4. Packet Capture & Analysis (`tcpdump`)

```shell
# List available capture interfaces
sudo tcpdump -D

# Capture on eth0 without DNS/port name resolution (-nn), showing timestamps & verbose headers
sudo tcpdump -i eth0 -nn -vvv -c 50

# Capture specific traffic to a PCAP file for offline Wireshark / tshark inspection
sudo tcpdump -i eth0 -nn -s 0 -w /tmp/capture.pcap 'tcp port 443 and host 10.10.20.5'

# Display ASCII/hex payload (-A / -X) for unencrypted protocol debugging (HTTP, DNS, SMTP)
sudo tcpdump -i any -nn -A 'port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'

# Detect TCP SYN packets (connection attempts) or RST packets (rejected ports)
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'
```

---

## 5. Linux Firewalls: Netfilter, `nftables`, `iptables` & `ufw`

```text
                       ┌──────────────────┐
Incoming Packet ─────► │   PREROUTING     │ (DNAT / conntrack)
                       └────────┬─────────┘
                                │
                       ┌────────▼─────────┐
                       │ Routing Decision │
                       └───┬──────────┬───┘
          Local IP         │          │         Forwarded IP
                ┌──────────▼──┐    ┌──▼──────────┐
                │    INPUT    │    │   FORWARD   │
                └──────┬──────┘    └──────┬──────┘
                       │                  │
               ┌───────▼────────┐         │
               │ Local Process  │         │
               └───────┬────────┘         │
                       │                  │
                ┌──────▼──────┐           │
                │   OUTPUT    │           │
                └──────┬──────┘           │
                       └────────┬─────────┘
                       ┌────────▼─────────┐
                       │   POSTROUTING    │ (SNAT / Masquerade)
                       └────────┬─────────┘
                                ▼
                         Outgoing Packet
```

### Auditing & Configuring `nftables` (Modern Default)

```shell
# Dump the complete active nftables ruleset
sudo nft list ruleset

# Minimal default-drop host firewall in /etc/nftables.conf
cat << 'EOF'
table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        iif "lo" accept
        ip protocol icmp accept
        ip6 nexthdr ipv6-icmp accept
        tcp dport { 22, 443 } ct state new accept
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
EOF
```

### Auditing `iptables` & `ufw`

```shell
# Inspect all filter and NAT chains with packet/byte counters and line numbers
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -L -n -v --line-numbers

# UFW status and numbered rules
sudo ufw status numbered
```

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
