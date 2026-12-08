---
name: quick-wins
description: >-
  Extract and prioritize quick wins (effort S, high impact) from an audit or codebase.
  Identifies small fixes that deliver immediate value: security hardening, placeholder
  cleanup, header fixes, accessibility improvements, and configuration tweaks.
  Use when the user says /quick-wins, asks for quick fixes, easy wins, low-hanging
  fruit, or what to fix first after an audit.
disable-model-invocation: true
---

# Quick Wins — Low-Effort, High-Impact Fixes

Find and prioritize fixes that take less than a day but deliver real value.
Based on the "Top quick wins" sections from real audit reports.

## How to run

```
/quick-wins
/quick-wins security
/quick-wins performance
/quick-wins seo
/quick-wins from audit report
```

## Quick win criteria

A quick win is:
- **Effort S** (< 1 day, often < 1 hour)
- **High or immediate impact** on security, UX, SEO, or performance
- **Low risk** — unlikely to break anything
- **No deep refactoring** — configuration change, one-file edit, or CLI command

## Quick win categories

### 🔒 Security quick wins

| # | Fix | Command / Action | Impact | From audit |
|---|---|---|---|---|
| 1 | Block `/magento_version` endpoint | Nginx: `location /magento_version { return 404; }` or Cloudflare WAF rule | Stops attacker fingerprinting | Bailey-Pottery |
| 2 | Remove `x-magento-cache-debug` header in prod | Nginx: remove `add_header X-Magento-Cache-Debug` or Varnish: unset in vcl_deliver | Hides cache internals | Bailey-Pottery |
| 3 | Enable HSTS | Cloudflare: SSL/TLS → Edge Certificates → HSTS. Or Nginx: `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains"` | Forces HTTPS, prevents SSL stripping | Bailey-Pottery |
| 4 | Add Referrer-Policy header | `add_header Referrer-Policy "strict-origin-when-cross-origin"` | Controls referrer leakage | Bailey-Pottery |
| 5 | Add Permissions-Policy header | `add_header Permissions-Policy "geolocation=(), camera=(), microphone=()"` | Restricts browser APIs | Bailey-Pottery |
| 6 | Increase minimum password length | `bin/magento config:set customer/password/minimum_password_length 8` | Stronger accounts | Tilbar |
| 7 | Confirm Magento patch level | `bin/magento --version` and compare to latest APSB | Know your exposure | Both |

### ⚡ Performance quick wins

| # | Fix | Action | Impact | From audit |
|---|---|---|---|---|
| 1 | Remove OneTrust inline CSS | Load stylesheet from CDN instead of inline `<style>` block | -131 KB HTML per page | Tilbar |
| 2 | Add width/height to images | Update image view model to output dimensions | Reduces CLS | Tilbar |
| 3 | Defer third-party scripts | Add `async` or `defer` to analytics tags | Faster interactive time | Both |
| 4 | Gate analytics on consent | Don't load Clarity/Metricool/Bing until consent given | Less JS on first load | Bailey-Pottery |

### 🔍 SEO quick wins

| # | Fix | Action | Impact | From audit |
|---|---|---|---|---|
| 1 | Add H1 to homepage | One descriptive `<h1>` in CMS content or layout | Clearer page topic | Tilbar |
| 2 | Fix empty image alts | Bulk-update product media alt from product names | Image search + a11y | Both |
| 3 | Fix PDP meta description template | Use material + size + use case, not just product name | Better SERP snippets | Tilbar |
| 4 | Remove `Crawl-delay: 30` | Edit robots.txt (Google ignores it; hurts other bots) | Faster crawling by Bing etc. | Tilbar |
| 5 | Split oversized sitemap | Multiple sitemaps: products, categories, CMS | Better crawl signals | Bailey-Pottery |
| 6 | Remove non-canonical URLs from sitemap | Drop `/catalog/product/view/id/123` entries | Cleaner index | Bailey-Pottery |

### 🎨 UX / Content quick wins

| # | Fix | Action | Impact | From audit |
|---|---|---|---|---|
| 1 | Replace "Default welcome msg!" | Set proper greeting in Stores → Configuration → Design → Header | Professional UX | Bailey-Pottery |
| 2 | Remove placeholder content | Delete "rewrew" from megamenu CMS block | Clean navigation | Bailey-Pottery |
| 3 | Fix social icon accessible names | Rename SVG `<title>` from "Facebook Icon 2" to "Facebook" | Accessibility | Bailey-Pottery |
| 4 | Remove pinch-zoom block | Change viewport to `width=device-width, initial-scale=1` (remove `user-scalable=no`) | WCAG 1.4.4 compliance | Tilbar |
| 5 | Fix product image link names | Update PLP template so image links use product name, not inline CSS | Screen reader UX | Bailey-Pottery |

### 🧹 Cleanup quick wins

| # | Fix | Action | Impact | From audit |
|---|---|---|---|---|
| 1 | Modernize robots.txt | Rebuild from Magento 2.4 defaults, remove legacy rules | Proper crawl control | Bailey-Pottery |
| 2 | Remove dead extension paths | Drop `/amconf/` Disallow if Amasty removed | Cleaner robots.txt | Bailey-Pottery |
| 3 | Remove tracking params from internal links | Strip `?navmts&navdtts` from menu/footer links | Less crawl waste | Tilbar |
| 4 | Confirm dead extension code | Check if Ebizcharge is active or dead code | Module cleanup | Bailey-Pottery |

## Workflow

1. **Scan** the project using the relevant audit skill (`/code-audit`, `/security-scan`, etc.)
2. **Filter** findings by effort = S
3. **Rank** by impact: Security → Performance → SEO → UX → Cleanup
4. **Output** a prioritized quick wins list

**Output format:**

```markdown
## Quick Wins — [Project Name]

**Total quick wins found:** X
**Estimated total effort:** X hours

| Priority | Fix | Category | Effort | Impact |
|---|---|---|---|---|
| 1 | [Fix title] | Security | 15 min | Eliminates fingerprinting |
| 2 | [Fix title] | UX | 10 min | Professional storefront |
| ... | | | | |
```

## Tips

- Always verify the fix won't break anything before recommending
- Group by category so the team can assign to the right person
- Include the specific command or file to change — not just "fix it"
- Quick wins build momentum; ship these while planning bigger items
- After implementing, verify with `/reproduce-step` to confirm the fix
