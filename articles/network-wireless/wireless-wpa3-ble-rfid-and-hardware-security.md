# Wireless (WPA2/WPA3/802.1X, BLE, RFID) & Physical/Boot Security Architecture

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Network & Wireless / Wireless & Hardware Security` · **Reading Time:** `~5 min`  
> **Topics:** `wpa3-sae`, `802.1x-eap-tls`, `802.11w-pmf`, `ble-gatt`, `mifare-desfire`, `macsec`, `uefi-secure-boot`, `tpm2-luks2-bitlocker`  
>
> Architectural breakdown of wireless and physical security controls: WPA2-PSK vs WPA3-SAE & 802.1X EAP-TLS, Bluetooth Low Energy (BLE) GATT & LE Secure Connections, RFID/NFC smartcards (LF/Mifare Classic vs DESFire EV3), 802.1X/MACsec wired NAC, DMA/USB defenses, and TPM 2.0 + LUKS2/BitLocker full-disk encryption.

---

## Overview

- [1. Wi-Fi (`802.11`) Security Evolution: `WPA2` vs `WPA3` & `802.1X`](#1-wi-fi-80211-security-evolution-wpa2-vs-wpa3--8021x)
  - [Enterprise `802.1X` EAP Methods Comparison](#enterprise-8021x-eap-methods-comparison)
- [2. Bluetooth Classic & Bluetooth Low Energy (`BLE`) Architecture](#2-bluetooth-classic--bluetooth-low-energy-ble-architecture)
  - [BLE `GAP` & `GATT` Model](#ble-gap--gatt-model)
  - [BLE Pairing & Security Modes](#ble-pairing--security-modes)
- [3. RFID & NFC Smartcard Architecture](#3-rfid--nfc-smartcard-architecture)
- [4. Physical, Wired NAC, Boot Integrity & Full-Disk Encryption](#4-physical-wired-nac-boot-integrity--full-disk-encryption)
  - [Wired Port Security: `802.1X` NAC & `MACsec`](#wired-port-security-8021x-nac--macsec)
  - [DMA, USB & Evil-Maid Boot Defenses](#dma-usb--evil-maid-boot-defenses)

---

## 1. Wi-Fi (`802.11`) Security Evolution: `WPA2` vs `WPA3` & `802.1X`

| Standard | Authentication & Key Exchange | Encryption Cipher | Architectural Strengths & Weaknesses |
| :--- | :--- | :--- | :--- |
| **WEP** *(Obsolete)* | Shared 40/104-bit static key + 24-bit IV | RC4 stream cipher | Broken: 24-bit IV reuse allows statistical key recovery within minutes |
| **WPA2-Personal (`PSK`)** | 4-Way EAPOL Handshake deriving `PTK` from static `PMK` (`PBKDF2(passphrase, SSID)`) | `AES-CCMP-128` | Offline dictionary risk: capturing a single 4-Way Handshake or `PMKID` permits offline passphrase guessing; no forward secrecy if PSK leaks |
| **WPA3-Personal (`SAE`)** | **Simultaneous Authentication of Equals (Dragonfly)** zero-knowledge PAKE | `AES-CCMP-128` / `GCMP-256` | **Defeats offline dictionary cracking** and provides **Forward Secrecy**; mandates `802.11w` Protected Management Frames (PMF) against deauth spoofing |
| **WPA2/WPA3-Enterprise** | **`IEEE 802.1X` / EAP** via RADIUS (`FreeRADIUS` / `NPS`) issuing unique per-session `PMK` | `AES-CCMP` / `GCMP-256` (192-bit CNSA mode) | Individual user/device revocation and zero shared passphrase; security depends critically on **client validation of the RADIUS server certificate** |

### Enterprise `802.1X` EAP Methods Comparison

- **`EAP-TLS` (Gold Standard):** Mutual certificate authentication (both RADIUS server and client endpoint present X.509 certificates, ideally backed by TPM / SmartCard / MDM). Immune to credential-harvesting rogue AP ("Evil Twin") attacks because clients never transmit a password or MSCHAPv2 challenge.
- **`PEAP-MSCHAPv2` / `EAP-TTLS`:** Outer TLS tunnel protects inner password/MSCHAPv2 exchange. **Critical Auditing Point:** If client endpoints do *not* strictly pin the RADIUS CA and `ServerNames` CN/SAN, a rogue AP presenting an untrusted certificate can coerce clients into completing the inner authentication handshake.
- **`WPA3-Personal` Transition Mode Pitfall:** Running an SSID simultaneously in `WPA2-PSK + WPA3-SAE` transition mode allows downgrade to `WPA2-PSK` if clients accept WPA2 beacons – use dedicated WPA3-only or `802.1X` SSIDs for high-security networks, and enforce **`802.11w` PMF Required** to prevent unauthenticated deauthentication/disassociation frames.

---

## 2. Bluetooth Classic & Bluetooth Low Energy (`BLE`) Architecture

### BLE `GAP` & `GATT` Model

Bluetooth Low Energy devices communicate through two layers:
- **`GAP` (Generic Access Profile):** Controls advertising packets, device discoverability, and connection roles (*Peripheral* vs *Central*).
- **`GATT` (Generic Attribute Profile):** Exposes hierarchical **Services → Characteristics → Descriptors** identified by 16-bit or 128-bit UUIDs over the `ATT` protocol (`Read`, `Write`, `Notify`, `Indicate`).

### BLE Pairing & Security Modes

| Pairing Association Model | MITM Protection | How Keys Are Established |
| :--- | :---: | :--- |
| **Just Works** | None | Unauthenticated key exchange (used by headless sensors without screens/buttons); vulnerable to active MitM during initial pairing |
| **Legacy 6-Digit Passkey** | Moderate | Weak in BLE 4.0/4.1 legacy pairing (20 bits of entropy predictable across commitment rounds); much stronger under **BLE 4.2+ LE Secure Connections (ECDH P-256)** |
| **Numeric Comparison (LE Secure Connections)** | Strong | ECDH P-256 elliptic-curve Diffie-Hellman key agreement + user confirms matching 6-digit code on both displays |
| **Out-of-Band (`OOB`, e.g., NFC tap)** | Strong | Cryptographic key material exchanged over secondary short-range NFC channel |

> [!TIP]
> When auditing IoT/mobile BLE peripherals, verify that sensitive GATT Characteristics enforce **link-layer encryption with authenticated LE Secure Connections pairing** rather than relying solely on obscure 128-bit UUIDs or unauthenticated application-layer commands.

---

## 3. RFID & NFC Smartcard Architecture

| Technology | Frequency | Security Assessment |
| :--- | :---: | :--- |
| **LF Proximity (`EM410x`, `HID Prox`)** | `125 kHz` | Passive, unencrypted static UID broadcast – trivially cloned onto programmable T5577 fobs; **never** suitable for high-security physical access |
| **Mifare Classic (`1K` / `4K`)** | `13.56 MHz` (`ISO 14443-A`) | Proprietary 48-bit **Crypto-1** stream cipher with weak PRNG; vulnerable to well-known cryptographic key-recovery attacks (Darkside, Nested, Hardnested) |
| **Mifare DESFire `EV2` / `EV3` & SmartMX** | `13.56 MHz` (`ISO 14443-A`) | Hardware **AES-128** mutual challenge-response authentication, diversified per-card keys (`CMAC`), and proximity distance-bounding checks (recommended enterprise standard) |

---

## 4. Physical, Wired NAC, Boot Integrity & Full-Disk Encryption

### Wired Port Security: `802.1X` NAC & `MACsec`

- **MAC Address Bypass (MAB)** alone is *not* cryptographic security, as MAC addresses are visible on the wire and trivially spoofable.
- High-security wired ports should enforce **`IEEE 802.1X` EAP-TLS** tied to dynamic VLAN assignment, paired with **`IEEE 802.1AE` (`MACsec`)** Layer-2 hop-by-hop frame encryption to defeat passive network taps.

### DMA, USB & Evil-Maid Boot Defenses

1. **Direct Memory Access (DMA) & Peripheral Protection:**
   - Enable **Kernel DMA Protection / IOMMU (`Intel VT-d` / `AMD-Vi`)** in UEFI firmware so Thunderbolt / USB4 / PCIe peripherals cannot read physical RAM before OS login.
   - Use **USBGuard** on Linux kiosks/servers to allowlist authorized USB device classes and block unexpected USB HID keyboard/network interfaces.
2. **Measured Boot & Full-Disk Encryption (`BitLocker` & `LUKS2`):**
   - **UEFI Secure Boot** verifies cryptographic signatures on bootloaders (`shim` → `GRUB` → `vmlinuz` / `bootmgfw.efi` → `winload.efi`), while **TPM 2.0 Platform Configuration Registers (`PCRs`)** measure each boot component hash before unsealing disk keys.
   - **Windows BitLocker Best Practice:** Avoid **TPM-only** unsealing on high-risk laptops if physical DMA/interposer threat models apply – enforce **TPM + Pre-Boot PIN (`TPMAndPIN`)** and disable standby states that leave keys unsealed in RAM.
   - **Linux `LUKS2` Best Practice:** Use `cryptsetup` **LUKS2** with `Argon2id` memory-hard KDF (`cryptsetup luksDump /dev/nvme0n1p3`) and `systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 --tpm2-with-pin=yes` with a password-protected UEFI setup and disabled external boot order.

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
