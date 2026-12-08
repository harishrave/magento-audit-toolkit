# Magento Audit Toolkit

AI agent skills for running structured code audits on Magento 2 / Adobe Commerce / PHP projects. Install once, then type a simple command to audit any project.

> Built from real audits on **Tilbar** and **Bailey Pottery** projects at RaveDigital.

## Skills included

| Command | Skill | What it does |
|---|---|---|
| `/code-audit` | [code-audit](skills/code-audit/) | Run a full structured audit — environment, code, security, performance, extensions, database, frontend |
| `/reproduce-step` | [reproduce-step](skills/reproduce-step/) | Reproduce and verify audit findings with step-by-step evidence |
| `/explain-code-with-file-reference` | [explain-code-with-file-reference](skills/explain-code-with-file-reference/) | Explain how code works with exact file paths and line numbers |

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
```

## Usage

Open a new Agent chat in your project and type:

### `/code-audit`

Runs a full audit with health scores and evidence-backed findings:

```
/code-audit
```

Output: Executive summary, health scores (1–10), categorized findings table, quick wins, and a prioritized roadmap.

### `/reproduce-step`

Reproduce a specific finding from an audit:

```
/reproduce-step ObjectManager direct usage in OrderExport
/reproduce-step missing HSTS header
/reproduce-step all critical findings
```

Output: Step-by-step reproduction with file references, screenshots, and confirmed/not-found status.

### `/explain-code-with-file-reference`

Understand how a module or feature works:

```
/explain-code-with-file-reference app/code/Shero/CustomCheckout
/explain-code-with-file-reference how checkout payment works
/explain-code-with-file-reference Ves/Megamenu
```

Output: Module structure map, execution flow trace, and code snippets with exact file:line references.

## What gets audited

| Category | Checks |
|---|---|
| **Environment** | Magento version, PHP, deploy mode, composer audit, indexers, cron |
| **Code quality** | ObjectManager usage, raw SQL, DI violations, god classes, PHPCS, PHPStan |
| **Security** | Patch level, CSP headers, admin URL, version disclosure, XSS, SQL injection patterns |
| **Performance** | Around plugins, N+1 queries, missing indexes, FPC, DOM size, JS weight |
| **Extensions** | Maintenance status, core overrides, conflicts, license |
| **Database** | Declarative schema, indexes, whitelist, data patches, log rotation |
| **Frontend** | Theme inheritance, accessibility, responsive, placeholder content |

## Project structure

```
magento-audit-toolkit/
├── install.sh
├── README.md
└── skills/
    ├── code-audit/
    │   ├── SKILL.md
    │   └── references/
    │       ├── audit-checklist.md
    │       └── report-template.md
    ├── reproduce-step/
    │   ├── SKILL.md
    │   └── references/
    │       └── reproduce-guide.md
    └── explain-code-with-file-reference/
        ├── SKILL.md
        └── references/
            └── magento-architecture.md
```

## Works with

- [magento-agent-skills](https://github.com/harishrave/magento-agent-skills) — Module development, browser testing, and enterprise audit skills
- Any Magento 2.4.x / Mage-OS / Adobe Commerce project
- Code-only audits (no server access needed — just the codebase)

## Requirements

- Magento 2 / PHP codebase
- AI agent: Cursor, Claude Code, Codex, Copilot, Windsurf, or similar
- `bin/magento` CLI access (optional — improves coverage)

## Copyright

Copyright (c) 2026 RaveDigital. All rights reserved.
