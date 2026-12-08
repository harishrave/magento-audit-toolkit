# Extension Audit Report — CSV Spec

Primary deliverable for `/extension-review` (general mode).

## Output path

```
audit-artifacts/extension-audit-report-YYYY-MM-DD.csv
```

Create `audit-artifacts/` if needed. One row per third-party or `app/code` module.
Exclude Magento core unless the user lists exceptions.

## Columns (exact headers)

| Header | Content |
|---|---|
| Module | `Vendor_Module` name |
| Package / path | composer package name, or `app/code/Vendor/Module` |
| Vendor | Vendor / publisher |
| Version | From `composer.lock` / app `composer.json` / `setup_version` — or `Unable to verify` |
| Status | `enabled` \| `disabled` \| `Unable to verify` |
| Category | Custom / Navigation / Search / Payments / Analytics / Layered nav / B2B / CMS / Other |
| Purpose | Short business purpose |
| Runs on | `admin` / `storefront` / `checkout` (combine with `;` if multiple) |
| Has frontend templates | `Yes` \| `No` \| `Unable to verify` |
| Core preference | `Yes` \| `No` — preference on Magento core (evidence in Notes if Yes) |
| Around plugin | `Yes` \| `No` — around plugin present |
| Upgrade risk | `Low` \| `Medium` \| `High` |
| Severity | `Critical` \| `High` \| `Medium` \| `Low` \| `Info` \| `None` |
| Finding | Short issue title, or blank if clean |
| Evidence | file:line, CLI, or path — required when Severity is not None/Info-only |
| Recommendation | Actionable next step |
| Effort | `S` \| `M` \| `L` \| blank |
| Notes | Extra detail (conflicts, dead code, captcha stack, etc.) |

## CSV header line (copy exactly)

```csv
Module,Package / path,Vendor,Version,Status,Category,Purpose,Runs on,Has frontend templates,Core preference,Around plugin,Upgrade risk,Severity,Finding,Evidence,Recommendation,Effort,Notes
```

## Rules

- Evidence-based versions only — never invent
- One module per row (children of metapackages as separate rows)
- If a module has multiple findings, either one row with primary finding + Notes, or duplicate Module rows with different Finding/Severity
- Always write the CSV file; also print a short chat summary (counts + top risks)
- Magento core modules excluded unless user lists them

## Example rows (illustrative)

```csv
Vendor_Shopby,vendor/module-shopby,Vendor,1.2.3,enabled,Layered nav,PLP filters,storefront,Yes,No,Yes,High,High,Around plugin on catalog layer,app/code-or-vendor/.../di.xml:42,Review around plugin; test PLP after upgrade,M,
Vendor_Export,vendor/module-export,Vendor,2.0.1,enabled,Other,Admin order export,admin,No,No,No,Low,None,,,Keep; QA after major upgrades,S,Backend only
```
