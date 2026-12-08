---
name: audit-report
description: >-
  Generate a formatted, client-ready audit report from findings. Compiles findings
  from /code-audit, /security-scan, /performance-scan, /seo-check, /extension-review,
  and /frontend-review into an executive summary with health scores, finding tables,
  quick wins, and a prioritized roadmap.
  Use when the user says /audit-report, asks to generate a report, compile findings,
  create the final audit document, or produce a client deliverable.
disable-model-invocation: true
---

# Audit Report — Generate Client-Ready Document

Compile all audit findings into a professional report. This skill takes
findings from other audit skills and formats them into a deliverable.

## How to run

```
/audit-report
/audit-report from current findings
/audit-report for current project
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

Collect findings from all completed audit skills:

| Source skill | Section in report |
|---|---|
| `/code-audit` Steps 2–8 | Environment, Code, Extensions, Database, Frontend |
| `/security-scan` | Security |
| `/performance-scan` | Performance |
| `/seo-check` | SEO |
| `/extension-review` | Extensions |
| `/frontend-review` | Frontend |
| `/quick-wins` | Quick wins table |

If only some skills were run, include those sections and mark others as
"Not included in this engagement."

### Step 2: Classify and score

**Count findings by severity:**

```
Critical: [count]
High: [count]
Medium: [count]
Low: [count]
Info: [count]
```

**Calculate health scores (1–10):**

| Dimension | Score guide |
|---|---|
| **Overall health** | Weighted average; Critical findings cap at 5 |
| **Performance** | Based on CWV indicators, page weight, DOM size |
| **Security** | Based on patch status, headers, CSP, code patterns |
| **Code quality** | Based on PHPCS, patterns, DI, architecture |
| **Infrastructure** | Based on cache, CDN, server config |
| **SEO** | Based on meta, structured data, sitemap, accessibility |
| **Maintainability** | Based on extension count, overrides, tech debt |

**Score benchmarks from real audits:**

| Project | Overall | Perf | Security | Code | Infra | SEO | Maintain |
|---|---|---|---|---|---|---|---|
| Sample A | 5.5 | 4 | 4 | N/A | 6 | 6 | 5 |
| Sample B | 6 | 4 | — | — | 6 | 6.5 | 4 |

### Step 3: Write executive summary

**Template:**

```markdown
## Executive summary

[Project name] runs a **[Magento version] [Edition]** storefront on a
**[theme name]** theme, fronted by **[CDN/WAF]**, with **[cache status]**.

The dominant risks are:
1. **[Top risk]** — [one sentence evidence]
2. **[Second risk]** — [one sentence evidence]
3. **[Third risk]** — [one sentence evidence]

[Positive observations in one sentence.]
```

**Rules:**
- 2–3 paragraphs maximum
- Lead with risks, end with positives
- Use specific numbers from findings
- Reference the evidence, don't guess
- Mention what was Unable to verify

### Step 4: Build findings tables

**Top critical/high findings table:**

```markdown
### Top critical / high findings

| # | Title | Category | Severity | Priority |
|---|---|---|---|---|
| 1 | [Most critical first] | | | Immediate |
| 2 | | | | High |
```

**Detailed findings per category** (use this table format):

```markdown
| # | Title | Severity | Evidence | Risk | Business impact | Recommendation | Effort | Priority |
```

**Every finding MUST have:**
- Specific evidence (file:line, URL, CLI output, measurement)
- WHY → HOW → Benefit in recommendation
- Effort estimate (S/M/L)
- Priority (Immediate/High/Medium/Low)

### Step 5: Extract quick wins

Filter all findings where Effort = S and Impact is High:

```markdown
### Top 10 quick wins

| # | Title | Effort | Expected benefit |
|---|---|---|---|
| 1 | | S | |
```

**Priority order:** Security → Performance → SEO → UX → Cleanup

### Step 6: Create roadmap

```markdown
## Recommended roadmap

| Phase | Timeline | Items |
|---|---|---|
| **Immediate** | 0–2 weeks | [Critical security, checkout blockers] |
| **Short term** | 1–2 months | [High performance, code debt] |
| **Medium term** | 3–6 months | [SEO, UX improvements] |
| **Long term** | 6+ months | [Platform upgrade, architecture] |
```

**Real roadmap examples:**

**Sample A (external URL audit):**
- Immediate: Confirm patch + APSB26-146; block /magento_version; enable HSTS
- Short term: Megamenu reduction; image alts; sitemap; CSP tightening
- Medium term: CWV program; search improvements; 404 crawl
- Long term: Hyvä evaluation; full code/DB audit with SSH access

**Sample B (external URL audit):**
- Immediate: bin/magento --version vs APSB26-153; remove zoom lock; add H1s
- Short term: Critical CSS; remove checkout JS from global; OneTrust CSS; image attrs
- Medium term: robots.txt; PDP descriptions; GTM tag diet; customer sections
- Long term: Extension matrix for next minor; possible theme change

### Step 7: Document limitations

**Appendix must include:**

```markdown
## Appendix

### Commands / checks run
- [List all tools, URLs, CLI commands used]

### Sections skipped / Unable to verify
- [List with reasons]

### Out of scope
- Penetration testing
- Load testing
- Full vendor/ code review
- Legal/license audit

### Remediation skills
- Code fixes → magento-module
- Browser testing → magento-browser-testing
- Re-audit → code-audit
```

## Full report template

See [references/full-template.md](references/full-template.md) for the complete
copy-paste template.

## Report quality checklist

Before delivering:

- [ ] Every finding has specific evidence (not "probably" or "likely")
- [ ] "Unable to verify" used for anything not confirmed
- [ ] Health scores justified (not arbitrary)
- [ ] Quick wins are truly effort S
- [ ] Roadmap phases are realistic
- [ ] No implementation details (findings only, unless asked)
- [ ] Positive findings documented (not just problems)
- [ ] Report is suitable for non-technical stakeholders
- [ ] Appendix lists all limitations
