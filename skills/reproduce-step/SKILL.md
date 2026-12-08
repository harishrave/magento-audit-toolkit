---
name: reproduce-step
description: >-
  Explain Magento 2 / Adobe Commerce error logs and provide clear steps to
  reproduce the failure. Works from exception.log, system.log, debug.log,
  payment/cron/custom logs, or a pasted stack trace. Maps the error to code,
  describes what it means, and writes a reproduction playbook.
  Use when the user says /reproduce-step, asks to reproduce a log error,
  explain an exception, or get steps to trigger a Magento log failure.
disable-model-invocation: true
---

# Reproduce Step — Log Errors Only

**Scope:** Magento **error logs** only.

Explain what a log error means and give **steps to reproduce** it.  
Do **not** use this skill for PHPCS/PHPStan, security headers, SEO, or general code-audit findings.

## How to run

```
/reproduce-step
/reproduce-step exception.log
/reproduce-step system.log payment timeout
/reproduce-step <paste stack trace or error message>
/reproduce-step var/log/exception.log last payment error
```

If no log is given, ask for: log file path, pasted error/stack, or recent failure context (checkout, cron, admin, API).

## Workflow

```
Reproduce Log Progress:
- [ ] Step 1: Collect log evidence
- [ ] Step 2: Explain the error
- [ ] Step 3: Map stack → code
- [ ] Step 4: Write steps to reproduce
- [ ] Step 5: Confirm / status
```

### Step 1: Collect log evidence

```bash
ls -lah var/log/ 2>/dev/null
ls -lt var/report 2>/dev/null | head -15

# Recent exceptions
tail -n 200 var/log/exception.log 2>/dev/null
rg -n -i "exception|error|critical|failed" var/log/exception.log 2>/dev/null | tail -40

# System / payment / cron
tail -n 200 var/log/system.log 2>/dev/null
rg -n -i "error|exception|failed" var/log/system.log 2>/dev/null | tail -40
rg -n -i "error|fail|timeout|decline" var/log/*payment*.log 2>/dev/null | tail -40
rg -n -i "error|exception|failed" var/log/*cron*.log 2>/dev/null | tail -40

# One fingerprint with context
rg -n -C 25 "UNIQUE_MESSAGE_OR_EXCEPTION_CLASS" var/log/exception.log 2>/dev/null | tail -120
```

Capture for the chosen error:
- Log file + approximate time
- Exception class / message fingerprint
- Full (or redacted) stack excerpt
- Count of recent repeats (if available)

**Safety:** read-only; redact tokens, passwords, PII, card data in output.

If `var/log` is empty/missing → **"Unable to verify — no log access"** and ask for a pasted stack.

### Step 2: Explain the error

In plain language + technical detail:

| Field | Content |
|---|---|
| What failed | One sentence |
| Where | Request area: checkout / admin / cron / API / indexer / other |
| Why (likely) | Root-cause hypothesis from message + stack |
| Impact | Customer / admin / ops impact |
| Severity | Critical / High / Medium / Low |

Do not invent Magento version bugs or vendor CVEs without evidence.

### Step 3: Map stack → code

```bash
# From stack frames (Vendor\Module\Class or app/code path)
rg "ClassName" app/code/ -n --glob "*.php" | head -30
rg "ClassName" vendor/Vendor/Package -n --glob "*.php" 2>/dev/null | head -20

# Open cited file:line from stack when path exists
```

Confirm files exist before citing. Prefer `app/code` then third-party `vendor/`.

If only Magento core frames → say so; still provide reproduce steps from the request path in the log.

### Step 4: Steps to reproduce (required)

Write a **numbered playbook** someone else can follow:

```
Steps to reproduce
Preconditions:
- Deploy mode / env (if known)
- User role (guest / customer / admin)
- Sample SKU / order / cron job name (if in log)
- Feature flag / config path (if known)

Steps:
1. …
2. …
3. …
4. Observe error / same exception in var/log/…

Expected: …
Actual: … (matches log fingerprint …)

Where to look after reproducing:
- var/log/exception.log (or named log)
- var/report/<id> if referenced
- file:line from stack
```

Make steps concrete (URLs, admin paths, CLI cron commands). If the log does not include enough context to reproduce reliably, say what is missing and give the **best-effort** steps + how to capture a better stack next time.

Optional CLI reproduce helpers (when appropriate):

```bash
# Example: re-run a cron group that appears in the log
bin/magento cron:run --group=INDEX_OR_GROUP 2>/dev/null

# Example: hit a known route after setup
curl -sI "https://SITE/path-from-log"
```

### Step 5: Status

| Status | Meaning |
|---|---|
| Confirmed | Error still present / steps reproduce the same fingerprint |
| Partial | Explained + mapped; reproduce steps incomplete or env blocked |
| Not reproducible | Cannot trigger; log rotated or insufficient context |
| Stale | Fingerprint not in current logs |

## Output format

```
LOG REPRODUCE
Title: [short error title]
Log source: var/log/exception.log (or …)
Fingerprint: [ExceptionClass / message]
Severity: Critical | High | Medium | Low
Status: Confirmed | Partial | Not reproducible | Stale

Explanation (simple):
[…]

Explanation (technical):
[…]

Evidence:
- Timestamp / count: …
- Stack excerpt (redacted): …
- Code map: app/code/.../File.php:123

Impact:
[…]

Steps to reproduce:
Preconditions: …
1. …
2. …
3. …
Expected: …
Actual: …

Next checks:
- …
```

## Out of scope

Redirect elsewhere:

| Request | Use instead |
|---|---|
| Broad log inventory / clusters | `/logs-review` |
| PHPCS / PHPStan | `/phpcs-phpstan-audit` |
| General code audit finding | `/code-audit` |
| Explain a module without a log | `/explain-code-with-file-reference` |

## Related skills

| Skill | Role |
|---|---|
| `/logs-review` | Audit many logs → then `/reproduce-step` for one error |
| `/explain-code-with-file-reference` | Deeper walkthrough of mapped class |
| `/phpcs-phpstan-audit` | Static analysis (not logs) |
