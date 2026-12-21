# Mobile Application Security Architecture & Auditing (Android, iOS & OWASP MASVS)

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Mobile & Code Review / Mobile Security` · **Reading Time:** `~5 min`  
> **Topics:** `android`, `apk-manifest`, `adb`, `jadx`, `webview`, `ios-ipa`, `keychain`, `ats`, `certificate-pinning`, `owasp-masvs`  
>
> Android and iOS security testing guide aligned with OWASP MASVS: APK & IPA internals, exported components, deep links, WebView & Info.plist configuration review, Keystore/Keychain data protection, and TLS SPKI pinning.

---

## Overview

- [1. Android Security Architecture & APK Anatomy](#1-android-security-architecture--apk-anatomy)
  - [Auditing `AndroidManifest.xml` & Exported Attack Surface](#auditing-androidmanifestxml--exported-attack-surface)
  - [`WebView` Security Checklist](#webview-security-checklist)
  - [Essential Android Inspection Commands (`adb`, `jadx`, `apksigner`)](#essential-android-inspection-commands-adb-jadx-apksigner)
- [2. iOS Security Architecture & IPA Assessment](#2-ios-security-architecture--ipa-assessment)
  - [High-Priority iOS Review Areas (OWASP MASVS)](#high-priority-ios-review-areas-owasp-masvs)
- [3. TLS & Certificate Pinning Architecture](#3-tls--certificate-pinning-architecture)

---

## 1. Android Security Architecture & APK Anatomy

Android isolates each installed application inside its own **Linux UID** and **SELinux domain**, storing private application data under `/data/data/<package_name>/` (accessible only to that app's UID on non-rooted production devices).

```text
application.apk (ZIP Archive)
├── AndroidManifest.xml       # Binary XML: package name, permissions, exported components, deep links
├── classes.dex / classes2.dex# Dalvik/ART compiled Java/Kotlin bytecode
├── lib/                      # Native C/C++ JNI shared libraries (.so) per ABI (arm64-v8a, x86_64)
├── res/ & resources.arsc     # Compiled UI layouts, strings, XML network security configs
├── assets/                   # Raw bundled files (configs, certs, Flutter/React Native bundles)
└── META-INF/                 # APK Signature Scheme v1/v2/v3/v4 certificates & digests
```

### Auditing `AndroidManifest.xml` & Exported Attack Surface

Aligned with **OWASP MASVS**, static review of `AndroidManifest.xml` focuses on component exposure and configuration flags:

| Manifest Attribute / Element | Security Risk if Misconfigured | Secure Remediation |
| :--- | :--- | :--- |
| `android:debuggable="true"` | Allows any local user via `adb` (`run-as <pkg>`) to attach JDWP debuggers and read private `/data/data` files | Must be `false` in all release builds |
| `android:allowBackup="true"` | Permits `adb backup` extraction of app data when USB debugging is authorized | Set `android:allowBackup="false"` or restrict via `dataExtractionRules` |
| `android:exported="true"` | Exposes `Activity`, `Service`, `BroadcastReceiver`, or `ContentProvider` to arbitrary third-party apps on the device | Set `exported="false"` for internal components; enforce custom `signature`-level permissions on shared IPC |
| `android:usesCleartextTraffic="true"` | Permits plaintext `http://` traffic vulnerable to network MitM | Set `false` and enforce HTTPS via `network_security_config.xml` |
| `<intent-filter>` Deep Links | Unvalidated `intent://` or custom URI scheme parameters passed into `WebView.loadUrl()` or file APIs | Prefer verified **Android App Links** (`autoVerify="true"`) and strictly validate URI host/path/origin |
| `ContentProvider` SQL / `openFile` | SQL injection in `query()` projections or path traversal (`../`) in `ParcelFileDescriptor` | Use parameterized queries and `File.getCanonicalPath()` prefix enforcement |

### `WebView` Security Checklist

When auditing Java/Kotlin code configuring `android.webkit.WebView`:
- Verify `addJavascriptInterface(...)` is never exposed to untrusted or cleartext origins.
- Ensure `setAllowFileAccess(false)` and `setAllowUniversalAccessFromFileURLs(false)` are enforced so loaded content cannot read local `/data/data/<pkg>/` files.
- Never ignore TLS errors via `handler.proceed()` inside `WebViewClient.onReceivedSslError()`.

