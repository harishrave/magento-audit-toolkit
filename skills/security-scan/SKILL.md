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

Focused security audit for Magento 2 / Adobe Commerce / PHP projects.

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

```bash
bin/magento --version 2>/dev/null
# Compare against: https://helpx.adobe.com/security/products/magento.html
```

**If only URL is available (black-box):**
```bash
curl -sI https://SITE/magento_version
curl -s https://SITE/magento_version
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

| Header | Expected |
|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Content-Security-Policy` | Restrictive, no `unsafe-inline` / `unsafe-eval` / `*` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Restrict unused browser APIs |

### Step 3: Version disclosure & fingerprinting

```bash
curl -s https://SITE/magento_version          # Should be 404 / blocked
curl -sI https://SITE/ | grep -i "x-magento-cache-debug"  # Should not expose HIT/MISS
curl -sI https://SITE/ | grep -i "^server:"
```

### Step 4: CSP policy analysis

```bash
curl -sI https://SITE/ | grep -i "content-security-policy"
```

| Directive | Bad value | Risk |
|---|---|---|
| `script-src` | `'unsafe-inline'` | XSS execution |
| `script-src` | `'unsafe-eval'` | Eval-based XSS |
| `default-src` / `frame-src` / `form-action` | `*` | No CSP protection |

### Step 5: Admin security

```bash
grep -r "frontName" app/etc/env.php 2>/dev/null
curl -sI https://SITE/admin | head -5
bin/magento config:show twofactorauth/general/enable 2>/dev/null
bin/magento config:show customer/password/minimum_password_length 2>/dev/null
```

### Step 6: Code-level security patterns

```bash
rg "echo \\\$" app/code/ --glob "*.phtml" -n
rg "getRawValue\|getUnescapedValue" app/code/ --glob "*.phtml" -n
rg "\->query\(|\->rawQuery\(" app/code/ --glob "*.php" -n -C 2
rg "password\s*=\s*['\"]|api_key\s*=\s*['\"]" app/code/ --glob "*.php" -n

for f in $(find app/code -path "*/Controller/Adminhtml/*.php" -type f 2>/dev/null); do
    grep -L "_isAllowed" "$f" 2>/dev/null
done
```

### Step 7: Configuration & secrets

```bash
git log --all -- app/etc/env.php 2>/dev/null | head -5
grep "crypt_key" app/etc/env.php 2>/dev/null | head -1
ls -la app/etc/env.php app/etc/config.php 2>/dev/null
find . -perm -o+w -type d 2>/dev/null | grep -v "var/\|pub/\|generated/" | head -10
```

### Step 8: Generate findings

```markdown
| # | Title | Severity | Evidence | Recommendation | Effort | Priority |
```

| Finding | Severity |
|---|---|
| Unpatched CVE with active exploitation | Critical |
| Missing APSB patch | High |
| Public version disclosure | High |
| Weak CSP (`unsafe-inline` / `unsafe-eval`) | High |
| Missing HSTS | High |
| Debug headers in production | Medium |
| Weak password policy | Medium |
| Missing Referrer-Policy / Permissions-Policy | Low |


## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using:

[03-security-scan.md](../../docs/google-doc-reports/03-security-scan.md)

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.
Use issue cards, not dense technical tables.
Output under: **Google Doc — paste below**.
Do not invent findings.

