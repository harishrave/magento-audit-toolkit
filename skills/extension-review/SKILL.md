---
name: extension-review
description: >-
  Review Magento 2 third-party and app/code extensions for conflicts, maintenance,
  security, and Hyvä Theme / Hyvä Checkout readiness. Always delivers the audit
  report as CSV under audit-artifacts/. Builds inventory from composer.lock,
  composer.json, app/code, Hyvä markers, and admin config paths. Use when the user
  says /extension-review, extension CSV report, Hyvä compatibility inventory,
  Aheadworks replacement, or third-party module audit.
disable-model-invocation: true
---

# Extension Review — CSV Audit Report

Audit third-party and `app/code` Magento 2 extensions.

**Primary deliverable: CSV** (always). No Google Doc template.

| Mode | Trigger | CSV output |
|---|---|---|
| **General** (default) | `/extension-review` | `audit-artifacts/extension-audit-report-YYYY-MM-DD.csv` |
| **Hyvä inventory** | `/extension-review hyva` | `audit-artifacts/extension-hyva-compatibility-inventory-YYYY-MM-DD.csv` |

**Exclude Magento core** unless the user lists specific core modules.  
**Never invent** versions, Hyvä compat claims, or Aheadworks replacements.

## How to run

```
/extension-review
/extension-review hyva
/extension-review hyva exclude Parent_Package_Name
/extension-review app/code/Vendor/Module
/extension-review composer-only
```

## CSV delivery rules (mandatory)

1. Create `audit-artifacts/` if missing
2. Write the CSV file for the active mode (exact headers — see references)
3. In chat: short summary only (row counts, top risks, CSV path) — **do not** replace the CSV with markdown tables as the report
4. If evidence is missing for a field → `Unable to verify` (or blank where the column allows)

## Mandatory evidence sources

| Source | Use for |
|---|---|
| `composer.lock` | Installed package versions (primary) |
| `composer.json` | Direct requires / suggests |
| `app/code/*/composer.json`, `etc/module.xml` | app/code modules + setup_version |
| `view/frontend`, `hyva_*.xml`, `templates/hyva`, `*hyva*` | In-package Hyvä assets |
| `etc/adminhtml/system.xml`, `menu.xml` | Real admin Configuration paths |
| Vendor docs / `composer suggest` / `*-hyva` packages | Published Hyvä / Hyvä Checkout compat |

```bash
test -f composer.lock && echo "lock: yes" || echo "lock: missing"
bin/magento module:status --enabled 2>/dev/null | sort
ls -d app/code/*/* 2>/dev/null | sort
rg -l "hyva|Hyva|HYVA" vendor app/code --glob "*.{xml,phtml,js,json,md}" 2>/dev/null | head -100
find vendor app/code -iname "*hyva*" 2>/dev/null | head -100
```

---

## Mode A — General extension review → CSV

**Output:** `audit-artifacts/extension-audit-report-YYYY-MM-DD.csv`  
**Spec:** [references/extension-audit-csv-spec.md](references/extension-audit-csv-spec.md)

```
Progress:
- [ ] Inventory modules (composer + app/code; exclude Magento core)
- [ ] Resolve versions + enabled/disabled
- [ ] Composer audit / outdated / abandoned
- [ ] Core preferences, around plugins, observers, FE templates
- [ ] Conflicts / maintenance flags
- [ ] Write extension-audit-report CSV
- [ ] Chat summary (counts + CSV path + top findings)
```

### Checks

```bash
bin/magento module:status --enabled 2>/dev/null | sort
bin/magento module:status --disabled 2>/dev/null | sort
composer audit 2>/dev/null
composer outdated --direct 2>/dev/null
rg "<preference " app/code/ vendor/ --glob "di.xml" -n | grep -v "vendor/magento" | head -50
rg "type=\"around\"|<plugin " app/code/ --glob "di.xml" -n -i | head -50
rg "<observer " app/code/ --glob "events.xml" -n | head -50
find path/to/module -path "*/view/frontend/*" 2>/dev/null | head -20
```

Watch for: stacked captcha, overlapping analytics, checkout JS on global pages,
dead payment modules, megamenu FE risk, abandoned packages.

### Categories

