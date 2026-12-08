---
name: extension-review
description: >-
  Review Magento 2 third-party and app/code extensions for conflicts, maintenance,
  security, and Hyvä Theme / Hyvä Checkout readiness. Builds evidence-backed inventory
  from composer.lock, composer.json, app/code, view/frontend Hyvä markers, and admin
  config paths. Outputs CSV extension-hyva-compatibility inventory and findings.
  Use when the user says /extension-review, Hyvä compatibility, extension inventory,
  Aheadworks replacement, composer module audit, or third-party module review.
disable-model-invocation: true
---

# Extension Review — Magento Modules & Hyvä Readiness

Audit third-party and `app/code` Magento 2 extensions. Two modes:

| Mode | Trigger | Output |
|---|---|---|
| **General** | `/extension-review` | Findings table (conflicts, overrides, maintenance) |
| **Hyvä inventory** | `/extension-review hyva` or Hyvä readiness ask | CSV + summary counts |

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

## Mandatory evidence sources

Use only what exists — mark **"Unable to verify"** when missing:

| Source | Use for |
|---|---|
| `composer.lock` | Installed package versions (primary) |
| `composer.json` | Direct requires / suggests |
| `app/code/*/composer.json`, `etc/module.xml` | app/code modules + setup_version |
| `view/frontend`, `hyva_*.xml`, `templates/hyva`, `*hyva*` | In-package Hyvä assets |
| `etc/adminhtml/system.xml`, `menu.xml` | Real admin Configuration paths |
| Vendor docs / `composer suggest` / `*-hyva` packages | Published Hyvä / Hyvä Checkout compat |

```bash
# Inventory helpers
test -f composer.lock && echo "lock: yes" || echo "lock: missing"
bin/magento module:status --enabled 2>/dev/null | sort
ls -d app/code/*/* 2>/dev/null | sort
rg -l "hyva|Hyva|HYVA" vendor app/code --glob "*.{xml,phtml,js,json,md}" 2>/dev/null | head -100
find vendor app/code -iname "*hyva*" 2>/dev/null | head -100
```

---

## Mode A — General extension review

```
Progress:
- [ ] Inventory modules
- [ ] Composer audit
- [ ] Core overrides
- [ ] Plugins / observers
- [ ] Conflicts
- [ ] Maintenance
- [ ] Findings
```

### Inventory & categorize

```bash
bin/magento module:status --enabled 2>/dev/null | sort
bin/magento module:status --disabled 2>/dev/null | sort
ls vendor/ | grep -v "magento\|composer\|autoload\|bin\|laminas\|symfony\|monolog\|php" | sort
```

| Category | Typical FE / Hyvä impact |
|---|---|
| Custom (in-house) | High if storefront templates |
| Navigation / megamenu | High — often Luma HTML/RequireJS |
| Search / autocomplete | Medium–High storefront |
| Payments | Checkout FE + often Backend APIs |
| Analytics / tags | Storefront JS; often keep + QA |
| Layered nav / brand | High PLP templates |
| B2B / quotes | Admin + storefront / checkout |
| CMS / lookbook / widgets | High storefront |

### Composer / overrides / conflicts

```bash
composer audit 2>/dev/null
composer outdated --direct 2>/dev/null
rg "<preference " app/code/ vendor/ --glob "di.xml" -n | grep -v "vendor/magento" | head -50
rg "type=\"around\"|<plugin " app/code/ --glob "di.xml" -n -i | head -50
rg "<observer " app/code/ --glob "events.xml" -n | head -50
```

Watch for: stacked captcha, overlapping analytics, checkout JS on global pages,
dead payment modules still enabled, megamenu HTML bloat, abandoned packages.

### Findings format

```markdown
| Module | Vendor | Version | Purpose | Upgrade risk | Finding |
| # | Title | Severity | Evidence | Recommendation | Effort |
```

---

## Mode B — Hyvä Theme / Hyvä Checkout readiness inventory

Assess **all third-party and app/code** extensions for Hyvä Theme / Hyvä Checkout readiness.

### Progress

```
Hyvä Inventory Progress:
- [ ] Build module list (composer + app/code; exclude Magento core)
- [ ] Resolve versions from lock / app composer / setup_version
- [ ] Detect FE templates + Hyvä markers + compat packages
- [ ] Resolve admin Configuration paths (or N/A)
- [ ] Fill Hyvä enums + Required Action
- [ ] Apply Aheadworks replacement rules
- [ ] Write CSV
- [ ] Summarize counts + parent/child packages
```

### Step 1: Build the inventory list

Include:
- Non-Magento packages from `composer.lock` that register Magento modules
- Every `app/code/Vendor/Module`
- Disabled third-party modules if still in codebase (note disabled in Comment)

Exclude:
- `Magento_*` / `PayPal_Braintree` only if they are Magento-metapackage core — follow user list if they want core exceptions
- Parent packages the user names with `exclude ...`

