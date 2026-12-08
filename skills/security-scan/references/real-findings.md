# Real Security Findings — Reference

Security findings from actual Magento project audits. Use as examples
when writing findings for new audits.

## Bailey-Pottery (External audit, Oct 2026)

| # | Title | Severity | Evidence | Recommendation |
|---|---|---|---|---|
| 1 | Patch level unverified amid APSB26-146 | Critical | `/magento_version` → `Magento/2.4 (Community)`. Adobe APSB26-146 (CVE-2026-75650) actively exploited | Confirm version + apply hotfix immediately |
| 2 | Public `/magento_version` endpoint | High | `GET /magento_version` returned 200 with edition | Block at Cloudflare WAF or Nginx |
| 3 | Overly permissive CSP | High | `unsafe-inline`, `unsafe-eval`, `form-action *`, `frame-src *`, `child-src http: https:` | Tighten iteratively; use nonces/hashes |
| 4 | Missing HSTS | High | No `Strict-Transport-Security` header | Enable at Cloudflare or origin |
| 5 | Cache debug header exposed | Medium | `x-magento-cache-debug: HIT` on production | Disable in prod Nginx/Varnish |
| 6 | Missing Referrer-Policy | Low | Header absent | Add conservative policy |
| 7 | Missing Permissions-Policy | Low | Header absent | Restrict unused browser APIs |

**Positive controls:** `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`,
Cloudflare active, HTTP→HTTPS redirect, `/admin` → 404.

## Tilbar (External audit, Nov 2026)

| # | Title | Severity | Evidence | Recommendation |
|---|---|---|---|---|
| 1 | Patch level not visible | High (verification) | No `bin/magento --version`. jQuery 3.7.1 suggests 2.4.7+. APSB26-153 covers through Sep 2026 patch | Run `bin/magento --version` and compare |
| 2 | 6-character password minimum | Medium | Account UI: "Minimum of 6 characters" | Set minimum_password_length to 8+ |
| 3 | Admin URL, 2FA, deploy mode | Unable to verify | No admin/shell access | Check on server |

**Positive signals:** `form_key` cookie/input, reCAPTCHA modules, robots blocks
invoice/quote PDFs.

## Common patterns across audits

1. **Patch level is always #1** — both audits flagged it as top priority
2. **Version disclosure** — `/magento_version` endpoint was public in Bailey-Pottery
3. **Headers are low-hanging fruit** — HSTS, Referrer-Policy, Permissions-Policy
4. **CSP is usually weak** — especially on Luma/Blank sites with many extensions
5. **Debug headers leak** — `x-magento-cache-debug` commonly left on in production
