# Extension Review — Unified CSV Spec

Single audit report for `/extension-review`. One row per third-party or `app/code` module.

## Output path

```
audit-artifacts/extension-review-YYYY-MM-DD.csv
```

Create `audit-artifacts/` if needed. Exclude Magento core unless the user lists exceptions.

## Columns (exact headers — in this order)

| Header | Content |
|---|---|
| Module | `Vendor_Module` name |
| Package / path | composer package, or `app/code/Vendor/Module` |
| Vendor | Vendor / publisher |
| Version | From `composer.lock` / app `composer.json` / `setup_version` — or `Unable to verify` |
| Status | `enabled` \| `disabled` \| `Unable to verify` |
| Category | Custom / Navigation / Search / Payments / Analytics / Layered nav / B2B / CMS / Other |
| Comment | Short extension description |
| Extension Info Details | vendor: brief Details; app/code: Details + Configuration (real admin path or `N/A`) |
| Intended use | Business purpose; where it runs (admin / storefront / checkout) |
| Runs on | `admin` / `storefront` / `checkout` (combine with `;` if multiple) |
| Has frontend templates | `Yes` \| `No` \| `Unable to verify` |
| Core preference | `Yes` \| `No` |
| Around plugin | `Yes` \| `No` |
| Upgrade risk | `Low` \| `Medium` \| `High` |
| Severity | `Critical` \| `High` \| `Medium` \| `Low` \| `Info` \| `None` |
| Finding | Short issue title, or blank if clean |
| Evidence | file:line / CLI / path — required when Severity is not None |
| Recommendation | Actionable next step (also used as Hyvä Required Action) |
| Effort | `S` \| `M` \| `L` \| blank |
| Hyva Compatible | only: `Backend only` \| `Yes` \| `No` \| `Checkout only` |
| Hyva compatible version | Built-in note or compat package name(s), else `N/A` |
| Needs compatibility / has frontend templates | only: `Backend` \| `Already compatible` \| `No` \| `Checkout` |
| Aheadworks replacement | `Yes` \| `No` |
| Aheadworks replacement Extension | AW product name or blank |
| Aheadworks replacement Extension Notes | Gaps / Hyvä add-on / migration notes or blank |
| Notes | Extra detail (conflicts, dead code, parent package, etc.) |

## CSV header line (copy exactly)

```csv
Module,Package / path,Vendor,Version,Status,Category,Comment,Extension Info Details,Intended use,Runs on,Has frontend templates,Core preference,Around plugin,Upgrade risk,Severity,Finding,Evidence,Recommendation,Effort,Hyva Compatible,Hyva compatible version,Needs compatibility / has frontend templates,Aheadworks replacement,Aheadworks replacement Extension,Aheadworks replacement Extension Notes,Notes
```

## Hyvä enum pairing (mandatory)

| Hyva Compatible | Needs compatibility / has frontend templates |
|---|---|
| Backend only | Backend |
| Yes | Already compatible |
| Checkout only | Checkout |
| No | No (or Checkout if gap is checkout-only UI) |

**Yes** = Hyvä path exists (in-package assets OR published `*-hyva` / Hyvä Checkout package).  
**No** = FE impact, no reliable Hyvä path.

## Aheadworks rules

- **Yes** only for strong like-for-like product swaps (same core merchant job)
- Prefer AW products with published Hyvä / Hyvä Checkout add-on
- Partial overlap → **No**; note gap in Recommendation or Notes
- Do not invent AW swaps for payments, carriers, Meta/ads, GTM/GA4, or feed exporters unless a clear AW product exists
- When Aheadworks replacement = **No**: leave Extension and Notes columns **blank**

## Rules

- Evidence-based versions only — never invent
- One module per row (metapackage children as separate rows)
- Multiple findings → primary Finding + extra in Notes, or duplicate Module rows
- Always write this one CSV; chat summary only (counts + path + top risks)
