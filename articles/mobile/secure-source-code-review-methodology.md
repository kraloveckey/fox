# Secure Source Code Review Methodology & Multi-Language Sink Hunting

**[← Back to Articles Catalog](../README.md)** · **[🦊 Fox Main Cheat Sheet](../../README.md)**

> [!NOTE]
> **Category:** `Mobile & Code Review / Source Code Auditing` · **Reading Time:** `~5 min`  
> **Topics:** `code-review`, `sast`, `taint-analysis`, `ripgrep`, `semgrep`, `python`, `nodejs`, `java`, `golang`, `dotnet`  
>
> Practical white-box source code auditing handbook: 5-phase review workflow, dangerous execution/deserialization/SQL/path/SSRF/TOCTOU sinks paired with secure remediations, and ready-to-run `ripgrep` sink-hunting queries across Python, JS/TS, Java, Go, PHP, and C#.

---

## Overview

- [1. Structured Source Code Audit Methodology](#1-structured-source-code-audit-methodology)
- [2. High-Risk Sinks & Secure Remediation Patterns Across Ecosystems](#2-high-risk-sinks--secure-remediation-patterns-across-ecosystems)
- [3. High-Signal `ripgrep` (`rg`) Audit Queries by Language](#3-high-signal-ripgrep-rg-audit-queries-by-language)
  - [Python (`Django` / `FastAPI` / `Flask`)](#python-django--fastapi--flask)
  - [JavaScript / TypeScript (`Node.js` / `React` / `Next.js`)](#javascript--typescript-nodejs--react--nextjs)
  - [Java / Kotlin (`Spring Boot` / `Jakarta EE`)](#java--kotlin-spring-boot--jakarta-ee)
  - [Go (`Golang`)](#go-golang)
  - [PHP & C# (`.NET`)](#php--c-net)
- [4. Auditing Dependencies & Hardcoded Secrets](#4-auditing-dependencies--hardcoded-secrets)

---

## 1. Structured Source Code Audit Methodology

Effective security code review combines **top-down architecture comprehension** with **bottom-up sink hunting** so logic flaws and multi-file taint paths are not missed:

```text
Phase 1: Reconnaissance & Dependency Mapping
  └── Identify frameworks, auth middleware, ORM, template engine, lockfiles (package-lock.json, go.sum, pom.xml)

Phase 2: Attack Surface & Entry-Point Enumeration
  └── Map all unauthenticated & authenticated routes, webhooks, GraphQL resolvers, CLI/cron consumers, WebSocket handlers

Phase 3: AuthN, AuthZ & Multi-Tenant Isolation Audit
  └── Verify centralized authorization middleware, object-level ownership checks (IDOR/BOLA), JWT/session validation

Phase 4: Source-to-Sink Taint Analysis
  └── Trace untrusted inputs (params, headers, JSON, file uploads, DB/webhook callbacks) into dangerous execution sinks

Phase 5: Cryptography, Secrets & Concurrency Review
  └── Audit RNG, key management, TLS verification flags, TOCTOU / DB transaction locks, and hardcoded secrets
```

---

## 2. High-Risk Sinks & Secure Remediation Patterns Across Ecosystems

| Vulnerability Class | Dangerous Sinks to Audit | Secure Pattern |
| :--- | :--- | :--- |
| **SQL / Query Injection** | String formatting in `cursor.execute(f"...")`, `gorm.Raw`, `knex.raw`, `EntityManager.createQuery("..." + x)` | Parameterized placeholders (`?`, `$1`) and strict allowlists for dynamic `ORDER BY` / column identifiers |
| **OS Command Injection** | `os.system`, `subprocess.Popen(..., shell=True)`, `child_process.exec`, `Runtime.getRuntime().exec(String)` | Pass argument arrays without a shell (`subprocess.run(["bin", arg], shell=False)`, `execFile`) |
| **Insecure Deserialization** | `pickle.loads`, `yaml.load` (without `SafeLoader`), `ObjectInputStream.readObject`, PHP `unserialize`, `.NET BinaryFormatter` | Use schema-validated data formats (`JSON`, `Protobuf`) or `yaml.safe_load` |
| **Path Traversal / ZipSlip** | `os.path.join(base, user_path)` *(note: in Python `os.path.join("/app", "/etc/passwd")` returns `"/etc/passwd"`!)*, `tar.extractall` | Resolve canonical `realpath` and verify `resolved.startswith(base_realpath + os.sep)` |
| **SSRF** | Passing user-supplied URLs to `requests.get`, `fetch`, `axios`, `HttpClient` | Validate scheme (`https`), resolve DNS once, block RFC1918 / loopback / `169.254.169.254` / IPv6 link-local, disable redirects |
| **XXE** | Default `DocumentBuilderFactory`, `SAXParser`, `lxml.etree.fromstring` with `resolve_entities=True` | Disable DTDs (`disallow-doctype-decl = true`) and external entities (`defusedxml` in Python) |
| **Template Injection / XSS** | `render_template_string(user_str)`, `dangerouslySetInnerHTML`, `v-html`, `|safe`, `template.HTML(...)` | Never pass user strings as template source; keep context-aware auto-escaping enabled |
| **Race Conditions (TOCTOU)** | Read-modify-write balance/quota checks in application memory (`if user.balance >= amt: user.balance -= amt`) | Atomic single-statement DB conditional updates (`UPDATE ... SET bal = bal - $1 WHERE id = $2 AND bal >= $1`) or `SELECT ... FOR UPDATE` |

---

## 3. High-Signal `ripgrep` (`rg`) Audit Queries by Language

Use [`ripgrep`](https://github.com/BurntSushi/ripgrep) (`rg`) for rapid sink discovery across large monorepos before tracing dataflow manually or writing custom [`Semgrep`](https://semgrep.dev/) AST rules.

### Python (`Django` / `FastAPI` / `Flask`)

```shell
# Dangerous execution, deserialization, YAML, and template sinks
rg -n "(subprocess\.(Popen|run|call).*shell\s*=\s*True|os\.(system|popen)|eval\(|exec\(|pickle\.loads?|yaml\.load\(|render_template_string)" -g "*.py"

# Raw SQL queries in Django / SQLAlchemy
rg -n "(\.raw\(|\.extra\(|cursor\.execute\(.*(%|\.format|f[\"'])|text\(f[\"'])" -g "*.py"

# Disabled TLS certificate verification
rg -n "verify\s*=\s*False|_create_unverified_context" -g "*.py"
```

### JavaScript / TypeScript (`Node.js` / `React` / `Next.js`)

```shell
# Child process shell execution, dynamic code evaluation, and prototype merge risks
rg -n "(child_process|\bexec\(|\bexecSync\(|new Function\(|\beval\(|vm\.runIn)" -g "*.{js,ts,mjs}"

# Client-side DOM XSS sinks
rg -n "(dangerouslySetInnerHTML|innerHTML\s*=|outerHTML\s*=|document\.write\(|v-html)" -g "*.{js,jsx,ts,tsx,vue}"

# Weak JWT verification (jwt.decode without jwt.verify) or TLS bypass
rg -n "(jwt\.decode\(|NODE_TLS_REJECT_UNAUTHORIZED.*0|rejectUnauthorized\s*:\s*false)" -g "*.{js,ts}"
```

### Java / Kotlin (`Spring Boot` / `Jakarta EE`)

```shell
# Deserialization, Expression Language (SpEL/OGNL), JNDI, XML parsers, and Runtime.exec
rg -n "(ObjectInputStream|XMLDecoder|SpelExpressionParser|InitialContext\.lookup|DocumentBuilderFactory|SAXParserFactory|Runtime\.getRuntime\(\)\.exec|ProcessBuilder)" -g "*.{java,kt}"

# String-concatenated SQL / JPQL queries
rg -n "(createQuery|createNativeQuery|prepareStatement)\s*\([^)]*\+" -g "*.{java,kt}"
```

### Go (`Golang`)

```shell
# Command execution, unsafe HTML templates, TLS InsecureSkipVerify, and SQL formatting
rg -n "(exec\.Command|template\.HTML\(|InsecureSkipVerify\s*:\s*true|fmt\.Sprintf\([^)]*(SELECT|INSERT|UPDATE|DELETE))" -g "*.go"
```

### PHP & C# (`.NET`)

```shell
# PHP command execution, deserialization, file inclusion, and type-juggling loose comparisons
rg -n "\b(system|exec|passthru|shell_exec|popen|proc_open|unserialize|eval|assert|include|require)(_once)?\s*\(" -g "*.php"

# .NET unsafe deserializers, raw SQL, and process execution
rg -n "(BinaryFormatter|NetDataContractSerializer|LosFormatter|JavaScriptSerializer|TypeNameHandling\.(All|Auto|Objects)|FromSqlRaw|ExecuteSqlRaw|Process\.Start)" -g "*.cs"
```

---

## 4. Auditing Dependencies & Hardcoded Secrets

```shell
# Scan git commit history and working tree for accidentally committed credentials
gitleaks detect --source . -v
trufflehog filesystem . --only-verified

# Language-specific dependency vulnerability audits
npm audit --omit=dev
pip-audit -r requirements.txt
govulncheck ./...
mvn org.owasp:dependency-check-maven:check
```

---

**[`^        back to top        ^`](#overview)** · **[← Back to Articles Catalog](../README.md)**
