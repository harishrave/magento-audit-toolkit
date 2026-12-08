---
name: code-audit
description: >-
  Run a structured Magento 2 / Adobe Commerce / PHP code audit on a project.
  Scans custom modules, extensions, theme code, configuration, database schema,
  security headers, performance patterns, and PHP best practices.
  Produces evidence-backed findings with severity, file references, and actionable
  recommendations. Use when the user says /code-audit, asks for a code audit,
  technical review, health check, technical debt assessment, or security/performance review.
disable-model-invocation: true
---

# Code Audit — Magento & PHP

Run a structured, evidence-backed audit on a Magento 2 / PHP codebase.
Every finding must cite a **file, line, CLI output, or URL** — never invent issues.

## How to run

```
/code-audit
```

The agent will ask for the project path if not already in one.

## Audit workflow

Copy and track this checklist:

```
Audit Progress:
- [ ] Step 1: Identify project & gather info
- [ ] Step 2: Environment check
- [ ] Step 3: Code quality scan
- [ ] Step 4: Security review
- [ ] Step 5: Performance review
- [ ] Step 6: Extension & dependency audit
- [ ] Step 7: Database & schema review
- [ ] Step 8: Frontend / theme review
- [ ] Step 9: Generate report
```

### Step 1: Identify project & gather info

Determine what's available:

```bash
# Magento version & mode
bin/magento --version 2>/dev/null
bin/magento deploy:mode:show 2>/dev/null

# PHP version
php -v | head -1

# Module count
bin/magento module:status 2>/dev/null | wc -l

# Project structure
ls app/code/ 2>/dev/null
ls app/design/frontend/ 2>/dev/null
```

If `bin/magento` is unavailable (code-only audit), skip CLI commands and work from files.

### Step 2: Environment check

| Check | Command / File | What to look for |
|---|---|---|
| Magento version | `bin/magento --version` | Outdated minor/patch |
| Deploy mode | `bin/magento deploy:mode:show` | Must be `production` in prod |
| PHP version | `php -v` | Match Magento requirements |
| Composer deps | `composer audit 2>/dev/null` | Known CVEs |
| Outdated packages | `composer outdated --direct` | Major version gaps |
| Indexer status | `bin/magento indexer:status` | Should not show `Reindex required` |
| Cache status | `bin/magento cache:status` | All enabled in prod |
| Cron | `bin/magento cron:status` or cron_schedule table | Running & not stale |
| env.php | `app/etc/env.php` | Redis sessions, proper cache backend |

### Step 3: Code quality scan

```bash
# PHPCS with Magento2 standard
vendor/bin/phpcs --standard=Magento2 app/code/ --report=summary 2>/dev/null

# PHPStan (if available)
vendor/bin/phpstan analyse app/code/ --level=5 2>/dev/null
```

**Manual review** in `app/code/`:

| Pattern | Severity | What to look for |
|---|---|---|
| ObjectManager direct use | High | `ObjectManager::getInstance()` outside factories |
| Hardcoded SQL | Critical | Raw SQL in models/helpers instead of repositories |
| Missing dependency injection | Medium | `new ClassName()` instead of constructor DI |
| Plugin overuse | Medium | `around` plugins where `before`/`after` suffice |
| God classes | Medium | Files > 500 lines, methods > 50 lines |
| Missing ACL | High | Admin controllers without `_isAllowed()` |
| Deprecated APIs | Medium | `Zend_*` usage, `\Magento\Framework\Model\AbstractModel` direct save |
| Error suppression | Medium | `@` operator hiding exceptions |

### Step 4: Security review

| Check | Evidence source | Risk |
|---|---|---|
| Patch level | `bin/magento --version` vs Adobe APSB bulletins | RCE, data breach |
| CSP headers | Storefront response headers | XSS if `unsafe-inline`/`unsafe-eval` |
| Admin URL | `app/etc/env.php` → `backend.frontName` | Should not be `/admin` |
| Encryption key | `app/etc/env.php` | Should exist, never committed to repo |
| File permissions | `find . -perm -o+w` on sensitive dirs | Write access exposure |
| Version disclosure | `GET /magento_version` endpoint | Attacker fingerprinting |
| HSTS header | Response headers | Missing = SSL stripping risk |
| SQL injection patterns | Grep for raw `$connection->query()` with variables | Data breach |
| XSS patterns | Grep for `echo` without `escapeHtml` in templates | Session hijack |

### Step 5: Performance review

| Check | Evidence | Impact |
|---|---|---|
| Around plugins on hot paths | `di.xml` files | Checkout/catalog slowdown |
| Collection loading in loops | `app/code/**/*.php` | N+1 query pattern |
| Missing DB indexes | `db_schema.xml` vs query patterns | Slow queries |
| Unoptimized images | Theme/media files | Page weight |
| JS bundling | `requirejs-config.js` / theme config | Frontend load time |
| Full page cache compatibility | Block cache tags in layout XML | Cache invalidation issues |
| Heavy observers | `events.xml` on frequent events | Request latency |

