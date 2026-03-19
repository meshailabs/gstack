# Security Review Checklist

## Instructions

Review the `git diff origin/<base>` output for the security issues listed below. Be specific — cite `file:line` and suggest fixes. Skip anything that's fine. Only flag real problems.

**Three-pass review:**
- **Pass 1 (CRITICAL):** Secrets, injection, authentication bypass, command injection. Must fix before merge.
- **Pass 2 (HIGH):** XSS, CSRF, broken access control, input validation, rate limiting. Fix before ship.
- **Pass 3 (MEDIUM):** Dependencies, crypto, misconfiguration, logging. Track and address.

All findings get action via Fix-First Review: obvious mechanical fixes are applied automatically,
genuinely ambiguous issues are batched into a single user question.

**Output format:**

```
Security Review: N findings (X critical, Y high, Z medium, W low)

**AUTO-FIXED:**
- [file:line] [CWE-XXX] Problem → fix applied

**NEEDS INPUT:**
- [file:line] [CWE-XXX] [OWASP AXX] Problem description
  Recommended fix: suggested fix
```

If no issues found: `Security Review: No security issues found.`

Be terse. For each issue: one line describing the problem, one line with the fix, CWE ID, OWASP category. No preamble, no summaries, no "looks good overall."

---

## Review Categories

### Pass 1 — CRITICAL (CVSS 9.0-10.0)

#### A1: Secrets & Credentials — CWE-798, OWASP A07

Scan for hardcoded secrets in the diff. Use these detection patterns:

| Pattern | Regex | Description |
|---------|-------|-------------|
| AWS Access Key | `AKIA[0-9A-Z]{16}` | AWS IAM access key |
| AWS Secret Key | `[0-9a-zA-Z/+=]{40}` (near `aws` or `secret`) | AWS secret access key |
| GitHub Token | `gh[ps]_[a-zA-Z0-9]{36}` | GitHub personal/service token |
| OpenAI Key | `sk-[a-zA-Z0-9]{20,}` | OpenAI API key |
| Stripe Key | `[sr]k_(live\|test)_[a-zA-Z0-9]{24,}` | Stripe secret/restricted key |
| Generic Password | `(password\|passwd\|pwd)\s*[:=]\s*["'][^"']{8,}["']` | Hardcoded password |
| Connection String | `(postgres\|mysql\|mongodb\|redis)://[^\s"']+` | Database connection URI |
| JWT | `eyJ[A-Za-z0-9-_]+\.eyJ[A-Za-z0-9-_]+` | JSON Web Token |
| Private Key | `-----BEGIN (RSA \|EC \|DSA )?PRIVATE KEY-----` | PEM private key |
| Google API Key | `AIza[0-9A-Za-z\-_]{35}` | Google Cloud API key |
| Slack Token | `xox[bpors]-[0-9a-zA-Z-]+` | Slack bot/user token |
| Generic API Key | `api[_-]?key\s*[:=]\s*["'][a-zA-Z0-9]{16,}["']` | Generic API key pattern |

**IMPORTANT:** Secrets in code cannot be fixed by deletion alone. The secret is already in git history. Always recommend:
1. Remove the secret from code
2. Add to `.env` / secret manager
3. **Rotate the secret** — the exposed key must be revoked
4. Consider `git filter-branch` or BFG Repo Cleaner for sensitive repos

**When NOT to flag:**
- `.env.example` with placeholder values (`YOUR_API_KEY_HERE`, `xxx`, `changeme`)
- Test fixtures with obviously fake credentials (`test123`, `password`, `secret`)
- Documentation examples with dummy keys
- Comments explaining what a key format looks like
- Encrypted/hashed values (bcrypt hashes, encrypted blobs)

#### A2: SQL/NoSQL Injection — CWE-89, OWASP A03

- String concatenation/interpolation in SQL queries (any language)
- Template literals containing user input in SQL
- ORM raw query methods with interpolated values:
  - Rails: `where("email = '#{params[:email]}'")`, `find_by_sql` with interpolation
  - Django: `raw()`, `extra()` with f-strings or `.format()`
  - SQLAlchemy: `text()` with f-strings
  - Prisma: `$queryRaw` with template literals containing variables
  - Sequelize: `sequelize.query()` with string concatenation
- Dynamic table/column names from user input without allowlist validation
- MongoDB: `$where` with user input, unsanitized `$regex`
- NoSQL injection via JSON manipulation: `{$gt: ""}` in query objects from parsed user input

#### A3: Command Injection — CWE-78, OWASP A03

