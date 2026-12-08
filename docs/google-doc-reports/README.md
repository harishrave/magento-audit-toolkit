# Google Doc report templates

Copy-paste ready audit report bodies for Google Docs.

## How to use

1. Open the template for the skill you ran
2. Select everything under **Paste into Google Doc**
3. Paste into a blank Google Doc
4. Apply **Heading 1 / Heading 2** if styles did not map automatically
5. Fill every `[bracket]` placeholder — delete unused rows

## Templates

| Skill | Command | Template |
|---|---|---|
| Full client report | `/audit-report` | [01-audit-report.md](01-audit-report.md) |
| Code audit | `/code-audit` | [02-code-audit.md](02-code-audit.md) |
| Security scan | `/security-scan` | [03-security-scan.md](03-security-scan.md) |
| Performance scan | `/performance-scan` | [04-performance-scan.md](04-performance-scan.md) |
| SEO check | `/seo-check` | [05-seo-check.md](05-seo-check.md) |
| Frontend review | `/frontend-review` | [07-frontend-review.md](07-frontend-review.md) |
| Logs review | `/logs-review` | [09-logs-review.md](09-logs-review.md) |
| Quick wins | `/quick-wins` | [10-quick-wins.md](10-quick-wins.md) |

No Google Doc template for: `/extension-review` (writes CSV under `audit-artifacts/`), `/phpcs-phpstan-audit`, `/reproduce-step`, `/explain-code-with-file-reference`.

## Agent instruction

When finishing a skill that has a template above, also produce the filled Google Doc
body so the user can paste it into Google Docs.
Do not invent findings — leave Unable to verify where evidence is missing.