Custom / Navigation / Search / Payments / Analytics / Layered nav / B2B / CMS / Other

### After CSV — chat summary

```
Extension audit CSV: audit-artifacts/extension-audit-report-YYYY-MM-DD.csv
Rows: N
Severity counts: Critical X | High X | Medium X | Low X
Top risks: …
Parent vs child packages: …
```

---

## Mode B — Hyvä Theme / Hyvä Checkout readiness → CSV

**Output:** `audit-artifacts/extension-hyva-compatibility-inventory-YYYY-MM-DD.csv`  
**Spec:** [references/hyva-csv-spec.md](references/hyva-csv-spec.md)

```
Hyvä Inventory Progress:
- [ ] Build module list (composer + app/code; exclude Magento core)
- [ ] Resolve versions from lock / app composer / setup_version
- [ ] Detect FE templates + Hyvä markers + compat packages
- [ ] Resolve admin Configuration paths (or N/A)
- [ ] Fill Hyvä enums + Required Action
- [ ] Apply Aheadworks replacement rules
- [ ] Write Hyvä CSV
- [ ] Summarize counts + parent/child packages
```

### Build list

Include non-Magento `composer.lock` modules + every `app/code/Vendor/Module`.  
Note disabled modules in Comment. Exclude user-named parents.  
Inventory **children** as rows; summarize parents after CSV.

### Versions (evidence only)

```bash
composer show vendor/package 2>/dev/null
cat app/code/Vendor/Module/composer.json 2>/dev/null
rg "setup_version|schema_version" app/code/Vendor/Module/etc/module.xml -n
```

### Frontend / Hyvä detection

```bash
find path/to/module -path "*/view/frontend/*" 2>/dev/null | head -50
find path/to/module -iname "*hyva*" 2>/dev/null
rg -l "hyva_|hyva\.|Hyva\\\\" path/to/module --glob "*.{xml,phtml,js}" 2>/dev/null
rg '"[^"]*hyva[^"]*"' composer.lock composer.json 2>/dev/null | head -80
composer show 2>/dev/null | rg -i hyva
```

**Yes** = in-package Hyvä assets OR published `*-hyva` / Hyvä Checkout package (evidence).  
**No** = FE impact, no reliable Hyvä path.

### Admin Configuration path

```bash
rg "section id=|tab id=|resource=" path/to/module/etc/adminhtml/system.xml -n
rg "<add |id=" path/to/module/etc/adminhtml/menu.xml -n
```

Real path or `N/A`.

### Enum pairing (mandatory)

| Hyva Compatible | Needs compatibility / has frontend templates |
|---|---|
| `Backend only` | `Backend` |
| `Yes` | `Already compatible` |
| `Checkout only` | `Checkout` |
| `No` | `No` (or `Checkout` if gap is checkout-only UI) |

### Aheadworks replacement rules

Mark **Aheadworks replacement = Yes** only for **strong like-for-like** product swaps.

1. Search Aheadworks Magento 2 catalog + Hyvä add-on list for that job  
2. Confirm strong feature overlap  
3. Prefer AW products with published Hyvä / Hyvä Checkout add-on  
4. Partial overlap → **No**; note gap in Required Action  
5. Do not invent AW swaps for payments, carriers, Meta/ads, GTM/GA4, or feed exporters unless a clear AW product exists  

When **No**: leave Aheadworks Extension and Notes **blank**.

### After Hyvä CSV — summary

1. Total rows; counts per `Hyva Compatible`; Aheadworks Yes count  
2. Parent vs child packages  
3. CSV path  

---

## Quality bar

- Always write CSV to `audit-artifacts/`
- Exact headers per mode spec
- Evidence-based versions only
- Actionable Recommendation / Required Action
- No invented Hyvä compat or AW swaps

## Related skills

| Next | Skill |
|---|---|
| Verify a row | `/reproduce-step` |
| Static analysis | `/phpcs-phpstan-audit` |
| Explain module | `/explain-code-with-file-reference` |
| Full client report | `/audit-report` |

## Additional resources

- General CSV: [references/extension-audit-csv-spec.md](references/extension-audit-csv-spec.md)
- Hyvä CSV: [references/hyva-csv-spec.md](references/hyva-csv-spec.md)
