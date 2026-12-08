# Magento Audit Toolkit

AI agent skills for running structured code audits on Magento 2 / Adobe Commerce / PHP projects. Install once, then type a simple command to audit any project.

> Generic Magento / Adobe Commerce audit skills for RaveDigital teams.

## Skills included

| Command | Skill | What it does |
|---|---|---|
| `/code-audit` | [code-audit](skills/code-audit/) | Full structured audit — environment, code, security, performance, extensions, database, frontend |
| `/security-scan` | [security-scan](skills/security-scan/) | Security-focused — patch level, APSB bulletins, CSP, HSTS, headers, XSS/SQLi patterns |
| `/performance-scan` | [performance-scan](skills/performance-scan/) | Performance profiling — DOM size, JS/CSS weight, scripts, third-party tags, FPC |
| `/seo-check` | [seo-check](skills/seo-check/) | SEO health — H1 tags, meta, alt attributes, JSON-LD, sitemap, robots.txt |
| `/extension-review` | [extension-review](skills/extension-review/) | Extension audit — conflicts, maintenance, **Hyvä Theme/Checkout readiness CSV** inventory |
| `/frontend-review` | [frontend-review](skills/frontend-review/) | Frontend & UX — theme architecture, WCAG accessibility, responsive, DOM complexity |
| `/phpcs-phpstan-audit` | [phpcs-phpstan-audit](skills/phpcs-phpstan-audit/) | Static analysis — PHPCS Magento2 + PHPStan summary, patterns, module breakdown |
| `/logs-review` | [logs-review](skills/logs-review/) | Log audit — exception.log, system.log, debug, payment, cron; recurring error clusters |
| `/quick-wins` | [quick-wins](skills/quick-wins/) | Low-effort fixes — security hardening, placeholder cleanup, header fixes, accessibility |
| `/reproduce-step` | [reproduce-step](skills/reproduce-step/) | Verify findings — including PHPCS/PHPStan and log evidence step by step |
| `/explain-code-with-file-reference` | [explain-code-with-file-reference](skills/explain-code-with-file-reference/) | Code walkthrough — trace execution flow with exact file paths and line numbers |
| `/audit-report` | [audit-report](skills/audit-report/) | Generate report — compile findings into client-ready document with health scores |

## Google Doc reports

Each skill has a **copy-paste Google Doc template** in [`docs/google-doc-reports/`](docs/google-doc-reports/README.md).

After an audit, the agent fills the matching template and outputs **Google Doc — paste below** so you can paste straight into Google Docs.

| Skill | Template |
|---|---|
| `/audit-report` | [01-audit-report.md](docs/google-doc-reports/01-audit-report.md) |
| `/code-audit` | [02-code-audit.md](docs/google-doc-reports/02-code-audit.md) |
| `/security-scan` | [03-security-scan.md](docs/google-doc-reports/03-security-scan.md) |
| `/performance-scan` | [04-performance-scan.md](docs/google-doc-reports/04-performance-scan.md) |
| `/seo-check` | [05-seo-check.md](docs/google-doc-reports/05-seo-check.md) |
| `/extension-review` | [06-extension-review.md](docs/google-doc-reports/06-extension-review.md) |
| `/frontend-review` | [07-frontend-review.md](docs/google-doc-reports/07-frontend-review.md) |
| `/phpcs-phpstan-audit` | [08-phpcs-phpstan-audit.md](docs/google-doc-reports/08-phpcs-phpstan-audit.md) |
| `/logs-review` | [09-logs-review.md](docs/google-doc-reports/09-logs-review.md) |
| `/quick-wins` | [10-quick-wins.md](docs/google-doc-reports/10-quick-wins.md) |
| `/reproduce-step` | [11-reproduce-step.md](docs/google-doc-reports/11-reproduce-step.md) |
| `/explain-code-with-file-reference` | [12-explain-code.md](docs/google-doc-reports/12-explain-code.md) |

## Quick install

From your **Magento project root**:

```bash
git clone https://github.com/harishrave/magento-audit-toolkit.git
./magento-audit-toolkit/install.sh cursor
```

**One-liner** (no clone — copies skills):

```bash
curl -fsSL https://raw.githubusercontent.com/harishrave/magento-audit-toolkit/main/install.sh | sh -s cursor
```

