# Hyvä Compatibility Inventory — CSV Spec

Exact output contract for `/extension-review hyva`.

## Output path

```
audit-artifacts/extension-hyva-compatibility-inventory-YYYY-MM-DD.csv
```

## Columns (exact headers)

| Header | Content |
|---|---|
| Comment | Extension description |
| Extension Info | `Module_Name \| composer-package-or-app/code` |
| Extension Info Details | vendor: brief Details bullets only; app/code: Details + Configuration (real admin path or N/A) |
| Intended use | Business purpose; where it runs (admin / storefront / checkout) |
| Installed version | From lock / app composer / setup_version |
| Hyva Compatible | only: `Backend only` \| `Yes` \| `No` \| `Checkout only` |
| Hyva compatible version | Built-in note or compat package name(s), else `N/A` |
| Needs compatibility / has frontend templates | only: `Backend` \| `Already compatible` \| `No` \| `Checkout` |
| Required Action | Actionable next step (install compat, rewrite, replace, QA, keep, remove) |
| Aheadworks replacement | `Yes` \| `No` |
| Aheadworks replacement Extension | AW product name or blank |
| Aheadworks replacement Extension Notes | Gaps / Hyvä add-on / migration notes or blank |

## Enum pairing

| Hyva Compatible | Needs compatibility / has frontend templates |
|---|---|
| Backend only | Backend |
| Yes | Already compatible |
| Checkout only | Checkout |
| No | No (or Checkout if gap is checkout-only UI) |

**Yes** = Hyvä path exists (in-package assets OR published `*-hyva` / Hyvä Checkout package).  
**No** = FE impact, no reliable Hyvä path.

## CSV header line (copy exactly)

```csv
Comment,Extension Info,Extension Info Details,Intended use,Installed version,Hyva Compatible,Hyva compatible version,Needs compatibility / has frontend templates,Required Action,Aheadworks replacement,Aheadworks replacement Extension,Aheadworks replacement Extension Notes
```

## Example rows (illustrative — do not copy as facts)

```csv
Layered navigation / filters,Vendor_Shopby | vendor/module-shopby,"Details: PLP filters; storefront templates under view/frontend",Catalog filtering on storefront PLP,1.2.3,No,N/A,No,Rewrite templates for Hyvä or install vendor hyva compat if published,No,,
Order export (admin),Vendor_Export | vendor/module-export,"Details: Admin grid export; Configuration: Stores > Configuration > Vendor > Export",Admin order export,2.0.1,Backend only,N/A,Backend,Keep; QA after Hyvä theme cutover,No,,
One-step checkout UI,Vendor_Osc | app/code/Vendor/Osc,"Details: Custom checkout UI; Configuration: N/A",Checkout storefront,1.0.0 (setup_version),Checkout only,N/A,Checkout,Replace or rebuild against Hyvä Checkout; do not load on Luma global deps,No,,
```

## Aheadworks replacement rules

Mark Aheadworks replacement = **Yes** only for **strong like-for-like** product swaps (same core merchant job).

How to find AW replacements:
- Search Aheadworks Magento 2 catalog + Hyvä add-on list for that job
- Confirm strong feature overlap (not a similarly named different product)
- Prefer AW products with a published Hyvä / Hyvä Checkout add-on
- Partial overlap → keep **No**; note gap in Required Action
- Do not invent AW swaps for payments, carrier engines, Meta/ads sync, GTM/GA4, or feed exporters unless a clear AW product exists

**Quality:** exact enums; evidence-based versions; real config paths or N/A; actionable Required Action; AW Extension/Notes blank when No.

## Parent vs child summary (after CSV)

List:
- Metapackages that pull multiple modules
- Multi-module composer packages
- Required helper / bridge modules
- Shared libraries without their own storefront UI

Inventory CSV rows should be **modules** (children). Parents appear in the post-CSV summary unless the user asks to exclude named parents.

## Common Hyvä-readiness patterns (generic)

| Pattern | Typical Hyva Compatible | Required Action hint |
|---|---|---|
| Admin-only / API / cron module | Backend only | Keep; QA after cutover |
| In-package `hyva_*.xml` / hyva templates | Yes | Already compatible — smoke QA |
| Published `vendor/module-hyva` in lock or docs | Yes | Install/enable compat; QA |
| Megamenu / Luma RequireJS navigation | No | Rewrite or replace for Hyvä |
| Checkout UI / OSC on Luma | Checkout only or No | Hyvä Checkout path or replace |
| Payment gateway | Often Checkout only / Backend + checkout JS | Confirm Hyvä Checkout compat; load JS only on checkout |
| GTM / GA4 / ads pixels | Often Yes with QA or Backend/storefront JS | QA on Hyvä; rarely AW replace |
| Dead/disabled leftover module | Backend only or No | Remove if unused |
