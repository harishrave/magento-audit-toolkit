---
name: phpcs-phpstan-audit
description: >-
  Run PHPCS (Magento2 coding standard) and PHPStan static analysis as an audit
  on Magento 2 / Adobe Commerce custom code. Produces summary metrics, top violation
  patterns, severity-ranked findings, and a remediation priority list.
  Use when the user says /phpcs-phpstan-audit, asks for PHPCS audit, PHPStan audit,
  coding standard review, static analysis audit, or Magento2 sniff report.
disable-model-invocation: true
---

# PHPCS & PHPStan Audit

Static analysis audit of Magento custom code. Findings only — do not auto-fix
unless the user explicitly asks.

## How to run

```
/phpcs-phpstan-audit
/phpcs-phpstan-audit app/code
/phpcs-phpstan-audit app/code/Vendor/Module
/phpcs-phpstan-audit phpcs-only
/phpcs-phpstan-audit phpstan-only
```

Default scope: `app/code/` (all custom modules). Narrow to one module when asked.

## Audit checklist

```
PHPCS / PHPStan Audit Progress:
- [ ] Step 1: Prerequisites
- [ ] Step 2: PHPCS Magento2
- [ ] Step 3: PHPStan
- [ ] Step 4: Group & rank findings
- [ ] Step 5: Write audit summary
```

### Step 1: Prerequisites

```bash
vendor/bin/phpcs --version 2>/dev/null
composer show magento/magento-coding-standard 2>/dev/null
vendor/bin/phpstan --version 2>/dev/null
composer show phpstan/phpstan 2>/dev/null
ls phpstan.neon phpstan.neon.dist 2>/dev/null
```

If tools are missing, report **"Unable to verify — tool not installed"** and
document what to install. Do not invent violation counts.

Default standard: **Magento2**. Use **PSR12** only when the project explicitly requires it.

### Step 2: PHPCS Magento2

```bash
SCOPE="${SCOPE:-app/code}"

# Summary first
vendor/bin/phpcs --standard=Magento2 --report=summary "$SCOPE" 2>/dev/null

# Full report (or module-level if too large)
vendor/bin/phpcs --standard=Magento2 --report=full "$SCOPE" 2>/dev/null | head -500

# Source / sniff counts when available
vendor/bin/phpcs --standard=Magento2 --report=source "$SCOPE" 2>/dev/null
```

Capture:
- Error count
- Warning count
- Top sniff codes (e.g. `Generic.Files.LineLength`, Magento ObjectManager sniff)
- Worst modules / files by violation density

**Do not run `phpcbf` during audit** unless the user asks to auto-fix.

### Step 3: PHPStan

```bash
SCOPE="${SCOPE:-app/code}"

if [ -f phpstan.neon ] || [ -f phpstan.neon.dist ]; then
  vendor/bin/phpstan analyse "$SCOPE" -c phpstan.neon 2>/dev/null \
    || vendor/bin/phpstan analyse "$SCOPE" -c phpstan.neon.dist 2>/dev/null
else
  vendor/bin/phpstan analyse "$SCOPE" --level=5 2>/dev/null
fi
```

Capture:
- Level used
- Error count
- Common error types (undefined method, wrong type, unreachable, etc.)
- Modules / files with the most errors

If PHPStan config excludes `app/code`, note that and analyse only included paths.

### Step 4: Group & rank findings

| Severity | When |
|---|---|
| Critical | PHPStan errors that indicate runtime fatals / type crashes in checkout, payment, order |
| High | PHPCS Magento security / ObjectManager / escaping sniffs; many PHPStan errors in hot paths |
| Medium | PHPCS Magento2 style + architecture sniffs; PHPStan noise in non-critical modules |
| Low | Line length, docblock, naming cleanup |

Group by:
1. Tool (PHPCS vs PHPStan)
2. Module / vendor
3. Sniff or error pattern

### Step 5: Write audit summary

```markdown
# PHPCS & PHPStan Audit — [Project / Scope]

**Date:** YYYY-MM-DD
**Scope:** app/code/...
**Tools:** PHPCS Magento2 | PHPStan level X

## Summary

| Tool | Metric | Value |
|---|---|---|
| PHPCS | Errors | N |
| PHPCS | Warnings | N |
| PHPStan | Level | X |
| PHPStan | Errors | N |

## Top PHPCS patterns

| # | Sniff / pattern | Count | Severity | Example file |
|---|---|---|---|---|
| 1 | | | | |

## Top PHPStan patterns

| # | Error type | Count | Severity | Example file |
|---|---|---|---|---|
| 1 | | | | |

## Module breakdown

| Module | PHPCS E/W | PHPStan errors | Priority |
|---|---|---|---|
| Vendor_Module | | | |

## Recommendations

1. Fix Critical / High first (security, ObjectManager, escaping, runtime types)
2. Run phpcbf only for safe auto-fixable sniffs after review
3. Raise PHPStan level gradually after clearing current errors
4. Re-verify with `/reproduce-step` on the top findings

## Unable to verify

- [tool / path / reason]
```

## Scope tips

| Scope | Command intent |
|---|---|
| All custom code | `/phpcs-phpstan-audit` |
| One module | `/phpcs-phpstan-audit app/code/Vendor/Module` |
| Theme PHP (rare) | Include path only if PHP classes exist under design |
| Vendor third-party | Out of scope unless user asks — note separately |

## Related skills

| Next step | Skill |
|---|---|
| Reproduce a violation | `/reproduce-step` |
| Explain the file | `/explain-code-with-file-reference` |
| Include in full report | `/audit-report` |
| Broader code review | `/code-audit` |


## Google Doc output

After completing this skill, also produce a **Google Doc paste-ready** report using:

[08-phpcs-phpstan-audit.md](../../docs/google-doc-reports/08-phpcs-phpstan-audit.md)

Fill every section with evidence-backed findings. Leave unused rows blank or delete them.
Output the filled body in chat under a heading: **Google Doc — paste below**.
Do not invent findings.

