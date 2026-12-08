# Google Doc — Code Audit (`/code-audit`)

**Paste into Google Doc** — copy from the title line below to the end.

Use **finding cards** (not markdown tables). Duplicate a FINDING block per issue.

---

Code Audit Report — [Project Name]

Project: [path or URL]
Audit date: [YYYY-MM-DD]
Auditor: RaveDigital
Scope: app/ (app/code, app/design, related app/etc)
Findings only: Yes — no fixes implemented
Resources: [code / CLI]
Not available: [list]

Executive summary

[2–3 paragraphs: overall health, dominant code risks, top recommendations]


Health scores (1–10)

Overall: [X] — [one-line justification]
Code quality: [X] — […]
Performance: [X] — […]
Security: [X] — […]
Maintainability: [X] — […]


Finding counts

Critical: [N]
High: [N]
Medium: [N]
Low: [N]


INVENTORY

Magento version: […]
Deploy mode: […]
app/code modules (enabled / present): […]
Theme(s): […]
ObjectManager::getInstance hits (app/code): [N]
->load( hits (app/code): [N]
PHPCS Magento2 summary: […] or Unable to verify


——— CRITICAL FINDINGS ———


FINDING
Title: [short specific title]
Severity: Critical
Category: [Code quality | Performance | Security | Coding standards | Inventory]
Simple summary: [1–2 sentences for stakeholders]
Technical detail: [what is wrong and why it matters]
Evidence: [app/code/.../File.php:123]
[optional CLI line]
Risk / business impact: […]
Recommendation: WHY — […] | HOW — […] | Benefit — […]
Effort: S | M | L
Priority: Immediate


——— HIGH FINDINGS ———


FINDING
Title: […]
Severity: High
Category: […]
Simple summary: […]
Technical detail: […]
Evidence: [file:line]
Risk / business impact: […]
Recommendation: WHY — […] | HOW — […] | Benefit — […]
Effort: S | M | L
Priority: Immediate | Short


——— MEDIUM FINDINGS ———


FINDING
Title: […]
Severity: Medium
Category: […]
Simple summary: […]
Technical detail: […]
Evidence: [file:line]
Risk / business impact: […]
Recommendation: WHY — […] | HOW — […] | Benefit — […]
Effort: S | M | L
Priority: Short | Medium


——— TOP CODE REFS ———

1. [app/code/.../File.php:123] — [issue in one line]
2. [app/code/.../File.php:45] — […]
3. […]


——— QUICK WINS ———

1. [Fix] — Effort S — [benefit]
2. […]
3. […]


——— ROADMAP ———

Immediate (0–2 weeks)
- […]

Short (1–2 months)
- […]

Medium (3–6 months)
- […]


——— UNABLE TO VERIFY ———

- […]


——— COMMANDS RUN ———

- […]


Recommendations only. Production changes require staging validation and change management.
