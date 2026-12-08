---
name: audit-report
description: >-
  Generate a formatted, client-ready audit report from findings. Compiles findings
  from /code-audit, /security-scan, /performance-scan, /seo-check, /extension-review,
  /frontend-review, /phpcs-phpstan-audit, and /logs-review into an executive summary
  with health scores, finding tables,
  quick wins, and a prioritized roadmap.
  Use when the user says /audit-report, asks to generate a report, compile findings,
  create the final audit document, or produce a client deliverable.
disable-model-invocation: true
---

# Audit Report — Generate Client-Ready Document

Compile audit findings into a professional report.

## How to run

```
/audit-report
/audit-report from current findings
/audit-report executive-summary-only
```

## Report generation workflow

```
Report Progress:
- [ ] Step 1: Gather all findings
- [ ] Step 2: Classify and score
- [ ] Step 3: Write executive summary
- [ ] Step 4: Build findings tables
- [ ] Step 5: Extract quick wins
- [ ] Step 6: Create roadmap
- [ ] Step 7: Document limitations
```

### Step 1: Gather all findings

| Source skill | Section in report |
|---|---|
| `/code-audit` | Environment, Code, Extensions, Database, Frontend |
| `/security-scan` | Security |
| `/performance-scan` | Performance |
| `/seo-check` | SEO |
| `/extension-review` | Extensions |
| `/frontend-review` | Frontend |
| `/phpcs-phpstan-audit` | Code quality / static analysis |
| `/logs-review` | Operations / stability (logs) |
| `/quick-wins` | Quick wins table |

If only some skills were run, include those sections and mark others as not in scope.

### Step 2: Classify and score

Count findings by severity, then score dimensions 1–10:

| Dimension | Score guide |
|---|---|
| Overall health | Weighted average; Critical findings cap at 5 |
| Performance | Page weight, DOM size, JS/CSS, CWV indicators |
| Security | Patch status, headers, CSP, code patterns |
| Code quality | PHPCS, DI, architecture |
| Infrastructure | Cache, CDN, server config |
| SEO | Meta, structured data, sitemap, accessibility |
| Maintainability | Extension count, overrides, tech debt |

### Step 3: Write executive summary

2–3 paragraphs:
1. What the store is (edition, theme type, CDN/cache if known)
2. Top 2–3 dominant risks with evidence
3. Positive observations and verification gaps

### Step 4: Build findings tables

```markdown
| # | Title | Category | Severity | Priority |
```

Detailed findings must include: Title, Severity, Category, Evidence, Affected files,
Risk, Business impact, Recommendation (WHY/HOW/benefit), Effort, Priority.

### Step 5: Extract quick wins

Filter Effort = S with High impact. Order: Security → Performance → SEO → UX → Cleanup.

### Step 6: Create roadmap

| Phase | Timeline | Focus |
|---|---|---|
| Immediate | 0–2 weeks | Critical security, checkout blockers |
| Short term | 1–2 months | High performance, code debt |
| Medium term | 3–6 months | SEO, UX improvements |
| Long term | 6+ months | Platform upgrade, architecture |

### Step 7: Document limitations

Appendix must list: commands run, URLs/files sampled, sections skipped,
Unable to verify items, out of scope, remediation skill handoffs.

## Full report template

See [references/full-template.md](references/full-template.md).

## Report quality checklist

- [ ] Every finding has specific evidence
- [ ] "Unable to verify" used when not confirmed
- [ ] Health scores justified
- [ ] Quick wins are truly effort S
- [ ] Roadmap phases are realistic
- [ ] Findings only (no unsolicited implementation)
- [ ] Positives documented
- [ ] Suitable for non-technical stakeholders


## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using:

[01-audit-report.md](../../docs/google-doc-reports/01-audit-report.md)

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.
Use issue cards, not dense technical tables.
Output under: **Google Doc — paste below**.
Do not invent findings.

