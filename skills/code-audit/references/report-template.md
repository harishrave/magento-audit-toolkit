# Code Audit Report Template (internal)

Prefer the Google Doc card format in
[docs/google-doc-reports/02-code-audit.md](../../../docs/google-doc-reports/02-code-audit.md)
for client paste. This file is a short internal outline.

## Outline

1. Executive summary + health scores (1–10)
2. Inventory (version, modules, theme, OM/load counts)
3. Critical / High / Medium finding **cards** (not tables)
4. Top code refs (`file:line`)
5. Quick wins
6. Roadmap: Immediate / Short / Medium
7. Unable to verify + commands run

## Finding card (Google Doc — simple words)

```
ISSUE
Name:
Priority: Must fix now | High | Medium | Low
Area: Code quality | Speed | Security | Standards
In simple words:
What could go wrong for the business:
What we recommend:
Effort: Small | Medium | Large
Where we saw it (for the technical team): path/file.php:line
```

## Scope reminder

`app/code`, `app/design`, related `app/etc` only unless user expands scope.
Findings only — do not implement fixes.
