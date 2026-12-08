---
name: security-scan
description: >-
  Security-focused scan of a Magento 2 / Adobe Commerce project. Checks patch level
  against Adobe APSB bulletins, CSP headers, HSTS, version disclosure, admin URL,
  password policy, file permissions, XSS/SQLi patterns, 2FA, and encryption keys.
  Use when the user says /security-scan, asks for a security audit, security check,
  or wants to verify patch status and security headers.
disable-model-invocation: true
---

# Security Scan — Magento & PHP

Focused security audit. Checks the most common vulnerabilities found in
real Magento audits (Bailey-Pottery, Tilbar, and similar projects).

## How to run

```
/security-scan
/security-scan https://example.com
/security-scan headers-only
```

## Security checklist

```
Security Scan Progress:
- [ ] Step 1: Patch level & Adobe bulletins
- [ ] Step 2: Response headers
- [ ] Step 3: Version disclosure & fingerprinting
- [ ] Step 4: CSP policy analysis
- [ ] Step 5: Admin security
- [ ] Step 6: Code-level security patterns
- [ ] Step 7: Configuration & secrets
- [ ] Step 8: Generate findings
```

### Step 1: Patch level & Adobe bulletins

**This is the #1 priority.** Both Bailey-Pottery and Tilbar audits had unverified
patch levels as the top finding.

```bash
# Get exact version
bin/magento --version 2>/dev/null

# Check against latest bulletin
# Reference: https://helpx.adobe.com/security/products/magento.html
# As of late 2026: APSB26-153 (Oct 2026), APSB26-146 (Sep 2026)
```

**If only URL is available (black-box):**
```bash
# Version endpoint (should be blocked)
curl -sI https://SITE/magento_version
curl -s https://SITE/magento_version

# jQuery version hints at Magento version
# jQuery 3.7.1 → likely 2.4.7+
# jQuery 3.6.x → likely 2.4.6
```

| Patch status | Severity | Action |
|---|---|---|
| Behind active APSB bulletin | Critical | Apply immediately |
| Behind 1 bulletin | High | Schedule within 2 weeks |
| Current | Info | Document as positive |
| Unable to verify | High (verification) | Flag for immediate check |

### Step 2: Response headers

```bash
curl -sI https://SITE/ 2>/dev/null | grep -iE \
  "strict-transport|content-security|x-frame|x-content-type|referrer-policy|permissions-policy|x-magento|server"
```

**Required headers checklist:**

| Header | Expected | Bailey-Pottery | Tilbar |
|---|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | ❌ Missing | Unable to verify (Cloudflare challenge) |
| `X-Frame-Options` | `SAMEORIGIN` | ✅ Present | ✅ (challenge response) |
| `X-Content-Type-Options` | `nosniff` | ✅ Present | ✅ (challenge response) |
| `Content-Security-Policy` | Restrictive, no `unsafe-*` | ❌ Weak (unsafe-inline, unsafe-eval, *) | Unable to verify |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | ❌ Missing | ✅ (challenge response) |
| `Permissions-Policy` | Restrictive | ❌ Missing | ✅ (challenge response) |

### Step 3: Version disclosure & fingerprinting

```bash
# Magento version endpoint
curl -s https://SITE/magento_version
# Should return 404 or be blocked

# Cache debug headers (should not be in production)
curl -sI https://SITE/ | grep -i "x-magento-cache-debug"
# Should not expose HIT/MISS

# Server header
curl -sI https://SITE/ | grep -i "^server:"
# Should not reveal software versions

# Static content version (not a risk, but fingerprint)
curl -s https://SITE/ | grep -oP 'static/version\d+'
```

**Real example (Bailey-Pottery):**
- `/magento_version` returned `Magento/2.4 (Community)` → High finding
- `x-magento-cache-debug: HIT` exposed → Medium finding

### Step 4: CSP policy analysis

```bash
# Get CSP header
curl -sI https://SITE/ | grep -i "content-security-policy"

# Or check meta tag in HTML
curl -s https://SITE/ | grep -i "content-security-policy"
```

**Red flags to report:**

| Directive | Bad value | Risk |
|---|---|---|
| `script-src` | `'unsafe-inline'` | XSS execution |
| `script-src` | `'unsafe-eval'` | Eval-based XSS |
| `default-src` | `*` | No CSP protection |
| `frame-src` | `*` | Clickjacking |
| `form-action` | `*` | Form hijacking |

**Real example (Bailey-Pottery):** CSP allowed `'unsafe-inline'`, `'unsafe-eval'`,
and `*` wildcards in multiple directives → High finding.

### Step 5: Admin security

```bash
# Admin URL (should not be /admin)
grep -r "frontName" app/etc/env.php 2>/dev/null

# Check default admin path
curl -sI https://SITE/admin | head -5
# 404 is good, redirect to login is bad

# Two-factor auth
bin/magento config:show twofactorauth/general/enable 2>/dev/null

# Admin password lifetime
bin/magento config:show admin/security/password_lifetime 2>/dev/null

# Customer password policy
bin/magento config:show customer/password/minimum_password_length 2>/dev/null
```

**Real example (Tilbar):** Account UI stated 6-character password minimum
→ Medium finding (should be at least 8).

### Step 6: Code-level security patterns

Only if codebase is available:

```bash
# XSS — unescaped output in templates
rg "echo \\\$" app/code/ --glob "*.phtml" -n
rg "getRawValue\|getUnescapedValue" app/code/ --glob "*.phtml" -n

# SQL injection — raw queries with variables
rg "\->query\(" app/code/ --glob "*.php" -n -C 2
rg "\->rawQuery\(" app/code/ --glob "*.php" -n

# Sensitive data in logs
rg "->debug\(.*password\|->info\(.*token\|->log\(.*secret" app/code/ --glob "*.php" -n -i

# Hardcoded credentials
rg "password\s*=\s*['\"]" app/code/ --glob "*.php" -n
rg "api_key\s*=\s*['\"]" app/code/ --glob "*.php" -n

# Admin controllers without ACL
for f in $(find app/code -path "*/Controller/Adminhtml/*.php" -type f 2>/dev/null); do
    grep -L "_isAllowed" "$f" 2>/dev/null
done
```

### Step 7: Configuration & secrets

```bash
# Check if env.php is in git
git log --all -- app/etc/env.php 2>/dev/null | head -5

# Check encryption key exists
grep "crypt_key" app/etc/env.php 2>/dev/null | head -1

# File permissions on sensitive files
ls -la app/etc/env.php 2>/dev/null
ls -la app/etc/config.php 2>/dev/null

# World-writable directories
find . -perm -o+w -type d 2>/dev/null | grep -v "var/\|pub/\|generated/" | head -10
```

### Step 8: Generate findings

Output format per finding:

```markdown
| # | Title | Severity | Evidence | Recommendation | Effort | Priority |
```

**Severity guide for security:**

| Finding | Severity |
|---|---|
| Unpatched CVE with active exploitation | Critical |
| Missing APSB patch (no known exploit) | High |
| Public version disclosure | High |
| Weak CSP (unsafe-inline/eval) | High |
| Missing HSTS | High |
| Debug headers in production | Medium |
| Weak password policy | Medium |
| Missing Referrer-Policy | Low |

## Real audit examples

See [references/real-findings.md](references/real-findings.md) for findings from
Bailey-Pottery and Tilbar audits.
