# Log Reproduce Guide

Quick commands for `/reproduce-step` (error logs only).

## Find the error

```bash
ls -lah var/log/
tail -n 200 var/log/exception.log
rg -n -i "exception|error|critical|failed" var/log/exception.log | tail -40
rg -n -i "error|exception|failed" var/log/system.log | tail -40
rg -n -i "error|fail|timeout" var/log/*payment*.log 2>/dev/null | tail -40
rg -n -i "error|exception|failed" var/log/*cron*.log 2>/dev/null | tail -40
ls -lt var/report | head -15
```

## Expand one fingerprint

```bash
rg -n -C 25 "ExceptionClassOrUniqueMessage" var/log/exception.log | tail -120
```

## Map to code

```bash
rg "Vendor\\\\Module\\\\ClassName|ClassName" app/code/ -n --glob "*.php" | head -30
rg "ClassName" vendor/ -n --glob "*.php" 2>/dev/null | head -20
```

## Common Magento log sources

| Log | Typical failures |
|---|---|
| `var/log/exception.log` | Uncaught exceptions, stack traces |
| `var/log/system.log` | Warnings, module errors |
| `var/log/debug.log` | Verbose debug (noisy in prod) |
| `var/log/*payment*.log` | Gateway declines / timeouts |
| `var/log/*cron*.log` | Cron job failures |
| `var/report/*` | Magento report dumps linked from exceptions |

## Reproduce playbook checklist

- [ ] Preconditions (user, cart, config, cron group)
- [ ] Numbered UI or CLI steps
- [ ] Exact place to observe the same log fingerprint
- [ ] Expected vs actual
- [ ] file:line from stack

## Safety

- Read-only — do not truncate logs
- Redact secrets and PII in write-ups