Map **parent products vs child modules**: metapackages, multi-module packages, required helpers, shared libs. Inventory **children** as rows; summarize parents after CSV.

### Step 2: Versions (evidence only)

```bash
# Package version from lock
composer show vendor/package 2>/dev/null
# Or parse composer.lock "name" / "version"

# app/code
cat app/code/Vendor/Module/composer.json 2>/dev/null
rg "setup_version|schema_version" app/code/Vendor/Module/etc/module.xml -n
```

If version cannot be proven → `Unable to verify` in Installed version (do not guess).

### Step 3: Frontend / Hyvä detection

```bash
# Storefront templates / layout for a module
find path/to/module -path "*/view/frontend/*" 2>/dev/null | head -50

# Hyvä markers (in-package)
find path/to/module -iname "*hyva*" 2>/dev/null
rg -l "hyva_|hyva\.|Hyva\\\\" path/to/module --glob "*.{xml,phtml,js}" 2>/dev/null

# Published compat packages in project
rg '"[^"]*hyva[^"]*"' composer.lock composer.json 2>/dev/null | head -80
composer show 2>/dev/null | rg -i hyva
```

**Yes** = Hyvä path exists: in-package Hyvä assets **OR** a published `*-hyva` / Hyvä Checkout compat package present or documented for this product.  
**No** = Frontend impact and no reliable Hyvä path.  
Do not claim Yes from marketing copy alone without package/docs evidence.

### Step 4: Admin Configuration path

```bash
rg "section id=|tab id=|resource=" path/to/module/etc/adminhtml/system.xml -n
rg "<add |id=" path/to/module/etc/adminhtml/menu.xml -n
```

Use a **real** admin path style string when known (e.g. `Stores > Configuration > Vendor > Feature`). If none → `N/A`.

### Step 5: Fill CSV enums

**Output file:**

```
audit-artifacts/extension-hyva-compatibility-inventory-YYYY-MM-DD.csv
```

Create `audit-artifacts/` if needed. Use **exact headers** (see [references/hyva-csv-spec.md](references/hyva-csv-spec.md)).

#### Enum pairing (mandatory)

| Hyva Compatible | Needs compatibility / has frontend templates |
|---|---|
| `Backend only` | `Backend` |
| `Yes` | `Already compatible` |
| `Checkout only` | `Checkout` |
| `No` | `No` (or `Checkout` if the gap is checkout-only UI) |

Definitions:
- **Backend only** — admin/API/cron only; no storefront FE templates that block Hyvä
- **Yes** — Hyvä path exists (in-package assets OR published `*-hyva` / Hyvä Checkout package)
- **Checkout only** — impact limited to checkout; Hyvä Checkout path may differ from Theme
- **No** — FE impact, no reliable Hyvä path

#### Required Action (actionable)

Examples: install compat package `vendor/module-hyva`; rewrite storefront templates; replace with X; QA on Hyvä storefront; keep (backend only); remove unused module.

### Step 6: Aheadworks replacement rules

Mark **Aheadworks replacement = Yes** only for **strong like-for-like** product swaps (same core merchant job).

How to find AW replacements:
1. Search Aheadworks Magento 2 catalog + Hyvä add-on list for that job
2. Confirm strong feature overlap (not a similarly named different product)
3. Prefer AW products with a published Hyvä / Hyvä Checkout add-on
4. Partial overlap → keep **No**; note gap in Required Action
5. Do not invent AW swaps for payments, carrier engines, Meta/ads sync, GTM/GA4, or feed exporters unless a clear AW product exists

When **No**: leave **Aheadworks replacement Extension** and **Notes** blank.

### Step 7: After CSV — summary (required)

1. **Counts:** total rows; counts per `Hyva Compatible` enum; Aheadworks replacement Yes count  
2. **Parent vs child:** list metapackages / multi-module packages / helpers / shared libs and which child rows they own  
3. Exclude any parents the user named  
4. Optional findings: dead modules, FE-heavy blockers for Hyvä migration, stacked analytics/captcha

---

## Quality bar

- Exact CSV enums and headers
- Evidence-based versions only
- Real admin config paths or `N/A`
- Actionable Required Action every row
- AW Extension / Notes blank when Aheadworks replacement = No
- No invented Hyvä compat or AW swaps

## Related skills

| Next | Skill |
|---|---|
| Verify a row | `/reproduce-step` |
| Static analysis on a module | `/phpcs-phpstan-audit` |
| Explain module code | `/explain-code-with-file-reference` |
| Client report | `/audit-report` |

## Additional resources

- CSV columns, enums, examples: [references/hyva-csv-spec.md](references/hyva-csv-spec.md)


## Google Doc output

After completing this skill, also produce a **Google Doc paste-ready** report using:

[06-extension-review.md](../../docs/google-doc-reports/06-extension-review.md)

Fill every section with evidence-backed findings. Leave unused rows blank or delete them.
Output the filled body in chat under a heading: **Google Doc — paste below**.
Do not invent findings.