- Shell execution with user input:
  - Node: `exec()` or `execSync()` with string concatenation (safe alternative: `execFile()` or `spawn()` with array args)
  - Python: `os.system()`, `subprocess.run(shell=True)`, `subprocess.Popen(shell=True)` with user input
  - Ruby: backticks, `system()`, `%x{}` with interpolated user input
  - Go: `exec.Command("sh", "-c", userInput)`
  - PHP: `shell_exec()`, `system()`, `passthru()`, `proc_open()`
- Path traversal: `../` in file paths from user input without sanitization (CWE-22)
- Code evaluation with user-controlled strings (CWE-95)

#### A4: Authentication & Authorization — CWE-287/CWE-862, OWASP A01/A07

- New API endpoints without authentication middleware
- Missing authorization checks (any authenticated user can access any resource — IDOR)
- Token storage in `localStorage` (vulnerable to XSS) instead of `httpOnly` cookies
- JWT verification disabled or using `none` algorithm
- Password comparison with `==` instead of constant-time comparison
- Missing `httpOnly`, `Secure`, or `SameSite` flags on session cookies
- Hardcoded admin credentials or bypass backdoors
- Missing re-authentication for sensitive operations (password change, email change, account deletion)

#### A5: Sensitive Data Exposure — CWE-200, OWASP A02

- Logging calls containing passwords, tokens, or PII
- Error responses returning full stack traces, SQL queries, or internal paths to clients
- PII (email, phone, SSN) in URL query parameters (logged by web servers, proxies, browser history)
- Missing encryption for data at rest (storing passwords in plaintext)
- API responses returning more fields than needed (overfetching sensitive data)
- Sensitive data in HTML comments or hidden form fields

---

### Pass 2 — HIGH (CVSS 7.0-8.9)

#### B1: XSS Vulnerabilities — CWE-79, OWASP A03

- Unsafe HTML rendering:
  - React: `dangerouslySetInnerHTML` with user input
  - Vue: `v-html` with user input
  - Angular: `bypassSecurityTrustHtml()` with user input
  - Rails: `.html_safe`, `raw()` on user-controlled strings
  - Django: `|safe`, `mark_safe()` on user input
  - Go: `template.HTML()` on user input
- Missing Content-Security-Policy header (or overly permissive `unsafe-inline`, `unsafe-eval`)
- Reflected input in HTML responses without encoding
- User input inserted into script tags, event handlers, or javascript: URLs
- DOM-based XSS: `innerHTML`, `document.write()` with URL parameters

#### B2: CSRF Protection — CWE-352, OWASP A01

- State-changing endpoints (POST/PUT/DELETE) without CSRF tokens
- Missing `SameSite` attribute on cookies (or set to `None` without `Secure`)
- CORS configuration with wildcard origin AND credentials enabled
- Custom headers not validated as CSRF defense
- Framework CSRF protection explicitly disabled (Rails: `skip_before_action :verify_authenticity_token`)

#### B3: Input Validation — CWE-20, OWASP A03

- API endpoints accepting user input without schema validation (no zod/joi/yup/pydantic/dry-validation)
- File uploads without validation (size, type, extension, content-type sniffing)
- Path traversal in file operations: user input used in file read/write without sanitization
- Regular expression Denial of Service (ReDoS): nested quantifiers on user input
- Integer overflow: user-provided numbers used without bounds checking in financial/quantity operations
- Missing URL validation for redirect targets (open redirect — CWE-601)

#### B4: Rate Limiting — CWE-770, OWASP A04

- New authentication endpoints without rate limiting (login, register, password reset, OTP verification)
- New API endpoints that perform expensive operations (search, export, AI inference) without rate limiting
- Missing account lockout after N failed login attempts
- Missing rate limiting on file upload endpoints
- Webhook endpoints without request validation (signature verification)

#### B5: Security Headers — CWE-693, OWASP A05

Check for missing or misconfigured security headers:
- `Strict-Transport-Security` (HSTS) — required for all production sites
- `X-Content-Type-Options: nosniff` — prevents MIME sniffing
- `X-Frame-Options: DENY` or `SAMEORIGIN` — prevents clickjacking
- `Content-Security-Policy` — controls resource loading
- `Permissions-Policy` — controls browser features (camera, geolocation, etc.)
- `Referrer-Policy` — controls referrer information leakage

---

### Pass 3 — MEDIUM (CVSS 4.0-6.9)

#### C1: Dependency Vulnerabilities — CWE-1035, OWASP A06

- New dependencies added in the diff — check if they have known CVEs
- Outdated dependencies with known security patches available
- Dependencies with minimal maintenance (no updates in 2+ years, low download counts)
- Lock file changes that downgrade security-patched versions

#### C2: Cryptographic Issues — CWE-327, OWASP A02

