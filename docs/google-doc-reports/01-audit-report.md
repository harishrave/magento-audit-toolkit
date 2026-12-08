# Google Doc — Full Audit Report (`/audit-report`)

**Paste into Google Doc** — copy from the title line below to the end.

---

Magento Project Audit — [Project Name]

Project: [URL]
Audit date: [YYYY-MM-DD]
Auditor: RaveDigital
Edition: [Open Source / Adobe Commerce] [version]
Scope: [Full / selected categories]
Resources available: [code / SSH / DB / admin / URL]
Not available: [list]

Executive summary

[2–3 paragraphs: overall health, dominant risks, key recommendations]

Health scores (1–10)

Dimension | Score | Summary
--- | --- | ---
Overall health | X | 
Performance | X | 
Security | X | 
Code quality | X | 
Infrastructure | X | 
SEO | X | 
Maintainability | X | 

Finding counts

Severity | Count
--- | ---
Critical | 
High | 
Medium | 
Low | 
Info | 

Top critical / high findings

# | Title | Category | Severity | Priority
--- | --- | --- | --- | ---
1 |  |  |  | 
2 |  |  |  | 
3 |  |  |  | 

Top 10 quick wins

# | Title | Effort | Expected benefit
--- | --- | --- | ---
1 |  | S | 
2 |  | S | 
3 |  | S | 

Top recommendations

1. [Immediate]
2. [Short term]
3. [Medium / long term]

1. Environment

Component | Current | Status | Notes
--- | --- | --- | ---
Magento version |  |  | 
PHP |  |  | 
Deploy mode |  |  | 
Theme |  |  | 
CDN / FPC |  |  | 

# | Title | Severity | Evidence | Recommendation | Effort | Priority
--- | --- | --- | --- | --- | --- | ---
1.1 |  |  |  |  |  | 

2. Code quality

# | Title | Severity | Evidence | Affected files | Recommendation | Effort | Priority
--- | --- | --- | --- | --- | --- | --- | ---
2.1 |  |  |  |  |  |  | 

3. Extensions

Module | Vendor | Version | Purpose | Upgrade risk | Recommendation
--- | --- | --- | --- | --- | ---
 |  |  |  |  | 

4. Database

# | Title | Severity | Evidence | Recommendation | Effort
--- | --- | --- | --- | --- | ---
4.1 |  |  |  |  | 

5. Performance

Page | HTML decoded | DOM nodes | Scripts | Load
--- | --- | --- | --- | ---
Homepage |  |  |  | 
PLP |  |  |  | 
PDP |  |  |  | 

# | Title | Severity | Evidence | Recommendation | Effort
--- | --- | --- | --- | --- | ---
5.1 |  |  |  |  | 

6. Security

# | Title | Severity | Evidence | Recommendation | Effort | Priority
--- | --- | --- | --- | --- | --- | ---
6.1 |  |  |  |  |  | 

7. Infrastructure

Resource | Status | Finding
--- | --- | ---
 |  | 

8. SEO

# | Title | Severity | Evidence | Recommendation
--- | --- | --- | --- | ---
8.1 |  |  |  | 

9. Frontend

# | Title | Severity | Evidence | Recommendation
--- | --- | --- | --- | ---
9.1 |  |  |  | 

10. Magento best practices

Area | Status | Finding
--- | --- | ---
Cron |  | 
Indexers |  | 
Cache |  | 

11. Business opportunities

Opportunity | Evidence | Expected benefit | Effort | Priority
--- | --- | --- | --- | ---
 |  |  |  | 

Recommended roadmap

Phase | Timeline | Items
--- | --- | ---
Immediate | 0–2 weeks | 
Short term | 1–2 months | 
Medium term | 3–6 months | 
Long term | 6+ months | 

Appendix

Commands / checks run
- 

URLs / files sampled
- 

Sections skipped / Unable to verify
- 

Out of scope
- Penetration testing
- Load testing
- Full vendor code review

Remediation
- Code → magento-module / implement in project
- Re-audit → /code-audit
- Static analysis → /phpcs-phpstan-audit
- Logs → /logs-review

Recommendations only. Production changes require staging validation and change management.