**Other agents:**

```bash
./install.sh claude      # Claude Code
./install.sh codex       # Codex
./install.sh copilot     # GitHub Copilot
./install.sh windsurf    # Windsurf
./install.sh gemini      # Gemini
```

## Usage

Open a new Agent chat in your project and type any command:

### Full audit workflow

```
/code-audit                              → Run complete project audit
/audit-report                            → Generate the final client report
```

### Focused audits

```
/security-scan                           → Security-only audit
/performance-scan                        → Performance-only audit
/seo-check                               → SEO health check
/extension-review                        → Extension/dependency audit
/extension-review hyva                   → Hyvä compatibility CSV inventory
/frontend-review                         → Theme & accessibility review
/phpcs-phpstan-audit                     → PHPCS Magento2 + PHPStan audit
/logs-review                             → exception / system / debug log audit
```

### After the audit

```
/quick-wins                              → Extract low-effort, high-impact fixes
/reproduce-step CSP allows unsafe-inline → Verify a specific finding
/reproduce-step PHPCS errors in Vendor/Module → Reconfirm static analysis finding
/reproduce-step exception.log checkout fatal → Reconfirm log finding
/explain-code-with-file-reference Vendor/Module → Understand how code works
```

## What gets audited

| Category | Key checks |
|---|---|
| **Environment** | Magento version, PHP, deploy mode, composer audit, indexers, cron |
| **Code quality** | ObjectManager usage, raw SQL, DI violations, god classes, PHPCS, PHPStan |
| **Static analysis** | PHPCS Magento2 errors/warnings, PHPStan level errors, module breakdown |
| **Logs** | exception.log, system.log, debug.log, payment/cron logs, recurring clusters |
| **Security** | Patch level vs APSB bulletins, CSP headers, HSTS, version disclosure, XSS, admin ACL |
| **Performance** | DOM size, HTML weight, JS/CSS payload, script count, third-party overhead, FPC |
| **Extensions** | Maintenance, core overrides, plugin conflicts, Hyvä Theme/Checkout readiness CSV |
| **Database** | Declarative schema, indexes, whitelist, data patches, log rotation |
| **SEO** | H1 structure, meta descriptions, JSON-LD, sitemap quality, robots.txt, image alts |
| **Frontend** | Theme type (Luma/Hyvä), accessibility (WCAG), viewport, responsive, DOM duplication |

## Project structure

```
magento-audit-toolkit/
├── install.sh
├── README.md
└── skills/
    ├── code-audit/                    → /code-audit
    │   ├── SKILL.md
    │   └── references/
    ├── security-scan/                 → /security-scan
    │   └── SKILL.md
    ├── performance-scan/              → /performance-scan
    │   ├── SKILL.md
    │   └── references/
    ├── seo-check/                     → /seo-check
    │   └── SKILL.md
    ├── extension-review/              → /extension-review
    │   └── SKILL.md
    ├── frontend-review/               → /frontend-review
    │   └── SKILL.md
    ├── phpcs-phpstan-audit/           → /phpcs-phpstan-audit
    │   └── SKILL.md
    ├── logs-review/                   → /logs-review
    │   └── SKILL.md
    ├── quick-wins/                    → /quick-wins
    │   └── SKILL.md
    ├── reproduce-step/                → /reproduce-step
    │   ├── SKILL.md
    │   └── references/
    ├── explain-code-with-file-reference/ → /explain-code-with-file-reference
    │   ├── SKILL.md
    │   └── references/
    └── audit-report/                  → /audit-report
        ├── SKILL.md
        └── references/
```

## Works with

- [magento-agent-skills](https://github.com/harishrave/magento-agent-skills) — Module development, browser testing, and enterprise audit skills
- Any Magento 2.4.x / Mage-OS / Adobe Commerce project
- Code-only audits (no server access needed — just the codebase)
- External/black-box audits (URL only — no code required)

## Requirements

- Magento 2 / PHP codebase or storefront URL
- AI agent: Cursor, Claude Code, Codex, Copilot, Windsurf, Gemini, or similar
- `bin/magento` CLI access (optional — improves coverage)
- SSH access (optional — improves infrastructure/database sections)

## Copyright

Copyright (c) 2026 RaveDigital. All rights reserved.
