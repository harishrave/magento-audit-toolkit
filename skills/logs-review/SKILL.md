---
name: logs-review
description: >-
  Review Magento 2 / Adobe Commerce logs for audit findings: exception.log,
  system.log, debug.log, payment, cron, connectivity, and custom module logs.
  Groups repeating errors, maps stack traces to files, ranks severity, and
  produces an evidence-backed log audit summary.
  Use when the user says /logs-review, asks for log audit, exception log review,
  system log analysis, or to investigate Magento var/log errors.
disable-model-invocation: true
---

# Logs Review Audit

Read-only audit of Magento logs. Identify recurring failures, map them to code,
and report evidence-backed findings. Do not clear or truncate logs unless asked.

## How to run

```
/logs-review
/logs-review exception
/logs-review system
/logs-review payment
/logs-review last-24h
/logs-review var/log/exception.log
```

Default scope: `var/log/` (and Cloud `var/log/` / `var/report/` when present).

## Audit checklist

```
Logs Review Progress:
- [ ] Step 1: Inventory log files
- [ ] Step 2: Size / freshness / rotation
- [ ] Step 3: Exception log analysis
- [ ] Step 4: System / debug / other logs
- [ ] Step 5: Group, map, and rank
- [ ] Step 6: Write audit summary
```

### Step 1: Inventory log files

```bash
ls -lah var/log/ 2>/dev/null
ls -lah var/report/ 2>/dev/null | head -30
find var/log -type f -name "*.log" 2>/dev/null | sort
```

Common Magento logs:

| File | What it usually contains |
|---|---|
| `var/log/exception.log` | Uncaught exceptions / stack traces |
| `var/log/system.log` | Warnings, notices, module messages |
| `var/log/debug.log` | Verbose debug (should not be noisy in prod) |
| `var/log/payment.log` or gateway logs | Payment failures |
| `var/log/cron.log` / cron schedule issues | Cron job failures |
| `var/log/commerce-data-export.log` | Feed / export issues |
| Custom module logs | Vendor-specific `var/log/*.log` |
| `var/report/*` | Magento report dumps (often paired with exceptions) |

If `var/log` is missing or empty → **"Unable to verify — no log access"**.

### Step 2: Size / freshness / rotation

```bash
find var/log -type f -name "*.log" -printf "%s\t%TY-%Tm-%Td %TH:%TM\t%p\n" 2>/dev/null | sort -nr | head -30
du -sh var/log var/report 2>/dev/null
```

Flag:
- Very large logs (hundreds of MB / GB) without rotation
- `debug.log` growing in production
- Stale logs when errors are expected (may mean logging disabled or wrong env)

### Step 3: Exception log analysis

```bash
# Recent entries
tail -n 200 var/log/exception.log 2>/dev/null

# Count recurring exception class / message fingerprints
rg -o "^(\[\d{4}-\d{2}-\d{2}[^\]]*\])?.*Exception.*" var/log/exception.log 2>/dev/null | tail -100

# Top repeating lines / exception types
rg -N "Exception|Error" var/log/exception.log 2>/dev/null | sed 's/\[.*\] //' | sort | uniq -c | sort -rn | head -40

# App code references in stacks
rg "app/code/|vendor/[^/]+/[^/]+" var/log/exception.log 2>/dev/null | sort | uniq -c | sort -rn | head -40
```

For each top exception cluster, capture:
1. Exception class / message
2. Approximate frequency
3. First/last seen timestamps (if present)
4. Top stack frames pointing at `app/code` or third-party modules
5. Likely trigger (checkout, admin, cron, API, indexer)

### Step 4: System / debug / other logs

```bash
# System log — warnings and criticals
tail -n 200 var/log/system.log 2>/dev/null
rg -i "critical|error|exception|failed|deprecated" var/log/system.log 2>/dev/null | tail -100
rg -i "critical|error|exception|failed|deprecated" var/log/system.log 2>/dev/null \
  | sed 's/\[.*\] //' | sort | uniq -c | sort -rn | head -40

# Debug log — should be quiet in production
wc -l var/log/debug.log 2>/dev/null
rg -i "error|exception" var/log/debug.log 2>/dev/null | tail -50

# Payment / cron / custom
ls var/log/*payment* var/log/*cron* var/log/*connect* 2>/dev/null
tail -n 100 var/log/*payment*.log 2>/dev/null
```

Also check Magento report IDs if referenced:

```bash
ls -lt var/report 2>/dev/null | head -20
# Open matching report file when exception mentions report ID
```

### Step 5: Group, map, and rank

| Severity | Examples |
|---|---|
| Critical | Checkout/payment/order exceptions; data corruption; auth bypass signals |
| High | Recurring admin/API fatals; cron failing for catalog/index/email; DB connection errors |
| Medium | Module warnings, deprecated usage spam, intermittent third-party timeouts |
| Low | Noise, one-off notices, expected lock messages with low count |
| Info | Healthy quiet logs / proper rotation observed |

Map stack frames → files:

```bash
# After identifying Vendor\\Module\\Class in stack:
rg "class ClassName" app/code/Vendor/Module -n
```

Prefer confirming the file exists before citing it. Use `/reproduce-step` to explain one error and get reproduce steps.

### Step 6: Write audit summary

```markdown
# Logs Review Audit — [Project]

**Date:** YYYY-MM-DD
**Scope:** var/log (and var/report if present)
**Window:** [last N lines / last 24h / full file]

## Summary

| Log | Size | Last modified | Top issue |
|---|---|---|---|
| exception.log | | | |
| system.log | | | |
| debug.log | | | |

## Top findings

| # | Title | Severity | Evidence | Likely area | Recommendation | Effort |
|---|---|---|---|---|---|---|
| 1 | | | exception.log + stack → file | Checkout | | |

## Recurring exception clusters

| Fingerprint | Count | First/Last | Modules / files |
|---|---|---|---|
| | | | |

## Operational observations

- Log rotation: OK / missing
- debug.log in production: quiet / noisy / absent
- Payment / cron specific issues: ...

## Unable to verify

- [no SSH / empty logs / truncated / rotated away]
```

## Safety rules

- **Read-only** by default — do not delete, truncate, or `> log` redirect
- Do not paste secrets (tokens, full card data, passwords) into the report
- Redact PII in customer/order messages when quoting logs
- If logs are huge, sample with `tail` / `rg` — do not dump entire files into chat

## Related skills

| Next step | Skill |
|---|---|
| Confirm a specific exception in code | `/reproduce-step` |
| Explain the failing class | `/explain-code-with-file-reference` |
| Static analysis of the same module | `/phpcs-phpstan-audit` |
| Include in client report | `/audit-report` |


## Google Doc output

After completing this skill, also produce a **Google Doc paste-ready** report using:

[09-logs-review.md](../../docs/google-doc-reports/09-logs-review.md)

Fill every section with evidence-backed findings. Leave unused rows blank or delete them.
Output the filled body in chat under a heading: **Google Doc — paste below**.
Do not invent findings.

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.

