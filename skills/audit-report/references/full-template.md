# Full Audit Report Template

Copy this template and fill in findings. Every `[bracket]` is a placeholder.

---

```markdown
# Magento Project Audit — [Project Name]

**Project:** [URL]
**Audit date:** [YYYY-MM-DD]
**Auditor:** RaveDigital
**Edition:** [Magento Open Source / Adobe Commerce] [version if known]
**Scope:** [Full audit / Code-only / External / Specific categories]
**Resources available:** [Code, SSH, DB, admin, staging URL, APM]
**Not available:** [List what was inaccessible]

---

## Executive summary

[2–3 paragraphs: overall health, dominant risks, key recommendations]

### Health scores (1–10)

| Dimension | Score | Summary |
|---|---|---|
| Overall health | **X** | |
| Performance | **X** | |
| Security | **X** | |
| Code quality | **X** | |
| Infrastructure | **X** | |
| SEO | **X** | |
| Maintainability | **X** | |

### Finding counts

| Severity | Count |
|---|---|
| Critical | X |
| High | X |
| Medium | X |
| Low | X |
| Info | X |

---

## Top critical / high findings

| # | Title | Category | Severity | Priority |
|---|---|---|---|---|
| 1 | | | | |

## Top 10 quick wins

| # | Title | Effort | Expected benefit |
|---|---|---|---|
| 1 | | S | |

## Top recommendations

1. **[Category] ([timeline]):** [Action]
2. **[Category] ([timeline]):** [Action]
3. **[Category] ([timeline]):** [Action]

---

## 1. Environment

| Component | Current | Status | Notes |
|---|---|---|---|
| Magento version | | | |
| PHP | | | |
| Database | | | |
| Redis / Valkey | | | |
| OpenSearch | | | |
| Deployment mode | | | |
| Theme | | | |
| CDN | | | |
| FPC | | | |

| # | Title | Severity | Evidence | Recommendation | Effort | Priority |
|---|---|---|---|---|---|---|
| 1.1 | | | | | | |

---

## 2. Code quality

| # | Title | Severity | Evidence | Affected files | Recommendation | Effort | Priority |
|---|---|---|---|---|---|---|---|
| 2.1 | | | | | | | |

---

## 3. Extensions

| Module | Vendor | Version | Purpose | Upgrade risk | Recommendation |
|---|---|---|---|---|---|
| | | | | | |

| # | Title | Severity | Evidence | Recommendation | Effort |
|---|---|---|---|---|---|
| 3.1 | | | | | |

---

## 4. Database

| # | Title | Severity | Evidence | Recommendation | Effort |
|---|---|---|---|---|---|
| 4.1 | | | | | |

---

## 5. Performance

| Page | HTML decoded | DOM nodes | Scripts | CSS | Load |
|---|---|---|---|---|---|
| Homepage | | | | | |
| PLP | | | | | |
| PDP | | | | | |

| # | Title | Severity | Evidence | Recommendation | Effort |
|---|---|---|---|---|---|
| 5.1 | | | | | |

---

## 6. Security

| # | Title | Severity | Evidence | Recommendation | Effort | Priority |
|---|---|---|---|---|---|---|
| 6.1 | | | | | | |

---

## 7. Infrastructure

| Resource | Status | Finding |
|---|---|---|
| | | |

---

## 8. SEO

| # | Title | Severity | Evidence | Recommendation |
|---|---|---|---|---|
| 8.1 | | | | |

---

## 9. Frontend

| # | Title | Severity | Evidence | Recommendation |
|---|---|---|---|---|
| 9.1 | | | | |

---

## 10. Magento best practices

| Area | Status | Finding |
|---|---|---|
| Cron | | |
| Indexers | | |
| Cache | | |
| Static signing | | |
| JS minify | | |

---

## 11. Business opportunities

| Opportunity | Evidence | Expected benefit | Effort | Priority |
|---|---|---|---|---|
| | | | | |

---

## Recommended roadmap

| Phase | Timeline | Items |
|---|---|---|
| **Immediate** | 0–2 weeks | |
| **Short term** | 1–2 months | |
| **Medium term** | 3–6 months | |
| **Long term** | 6+ months | |

---

## Appendix

### Commands / checks run
- [List]

### URLs sampled
- [List]

### Sections skipped / Unable to verify
- [List with reasons]

### Out of scope
- Penetration testing
- Load testing
- Full vendor/ code review
- Legal/license audit

### Remediation
- Code → magento-module skill
- Browser tests → magento-browser-testing skill
- Re-audit → code-audit skill

---

*Recommendations only. Production changes require staging validation and change management.*
```
