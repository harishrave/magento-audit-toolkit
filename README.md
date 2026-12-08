# Magento Audit Toolkit

AI agent skills for running structured code audits on Magento 2 / Adobe Commerce / PHP projects. Install once, then type a simple command to audit any project.

> Built from real audits on **Tilbar** and **Bailey Pottery** projects at RaveDigital.

## Skills included

| Command | Skill | What it does |
|---|---|---|
| `/code-audit` | [code-audit](skills/code-audit/) | Full structured audit — environment, code, security, performance, extensions, database, frontend |
| `/security-scan` | [security-scan](skills/security-scan/) | Security-focused — patch level, APSB bulletins, CSP, HSTS, headers, XSS/SQLi patterns |
| `/performance-scan` | [performance-scan](skills/performance-scan/) | Performance profiling — DOM size, JS/CSS weight, scripts, third-party tags, FPC |
| `/seo-check` | [seo-check](skills/seo-check/) | SEO health — H1 tags, meta, alt attributes, JSON-LD, sitemap, robots.txt |
| `/extension-review` | [extension-review](skills/extension-review/) | Extension audit — compatibility, conflicts, core overrides, maintenance status |
| `/frontend-review` | [frontend-review](skills/frontend-review/) | Frontend & UX — theme architecture, WCAG accessibility, responsive, DOM complexity |
| `/quick-wins` | [quick-wins](skills/quick-wins/) | Low-effort fixes — security hardening, placeholder cleanup, header fixes, accessibility |
| `/reproduce-step` | [reproduce-step](skills/reproduce-step/) | Verify findings — step-by-step reproduction with evidence and file references |
| `/explain-code-with-file-reference` | [explain-code-with-file-reference](skills/explain-code-with-file-reference/) | Code walkthrough — trace execution flow with exact file paths and line numbers |
| `/audit-report` | [audit-report](skills/audit-report/) | Generate report — compile findings into client-ready document with health scores |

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
/frontend-review                         → Theme & accessibility review
```

### After the audit

```
/quick-wins                              → Extract low-effort, high-impact fixes
/reproduce-step CSP allows unsafe-inline → Verify a specific finding
/explain-code-with-file-reference Ves/Megamenu → Understand how code works
```

## What gets audited

| Category | Key checks |
|---|---|
| **Environment** | Magento version, PHP, deploy mode, composer audit, indexers, cron |
| **Code quality** | ObjectManager usage, raw SQL, DI violations, god classes, PHPCS, PHPStan |
| **Security** | Patch level vs APSB bulletins, CSP headers, HSTS, version disclosure, XSS, admin ACL |
| **Performance** | DOM size, HTML weight, JS/CSS payload, script count, third-party overhead, FPC |
| **Extensions** | Maintenance, core overrides, plugin conflicts, composer vulnerabilities |
| **Database** | Declarative schema, indexes, whitelist, data patches, log rotation |
| **SEO** | H1 structure, meta descriptions, JSON-LD, sitemap quality, robots.txt, image alts |
| **Frontend** | Theme type (Luma/Hyvä), accessibility (WCAG), viewport, responsive, DOM duplication |

## Real audit examples

These skills include real findings and measurements from:

**Bailey-Pottery** (External audit, Oct 2026):
- Overall health: 5.5/10 | 1 Critical, 6 High, 9 Medium
- 1.19 MB HTML homepage | 8,696 DOM nodes | 248 scripts
- Unverified patch level | Public `/magento_version` | Weak CSP | Missing HSTS

**Tilbar** (External audit, Nov 2026):
- Overall health: 6/10 | 4 High, 8 Medium
- 3.3 MB JS across 170 scripts | 1.16 MB render-blocking CSS | 10,831 DOM nodes
- Checkout JS on homepage | Pinch-zoom disabled | No H1 on homepage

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
    │   ├── SKILL.md
    │   └── references/
    ├── performance-scan/              → /performance-scan
    │   ├── SKILL.md
    │   └── references/
    ├── seo-check/                     → /seo-check
    │   └── SKILL.md
    ├── extension-review/              → /extension-review
    │   └── SKILL.md
    ├── frontend-review/               → /frontend-review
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
