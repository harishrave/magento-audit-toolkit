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

### Security

| Fix | Action | Impact |
|---|---|---|
| Block `/magento_version` | Nginx/WAF rule returning 404 | Stops fingerprinting |
| Remove cache-debug header in prod | Unset `X-Magento-Cache-Debug` | Hides cache internals |
| Enable HSTS | Cloudflare or origin header | Forces HTTPS |
| Add Referrer-Policy | Conservative policy header | Controls referrer leakage |
| Add Permissions-Policy | Restrict unused browser APIs | Hardens browser surface |
| Increase password minimum length | `bin/magento config:set customer/password/minimum_password_length 8` | Stronger accounts |
| Confirm Magento patch level | `bin/magento --version` vs latest APSB | Know exposure |

### Performance

| Fix | Action | Impact |
|---|---|---|
| Move large inline consent CSS to CDN stylesheet | Smaller HTML | Faster parse |
| Add width/height to images | Image view model attributes | Lower CLS |
| Defer third-party scripts | `async` / `defer` | Faster interactive time |
| Gate analytics on consent | Load pixels after consent | Less first-load JS |

### SEO

| Fix | Action | Impact |
|---|---|---|
| Add a single H1 on homepage / landings | CMS or layout | Clearer page topic |
| Fix empty image alts | Product / CMS media names | Image search + a11y |
| Improve PDP meta description template | Unique material/use sentence | Better SERP snippets |
| Remove aggressive crawl-delay | Edit robots.txt | Faster non-Google crawl |
| Split oversized sitemap | Products / categories / CMS | Cleaner crawl signals |
| Drop non-canonical IDs from sitemap | Only clean URLs | Cleaner index |

### UX / content

| Fix | Action | Impact |
|---|---|---|
| Replace Magento default welcome message | Design config / i18n | Professional UX |
| Remove placeholder / test CMS content | Menu / blocks | Cleaner storefront |
| Fix social icon accessible names | SVG title / aria-label | Accessibility |
| Remove pinch-zoom block | Viewport without `user-scalable=no` | WCAG 1.4.4 |
| Fix product image link names | Use product name, not CSS text | Screen reader UX |

### Cleanup

| Fix | Action | Impact |
|---|---|---|
| Modernize robots.txt | Magento 2.4 defaults + intentional rules | Proper crawl control |
| Remove dead module paths from robots | Drop unused Disallow rules | Cleaner robots.txt |
| Strip tracking params from internal links | Clean menu / footer hrefs | Less crawl waste |
| Confirm unused extensions | Disable / remove dead modules | Smaller surface |

## Workflow

1. Scan with `/code-audit`, `/security-scan`, `/performance-scan`, etc.
2. Filter findings where Effort = S
3. Rank: Security → Performance → SEO → UX → Cleanup
4. Output prioritized list

```markdown
## Quick Wins — [Project Name]

**Total quick wins found:** X
**Estimated total effort:** X hours

| Priority | Fix | Category | Effort | Impact |
|---|---|---|---|---|
| 1 | | Security | 15 min | |
| 2 | | UX | 10 min | |
```

## Tips

- Include the specific command or file to change
- Group by category for assignment
- Re-check the original evidence after shipping (re-run scan / log check)


## Google Doc output

After completing this skill, also produce a **Google Doc paste-ready** report using:

[10-quick-wins.md](../../docs/google-doc-reports/10-quick-wins.md)

Fill every section with evidence-backed findings. Leave unused rows blank or delete them.
Output the filled body in chat under a heading: **Google Doc — paste below**.
Do not invent findings.

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.

