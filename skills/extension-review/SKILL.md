---
name: extension-review
description: >-
  Unified Magento 2 extension review: third-party and app/code inventory, conflicts,
  maintenance, security flags, and Hyvä Theme / Hyvä Checkout readiness in one CSV.
  Evidence from composer.lock, composer.json, app/code, Hyvä markers, and admin config.
  Use when the user says /extension-review, extension CSV report, Hyvä compatibility,
  Aheadworks replacement, or third-party module audit.
disable-model-invocation: true
---

# Extension Review — Unified CSV Audit

One skill, **one CSV result**. Reviews third-party and `app/code` Magento 2 extensions
for maintenance, conflicts, security flags, **and** Hyvä Theme / Hyvä Checkout readiness.

**Output (always):**

```
audit-artifacts/extension-review-YYYY-MM-DD.csv
```

**Exclude Magento core** unless the user lists specific core modules.  
**Never invent** versions, Hyvä compat claims, or Aheadworks replacements.  
No Google Doc template — CSV is the report.

## How to run

```
/extension-review
/extension-review exclude Parent_Package_Name
/extension-review app/code/Vendor/Module
```

`/extension-review hyva` is accepted as an alias of `/extension-review` (same CSV).

## CSV delivery (mandatory)

1. Create `audit-artifacts/` if missing  
2. Write **one** CSV with exact headers from [references/extension-audit-csv-spec.md](references/extension-audit-csv-spec.md)  
3. Chat: short summary only (row counts, Hyvä enum counts, AW Yes count, top risks, CSV path)  
4. Missing evidence → `Unable to verify` (or blank where allowed)

## Evidence sources

| Source | Use for |
|---|---|
| `composer.lock` | Installed versions (primary) |
| `composer.json` | Direct requires / suggests |
| `app/code/*/composer.json`, `etc/module.xml` | app/code + setup_version |
| `view/frontend`, `hyva_*.xml`, `templates/hyva`, `*hyva*` | FE + Hyvä markers |
| `etc/adminhtml/system.xml`, `menu.xml` | Admin Configuration path |
| Vendor docs / `composer suggest` / `*-hyva` packages | Published Hyvä compat |

```bash
test -f composer.lock && echo "lock: yes" || echo "lock: missing"
bin/magento module:status --enabled 2>/dev/null | sort
bin/magento module:status --disabled 2>/dev/null | sort
ls -d app/code/*/* 2>/dev/null | sort
rg -l "hyva|Hyva|HYVA" vendor app/code --glob "*.{xml,phtml,js,json,md}" 2>/dev/null | head -100
find vendor app/code -iname "*hyva*" 2>/dev/null | head -100
```

## Workflow (single pass)

```
Extension Review Progress:
- [ ] Step 1: Build module inventory
- [ ] Step 2: Versions + status
- [ ] Step 3: FE templates, preferences, around plugins, conflicts
- [ ] Step 4: Hyvä markers + compat packages + admin config paths
- [ ] Step 5: Severity / Finding / Recommendation
- [ ] Step 6: Aheadworks replacement columns
- [ ] Step 7: Write unified CSV
- [ ] Step 8: Chat summary
```

### Step 1: Build inventory

Include:
- Non-Magento Magento modules from `composer.lock`
- Every `app/code/Vendor/Module`
- Disabled modules still in codebase (Status = disabled)

Exclude:
- Magento core (unless user lists exceptions)
- Parent packages named with `exclude ...`

Map **parent vs child** (metapackages, multi-module packages, helpers, shared libs).  
CSV rows = **children**; parents go in chat summary / Notes.

### Step 2: Versions + status

```bash
composer show vendor/package 2>/dev/null
cat app/code/Vendor/Module/composer.json 2>/dev/null
rg "setup_version|schema_version" app/code/Vendor/Module/etc/module.xml -n
```

### Step 3: Conflicts / FE / risk flags

```bash
composer audit 2>/dev/null
composer outdated --direct 2>/dev/null
rg "<preference " path/to/module --glob "di.xml" -n
rg "type=\"around\"|<plugin " path/to/module --glob "di.xml" -n -i
rg "<observer " path/to/module --glob "events.xml" -n
find path/to/module -path "*/view/frontend/*" 2>/dev/null | head -30
```

Set: Has frontend templates, Core preference, Around plugin, Upgrade risk, Category, Runs on.

Watch for: stacked captcha, overlapping analytics, checkout JS on global pages,
dead payment modules, megamenu FE risk, abandoned packages.

### Step 4: Hyvä readiness

```bash
find path/to/module -iname "*hyva*" 2>/dev/null
rg -l "hyva_|hyva\.|Hyva\\\\" path/to/module --glob "*.{xml,phtml,js}" 2>/dev/null
rg '"[^"]*hyva[^"]*"' composer.lock composer.json 2>/dev/null | head -80
composer show 2>/dev/null | rg -i hyva
rg "section id=|tab id=|resource=" path/to/module/etc/adminhtml/system.xml -n
rg "<add |id=" path/to/module/etc/adminhtml/menu.xml -n
```

Fill:
- **Hyva Compatible:** `Backend only` | `Yes` | `No` | `Checkout only`
- **Needs compatibility / has frontend templates:** paired enum (see spec)
- **Hyva compatible version:** compat package name(s) or `N/A`
- **Extension Info Details:** Details + Configuration path or `N/A`

**Yes** = in-package Hyvä assets OR published `*-hyva` / Hyvä Checkout package (evidence).  
**No** = FE impact, no reliable Hyvä path.

### Step 5: Finding + recommendation

| Severity | When |
|---|---|
| Critical / High | Security, checkout risk, blocking Hyvä gap on critical storefront |
| Medium | Conflicts, around on hot paths, outdated, maintenance risk |
| Low / Info | Cleanup, dead paths, observation |
| None | No material issue |

**Recommendation** = actionable next step (install compat, rewrite, replace, QA, keep, remove).

### Step 6: Aheadworks replacement

Mark **Yes** only for **strong like-for-like** swaps (same core merchant job).

1. Search Aheadworks Magento 2 catalog + Hyvä add-on list  
2. Confirm strong feature overlap  
3. Prefer AW products with published Hyvä / Hyvä Checkout add-on  
4. Partial overlap → **No**; note gap in Recommendation/Notes  
5. Do not invent AW swaps for payments, carriers, Meta/ads, GTM/GA4, feed exporters  

When **No**: leave Aheadworks Extension + Notes **blank**.

### Step 7: Write CSV

Exact headers: [references/extension-audit-csv-spec.md](references/extension-audit-csv-spec.md)

### Step 8: Chat summary

```
Extension review CSV: audit-artifacts/extension-review-YYYY-MM-DD.csv
Rows: N
Severity: Critical X | High X | Medium X | Low X
Hyva Compatible: Backend only X | Yes X | No X | Checkout only X
Aheadworks replacement Yes: N
Top risks: …
Parent vs child packages: …
```

## Quality bar

- One CSV only — unified columns  
- Exact headers and Hyvä enum pairing  
- Evidence-based versions  
- Actionable Recommendation every material row  
- AW Extension/Notes blank when Aheadworks = No  

## Related skills

| Next | Skill |
|---|---|
| Log error from a module | `/reproduce-step` |
| Static analysis | `/phpcs-phpstan-audit` |
| Explain module | `/explain-code-with-file-reference` |
| Full client report | `/audit-report` |