### Step 6: Extension & dependency audit

```bash
# List all custom & third-party modules
bin/magento module:status --enabled | sort

# Check for known vulnerable packages
composer audit 2>/dev/null
```

Review each extension in `app/code/` and `vendor/` (non-Magento):

- Has recent updates / active maintenance?
- Does it override core classes (preferences in `di.xml`)?
- Does it use deprecated patterns?
- License compatibility?

### Step 7: Database & schema review

| Check | File / Command |
|---|---|
| Schema declarations | `app/code/**/etc/db_schema.xml` |
| Missing whitelist | `app/code/**/etc/db_schema_whitelist.json` |
| Data patches | `app/code/**/Setup/Patch/Data/*.php` |
| Legacy install scripts | `app/code/**/Setup/InstallSchema.php` (should be migrated) |
| Declarative schema | All new tables should use `db_schema.xml` |
| Index coverage | Compare schema indexes vs common WHERE clauses |

### Step 8: Frontend / theme review

| Check | Evidence |
|---|---|
| Theme inheritance | `theme.xml` → parent chain |
| DOM size | Browser DevTools / page source size |
| RequireJS overhead | Count of `<script>` tags |
| Accessibility | Missing `alt` attributes, ARIA labels |
| Mobile responsiveness | Viewport meta + CSS breakpoints |
| Luma vs Hyvä | Theme type determines optimization path |

### Step 9: Generate report

Use the report template: [references/report-template.md](references/report-template.md)

**Required sections:**
1. Executive summary with health scores (1–10)
2. Finding counts by severity
3. Top critical/high findings table
4. Top quick wins table
5. Detailed findings per category
6. Roadmap with priorities and effort (S/M/L)

## Finding format (required for every issue)

| Field | Required |
|---|---|
| Title | Yes |
| Severity | Critical / High / Medium / Low |
| Category | Environment / Code / Security / Performance / Extensions / Database / Frontend |
| Evidence | File path + line, CLI output, URL, or screenshot |
| Affected files | List of files |
| Risk | What could go wrong |
| Business impact | Revenue / UX / SEO / legal |
| Recommendation | WHY → HOW → Benefit |
| Effort | S (< 1 day) / M (1–5 days) / L (5+ days) |
| Priority | Immediate / High / Medium / Low |

## Rules

- **Never invent findings** — every issue needs evidence
- **No evidence = "Unable to verify"** — skip and document in appendix
- **Findings only** — do not implement fixes unless explicitly asked
- **Be specific** — `app/code/Vendor/Module/Model/Order.php:142` not "some file"
- **Client-ready** — output should be shareable with stakeholders

## Severity reference

| Level | Examples |
|---|---|
| **Critical** | Unpatched CVE, dev mode in prod, checkout broken, data loss risk |
| **High** | Performance architecture issues, invalid indexers, raw SQL queries |
| **Medium** | Maintainability gaps, missing indexes, best practice violations |
| **Low** | Cleanup, documentation, cosmetic improvements |

## Real audit benchmarks

Health scores from real audits for comparison:

| Project | Overall | Perf | Security | Code | Infra | SEO | Maintain |
|---|---|---|---|---|---|---|---|
| **Bailey-Pottery** (external) | 5.5 | 4 | 4 | N/A | 6 | 6 | 5 |
| **Tilbar** (external) | 6 | 4 | — | — | 6 | 6.5 | 4 |

**Bailey-Pottery key findings:** 1 Critical (patch level), 6 High, 9 Medium, 5 Low.
Dominant issues: unverified patch level, 1.19 MB HTML, 8,696 DOM nodes, weak CSP,
missing HSTS, 81 images without alt.

**Tilbar key findings:** 0 Critical, 4 High, 8 Medium, 4 Low.
Dominant issues: 3.3 MB JS, 1.16 MB render-blocking CSS, 10,831 DOM nodes on
collections, pinch-zoom disabled, no H1 on homepage.

## Related skills

Use these for focused audits:

| Skill | When to use |
|---|---|
| `/security-scan` | Security-only audit |
| `/performance-scan` | Performance-only audit |
| `/seo-check` | SEO-only audit |
| `/extension-review` | Extension/dependency audit |
| `/frontend-review` | Theme & accessibility audit |
| `/quick-wins` | Extract low-effort fixes |
| `/reproduce-step` | Verify specific findings |
| `/explain-code-with-file-reference` | Understand code before fixing |
| `/audit-report` | Generate the final client report |

## Additional resources

- Full audit checklist: [references/audit-checklist.md](references/audit-checklist.md)
- Report template: [references/report-template.md](references/report-template.md)
