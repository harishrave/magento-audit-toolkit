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
| Extension review | `/extension-review` | [06-extension-review.md](06-extension-review.md) |
| Frontend review | `/frontend-review` | [07-frontend-review.md](07-frontend-review.md) |
| PHPCS / PHPStan | `/phpcs-phpstan-audit` | [08-phpcs-phpstan-audit.md](08-phpcs-phpstan-audit.md) |
| Logs review | `/logs-review` | [09-logs-review.md](09-logs-review.md) |
| Quick wins | `/quick-wins` | [10-quick-wins.md](10-quick-wins.md) |
| Reproduce step | `/reproduce-step` | [11-reproduce-step.md](11-reproduce-step.md) |
| Explain code | `/explain-code-with-file-reference` | [12-explain-code.md](12-explain-code.md) |

## Agent instruction

When finishing a skill run, also produce the filled Google Doc template body
from `docs/google-doc-reports/` so the user can paste it into Google Docs.
Do not invent findings — leave Unable to verify where evidence is missing.