### Essential Android Inspection Commands (`adb`, `jadx`, `apksigner`)

```shell
# List connected devices and installed third-party package names with APK paths
adb devices -l
adb shell pm list packages -3 -f

# Pull an installed APK from the device for static review
adb pull /data/app/~~.../com.example.app-.../base.apk ./app.apk

# Verify APK signature schemes (v1/v2/v3) and signing certificate details
apksigner verify --verbose --print-certs ./app.apk

# Decompile DEX bytecode & binary AndroidManifest.xml into readable Java/XML with jadx
jadx -d ./jadx_out ./app.apk

# Filter live application logs for exceptions or sensitive data written to logcat (MASVS-STORAGE)
adb shell pidof com.example.app
adb logcat --pid=<app_pid>
```

---

## 2. iOS Security Architecture & IPA Assessment

On iOS, every third-party application runs inside a strict kernel **Seatbelt sandbox**, signed by Apple/Developer provisioning profiles, with hardware-backed file and credential encryption via the **Secure Enclave**.

```text
Application.ipa (ZIP Archive)
└── Payload/
    └── AppName.app/
        ├── AppName                 # Mach-O arm64 executable binary
        ├── Info.plist              # Bundle ID, URL schemes, ATS (NSAppTransportSecurity), permissions
        ├── embedded.mobileprovision# Provisioning profile & entitlements
        ├── Frameworks/             # Bundled Swift/Obj-C dynamic frameworks & dylibs
        └── Assets.car / *.nib      # Compiled UI & asset catalogs
```

### High-Priority iOS Review Areas (OWASP MASVS)

1. **`Info.plist` & App Transport Security (`NSAppTransportSecurity`):**
   - Audit for `NSAllowsArbitraryLoads = true` or overly broad `NSExceptionDomains` disabling TLS requirements.
   - Audit registered custom URL schemes (`CFBundleURLTypes`) vs verified **Universal Links** (`apple-app-site-association`).
2. **Keychain Data Protection Classes (`kSecAttrAccessible*`):**
   - Sensitive tokens/keys should use `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (or `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` + `SecAccessControlCreateWithFlags` biometric binding), preventing migration to unencrypted backups or access while locked.
3. **Local Data Storage Leakage:**
   - Ensure secrets are **never** stored in `NSUserDefaults`, `plist` caches, CoreData/SQLite plaintext tables, URL response caches (`Cache.db`), or UI backgrounding snapshots.
4. **Mach-O Binary Hardening Flags:**

```shell
# Convert binary plist to readable XML on macOS / Linux
plutil -p Payload/AppName.app/Info.plist
# or on Linux using plistutil:
plistutil -i Payload/AppName.app/Info.plist

# Inspect Mach-O security flags (PIE, Stack Canaries, ARC) using otool or rabin2
otool -hv Payload/AppName.app/AppName
otool -I -v Payload/AppName.app/AppName | grep -E "stack_chk|objc_release"
```

---

## 3. TLS & Certificate Pinning Architecture

Certificate pinning restricts an application to trust only a specific server leaf/intermediate certificate or Subject Public Key Info (`SPKI`) SHA-256 hash, defending against compromised public CAs or rogue device trust-store certificates:

- **Android Declarative Pinning (`res/xml/network_security_config.xml`):**
  ```xml
  <network-security-config>
      <domain-config cleartextTrafficPermitted="false">
          <domain includeSubdomains="true">api.example.com</domain>
          <pin-set expiration="2027-06-01">
              <pin digest="SHA-256">Base64EncodedPrimarySPKIHash========================</pin>
              <pin digest="SHA-256">Base64EncodedBackupSPKIHash=========================</pin>
          </pin-set>
      </domain-config>
  </network-security-config>
  ```
- **Programmatic Pinning:** `okhttp3.CertificatePinner` on Android; `URLSessionDelegate` (`urlSession(_:didReceive:completionHandler:)` validating `SecTrustCopyKey`) or `TrustKit` on iOS. Always include at least one offline **backup SPKI pin** to prevent application bricking during emergency key rotation.

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
