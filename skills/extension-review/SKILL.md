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

Audit all installed extensions for compatibility, security, conflicts, and maintenance.
Based on real extension findings from Tilbar (20+ third-party modules) and
Bailey-Pottery (10+ observed modules).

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
# All enabled modules
bin/magento module:status --enabled 2>/dev/null | sort

# All disabled modules
bin/magento module:status --disabled 2>/dev/null | sort

# Custom modules in app/code
ls -d app/code/*/* 2>/dev/null | sort

# Third-party in vendor (non-Magento)
ls vendor/ | grep -v "magento\|composer\|autoload\|bin\|laminas\|symfony\|monolog\|php" | sort
```

**Categorize each module:**

| Category | Examples from Tilbar | Examples from Bailey-Pottery |
|---|---|---|
| Custom (in-house) | Betanet_Catalog, Betanet_Checkout, Betanet_Osc | Bailey_Pottery |
| Navigation | Ves_Megamenu + Betanet_VesMegaMenu | Ves_Megamenu / Ves_All |
| Search | Betanet_Bloomreach | MageWorx_SearchSuiteAutocomplete |
| Payments | PayPal_Braintree, CardknoxDevelopment_Cardknox | PayPal_Braintree, Ebizcharge |
| Analytics | WeltPixel_GA4 | Anowave_Ec / Anowave_Ec4 |
| Layered nav | Amasty_Shopby, Amasty_ShopbyBrand | — |
| B2B / Quotes | Cart2Quote_Quotation, Amasty_CompanyAccount | — |
| Other | MGS_Lookbook, Aheadworks_StoreCredit | Mageplaza, Shero |

### Step 2: Composer dependency audit

```bash
# Known CVEs in dependencies
composer audit 2>/dev/null

# Outdated direct dependencies
composer outdated --direct 2>/dev/null

# Check for abandoned packages
composer outdated --direct 2>/dev/null | grep -i "abandoned"

# Lock file age (freshness indicator)
stat -c "%y" composer.lock 2>/dev/null
```

| Status | Severity | Action |
|---|---|---|
| CVE found by `composer audit` | Critical/High | Patch immediately |
| Major version behind | High | Plan upgrade |
| Minor version behind | Medium | Schedule update |
| Abandoned package | High | Find replacement |

### Step 3: Check for core overrides

**Preferences (class replacements):**

```bash
# Find all preferences in di.xml
rg "<preference " app/code/ --glob "di.xml" -n
rg "<preference " vendor/ --glob "di.xml" -n | grep -v "vendor/magento"

# Count preferences per vendor
rg "<preference " app/code/ --glob "di.xml" -l | while read f; do
    vendor=$(echo "$f" | awk -F'/' '{print $3"/"$4}')
    count=$(grep -c "<preference " "$f")
    echo "$vendor: $count preferences"
done
```

**Core class overrides are risky** — they replace the original class entirely.
Every Magento upgrade can break them.

**Template overrides:**

```bash
# Theme overrides of Magento core templates
find app/design -path "*/Magento_*" -name "*.phtml" 2>/dev/null | wc -l

# List which core modules are overridden
find app/design -path "*/Magento_*" -name "*.phtml" 2>/dev/null | \
    awk -F'/' '{print $NF}' | sort -u
```

### Step 4: Plugin & observer analysis

```bash
# Count plugins per module
for f in $(find app/code -name "di.xml" -path "*/etc/*"); do
    vendor=$(echo "$f" | awk -F'/' '{print $3"/"$4}')
    plugins=$(grep -c "<plugin " "$f" 2>/dev/null || echo 0)
    if [ "$plugins" -gt 0 ]; then
        echo "$vendor: $plugins plugins"
    fi
done

# Around plugins (highest risk)
rg "type=\"around\"" app/code/ --glob "di.xml" -n
rg "around" app/code/ --glob "di.xml" -n -i | grep -i "type="

# Observer count per module
for f in $(find app/code -name "events.xml"); do
    vendor=$(echo "$f" | awk -F'/' '{print $3"/"$4}')
    observers=$(grep -c "<observer " "$f" 2>/dev/null || echo 0)
    if [ "$observers" -gt 0 ]; then
        echo "$vendor: $observers observers"
    fi
done
```

**Red flags:**

| Pattern | Risk | Example |
|---|---|---|
| `around` plugin on checkout | High | Breaks checkout flow on upgrade |
| `around` plugin on product load | High | Performance impact on every PDP |
| Observer on `controller_action_predispatch` | Medium | Runs on every request |
| Multiple modules same plugin point | High | Conflict / ordering issues |

### Step 5: Conflict detection

```bash
# Modules plugging into the same method
rg "<type name=" app/code/ --glob "di.xml" -n | \
    awk -F'"' '{print $2}' | sort | uniq -c | sort -rn | head -20
# Any type with count > 1 may have conflicts

# Same event, multiple observers
rg "event name=" app/code/ --glob "events.xml" -n | \
    awk -F'"' '{print $2}' | sort | uniq -c | sort -rn | head -20

# reCAPTCHA stacking check (seen in Tilbar)
rg "captcha\|recaptcha" app/code/ --glob "di.xml" -n -i -l
# Tilbar had Magento_ReCaptcha + Amasty_InvisibleCaptcha + Betanet_ReCaptcha
```

**Real example (Tilbar):** Three reCAPTCHA modules active (Magento core,
Amasty InvisibleCaptcha, Betanet custom). → Confirm not stacked on same forms.

### Step 6: Maintenance & compatibility

For each third-party module, check:

| Check | How | Red flag |
|---|---|---|
| Last update | Marketplace / GitHub releases | > 12 months ago |
| Magento compatibility | Marketplace listing or `composer.json` | Not listed for current version |
| PHP compatibility | `composer.json` require.php | Doesn't support current PHP |
| Active support | Vendor website / ticket system | No response in 30 days |
| License | `LICENSE` file or `composer.json` | Proprietary in open-source project |

### Step 7: Generate findings

**Extension inventory table:**

```markdown
| Module | Vendor | Version | Purpose | Upgrade risk | Finding |
|---|---|---|---|---|---|
| Ves_Megamenu | Landofcoder | X.X.X | Navigation | Medium | HTML bloat suspect |
```

**Extension findings table:**

```markdown
| # | Title | Severity | Evidence | Recommendation | Effort |
```

## Common extension issues (from real audits)

| Issue | Example | Severity |
|---|---|---|
| Megamenu HTML bloat | Ves_Megamenu duplicating content 16–32x | High |
| Dead extension code | Ebizcharge loaded but unused | Medium |
| Checkout JS on global pages | Betanet_Osc, Braintree on homepage | High |
| Overlapping analytics | WeltPixel_GA4 + GTM container | Medium |
| Abandoned module paths | `/amconf/` in robots for removed Amasty | Low |
| Legacy agency artifacts | Shero Commerce comments in robots.txt | Low |