- MD5 or SHA1 for password hashing (use bcrypt, scrypt, or Argon2)
- `Math.random()` / `random.random()` / `rand()` for security-sensitive values (tokens, nonces, IDs)
- Hardcoded initialization vectors (IVs) or salts
- Non-constant-time comparison (`==`) on secrets, tokens, or HMAC digests
- ECB mode encryption (use CBC, GCM, or ChaCha20-Poly1305)
- Key sizes below recommended minimums (RSA < 2048, AES < 128, ECDSA < 256)
- Custom crypto implementations instead of standard libraries

#### C3: Insecure Deserialization — CWE-502, OWASP A08

- Python: `pickle.loads()`, `yaml.load()` (use `yaml.safe_load()`)
- Ruby: `Marshal.load()`, `YAML.load()` (use `YAML.safe_load()`)
- Java: `ObjectInputStream.readObject()` on untrusted data
- PHP: `unserialize()` on user input
- `JSON.parse()` on untrusted input fed directly to ORM/query without schema validation

#### C4: Security Misconfiguration — CWE-16, OWASP A05

- Debug mode enabled in production (`DEBUG=True`, `NODE_ENV=development` in prod config)
- Default credentials left in configuration
- Directory listing enabled on web servers
- Overly permissive file permissions (world-readable config files with secrets)
- CORS allowing all origins (`*`) on credentialed endpoints
- Verbose server headers exposing technology stack (`X-Powered-By`, `Server`)
- Missing `robots.txt` for admin/internal paths

#### C5: Logging & Monitoring — CWE-778, OWASP A09

- Missing audit logs for security-critical events:
  - Login success/failure
  - Permission changes
  - Data access (especially bulk exports)
  - Account modifications (email, password, role changes)
  - API key creation/revocation
- Missing alerting for:
  - Brute force attempts (multiple failed logins)
  - Unusual data access patterns
  - Privilege escalation attempts
- Log injection: user input written to logs without sanitization (can forge log entries)

---

## Severity Classification

```
CRITICAL (CVSS 9.0-10.0):            HIGH (CVSS 7.0-8.9):
├─ A1: Hardcoded secrets              ├─ B1: XSS (stored/reflected)
├─ A2: SQL/NoSQL injection            ├─ B2: CSRF on state-changing ops
├─ A3: Command injection              ├─ B3: Missing input validation
├─ A4: Auth bypass / missing auth     ├─ B4: Missing rate limiting (auth)
└─ A5: Sensitive data in responses    └─ B5: Missing security headers

MEDIUM (CVSS 4.0-6.9):               LOW (CVSS 0.1-3.9):
├─ C1: Vulnerable dependencies        ├─ Missing audit logging
├─ C2: Weak cryptography              ├─ Debug code in prod paths
├─ C3: Insecure deserialization        ├─ Overly permissive CORS (non-cred)
├─ C4: Security misconfiguration      └─ Minor validation gaps
└─ C5: Missing security logging

All findings are actioned via Fix-First Review. Severity determines
presentation order and classification of AUTO-FIX vs ASK — critical
findings ALWAYS go to ASK (they're inherently risky and may need
coordination like secret rotation).
```

---

## Fix-First Heuristic (Security-Specific)

```
AUTO-FIX (agent fixes without asking):         ASK (always needs human judgment):
├─ Missing security headers (add)              ├─ Secrets detected (need rotation plan)
├─ Logging of sensitive data (remove)          ├─ Injection fixes (need context)
├─ Debug mode flags left on (disable)          ├─ Auth/authz design changes
├─ Verbose error messages to client (redact)   ├─ Access control changes
├─ Missing CSRF meta tags (add)                ├─ Crypto algorithm selection
├─ Missing httpOnly/Secure on cookies (add)    ├─ Rate limiting design & thresholds
├─ X-Powered-By header (remove)               ├─ Dependency upgrades (may break)
└─ Missing nosniff/frame-options (add)         └─ Architecture-level security changes
```

**Critical findings default to ASK.** Unlike general code review, security fixes often
have coordination requirements (secret rotation, incident response, downstream impact).
Never silently fix a secret exposure — the user needs to know it happened.

---

## Suppressions — DO NOT flag these

- Test files with fake credentials (`test123`, `password`, `fixture_token_xxx`)
- `.env.example` / `.env.sample` with placeholder values
- Documentation and README examples with dummy keys
- Comments explaining credential formats or security patterns
- bcrypt/scrypt/argon2 hashes (these ARE the secure form)
- Logging calls in test files
- Framework-provided CSRF protection when active (Rails `protect_from_forgery`, Django middleware)
- Rate limiting when handled at infrastructure level (Cloudflare, API gateway) — note but don't flag
- Security headers when served by reverse proxy/CDN rather than application code
- Code evaluation in build tools, webpack configs, or dev-only tooling
- ANYTHING already addressed in the diff you're reviewing — read the FULL diff before commenting
