---
name: extension-review
description: >-
  Review installed Magento 2 extensions and third-party modules for compatibility,
  maintenance status, conflicts, core overrides, and security. Checks composer packages,
  app/code vendors, di.xml preferences/plugins, and event observers.
  Use when the user says /extension-review, asks to review extensions, check module
  compatibility, audit third-party modules, or review composer dependencies.
disable-model-invocation: true
---

# Extension Review — Magento Modules & Dependencies

Audit installed extensions for compatibility, security, conflicts, and maintenance.

## How to run

```
/extension-review
/extension-review app/code/Vendor/Module
/extension-review composer-only
```

## Extension review checklist

```
Extension Review Progress:
- [ ] Step 1: Inventory all modules
- [ ] Step 2: Composer dependency audit
- [ ] Step 3: Check for core overrides
- [ ] Step 4: Plugin & observer analysis
- [ ] Step 5: Conflict detection
- [ ] Step 6: Maintenance & compatibility
- [ ] Step 7: Generate findings
```

### Step 1: Inventory all modules

```bash
bin/magento module:status --enabled 2>/dev/null | sort
bin/magento module:status --disabled 2>/dev/null | sort
ls -d app/code/*/* 2>/dev/null | sort
ls vendor/ | grep -v "magento\|composer\|autoload\|bin\|laminas\|symfony\|monolog\|php" | sort
```

Categorize each module:

| Category | Examples of purpose |
|---|---|
| Custom (in-house) | Store-specific business logic |
| Navigation / megamenu | Site navigation |
| Search | Catalog search / autocomplete |
| Payments | Payment gateways |
| Analytics / tags | Tracking and marketing pixels |
| Layered navigation | Filters / brand pages |
| B2B / quotes | Company accounts, quotations |
| CMS / content | Lookbooks, builders, widgets |

### Step 2: Composer dependency audit

```bash
composer audit 2>/dev/null
composer outdated --direct 2>/dev/null
composer outdated --direct 2>/dev/null | grep -i "abandoned"
stat -c "%y" composer.lock 2>/dev/null
```

| Status | Severity | Action |
|---|---|---|
| CVE found by `composer audit` | Critical / High | Patch immediately |
| Major version behind | High | Plan upgrade |
| Minor version behind | Medium | Schedule update |
| Abandoned package | High | Find replacement |

### Step 3: Check for core overrides

```bash
rg "<preference " app/code/ --glob "di.xml" -n
rg "<preference " vendor/ --glob "di.xml" -n | grep -v "vendor/magento"
find app/design -path "*/Magento_*" -name "*.phtml" 2>/dev/null | wc -l
```

Preferences and heavy core template overrides are high upgrade risk.

### Step 4: Plugin & observer analysis

```bash
rg "<plugin " app/code/ --glob "di.xml" -n
rg "type=\"around\"|around" app/code/ --glob "di.xml" -n -i
rg "<observer " app/code/ --glob "events.xml" -n
```

| Pattern | Risk |
|---|---|
| `around` plugin on checkout | High |
| `around` plugin on product load | High |
| Observer on `controller_action_predispatch` | Medium |
| Multiple modules on the same plugin point | High |

### Step 5: Conflict detection

```bash
rg "<type name=" app/code/ --glob "di.xml" -n | awk -F'"' '{print $2}' | sort | uniq -c | sort -rn | head -20
rg "event name=" app/code/ --glob "events.xml" -n | awk -F'"' '{print $2}' | sort | uniq -c | sort -rn | head -20
rg -i "captcha|recaptcha" app/code/ --glob "di.xml" -l
```

Check for stacked captcha modules, duplicate analytics, overlapping checkout customizations.

### Step 6: Maintenance & compatibility

| Check | Red flag |
|---|---|
| Last update | > 12 months ago |
| Magento compatibility | Not listed for current version |
| PHP compatibility | Doesn't support current PHP |
| Active support | No vendor response path |
| License | Unclear / incompatible |

### Step 7: Generate findings

```markdown
| Module | Vendor | Version | Purpose | Upgrade risk | Finding |
```

```markdown
| # | Title | Severity | Evidence | Recommendation | Effort |
```

## Common extension issues to watch for

| Issue | Severity |
|---|---|
| Megamenu / navigation HTML duplication | High |
| Dead / unused payment or marketing modules still loading | Medium |
| Checkout / payment JS on global pages | High |
| Overlapping analytics tags | Medium |
| Abandoned module paths still in robots.txt | Low |
| Legacy agency comments / leftover config | Low |
