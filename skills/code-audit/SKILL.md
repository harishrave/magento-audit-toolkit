---
name: code-audit
description: >-
  Run a Magento 2 / Adobe Commerce code audit on app/ (app/code, app/design,
  related app/etc). Findings only — ObjectManager, core preferences, around plugins,
  InstallSchema vs db_schema, raw SQL, deprecated APIs, N+1, checkout/catalog hot
  paths, template OM, CSRF/controllers, coding standards, inventory. Produces
  executive summary, health scores, finding cards for Google Docs, quick wins,
  and roadmap. Use when the user says /code-audit, asks for a Magento code audit,
  technical debt review, or app/code health check.
disable-model-invocation: true
---

# Code Audit — Magento 2 / Adobe Commerce (`app/`)

Run a Magento 2 / Adobe Commerce **code audit** on `app/` (`app/code`, `app/design`,
related `app/etc`). **Findings only — do not implement fixes.**

## How to run

```
/code-audit
/code-audit app/code/Vendor/Module
```

## Non-negotiable rules

| Rule | Action |
|---|---|
| Evidence required | Every finding needs **file:line** or **CLI output** |
| No evidence | Say **"Unable to verify"** |
| Never invent | Skip unavailable checks; note in appendix |
| Findings only | Do not implement fixes unless explicitly asked |
| Google Doc delivery | Simple finding **cards** in plain language — see Doc template |

## Scope (mandatory)

### 1) Code quality

- ObjectManager (`ObjectManager::getInstance()`, OM in non-factory code)
- Preferences on Magento core classes
- `around` plugins on hot paths
- `InstallSchema` / `UpgradeSchema` vs `db_schema.xml`
- Raw / string-built SQL
- Deprecated APIs (`Zend_*`, legacy save patterns, etc.)
- Large classes / god classes
- N+1 collection / `->load()` patterns

### 2) Performance / optimization

- Checkout / catalog hot paths
- Plugins on `Template` / `Action` (and similar request-wide types)
- `ini_set` memory (or similar) in request code
- ObjectManager in `.phtml`
- `createBlock` / `helper()` in templates

### 3) Security

- CSRF / HTTP method contracts on custom controllers
- SQL injection risk (concatenated SQL, unbound query vars)
- Core DB / checkout preferences
- Deploy mode (`bin/magento deploy:mode:show`)

### 4) Coding standards

- PHPCS Magento2 summary on `app/code` (if tool available)
- Flag major standard violations; deep PHPCS → `/phpcs-phpstan-audit`

### 5) Inventory

- Magento version
- Enabled modules in `app/code`
- Theme(s) under `app/design`
- ObjectManager / `->load()` occurrence counts (evidence via search)

## Audit workflow

```
Code Audit Progress:
- [ ] Step 1: Inventory
- [ ] Step 2: Code quality
- [ ] Step 3: Performance / optimization
- [ ] Step 4: Security
- [ ] Step 5: Coding standards
- [ ] Step 6: Deliver report (cards + roadmap)
```

### Step 1: Inventory

```bash
bin/magento --version 2>/dev/null
bin/magento deploy:mode:show 2>/dev/null
bin/magento module:status --enabled 2>/dev/null | rg "^[A-Za-z].+_" | rg -v "^Magento_" | sort
ls -d app/code/*/* 2>/dev/null | sort
ls -d app/design/frontend/*/* 2>/dev/null
# Counts
rg -c "ObjectManager::getInstance" app/code --glob "*.php" 2>/dev/null | awk -F: '{s+=$2} END {print s+0}'
rg -c "->load\(" app/code --glob "*.php" 2>/dev/null | awk -F: '{s+=$2} END {print s+0}'
```

Also note related `app/etc` (e.g. `config.php` enabled modules) when useful.

### Step 2: Code quality

```bash
rg "ObjectManager::getInstance" app/code --glob "*.php" -n
rg "<preference " app/code --glob "di.xml" -n
rg "type=\"around\"|around" app/code --glob "di.xml" -n -i
find app/code -name "InstallSchema.php" -o -name "UpgradeSchema.php" 2>/dev/null
rg "db_schema.xml" app/code -l
rg "->query\(|->rawQuery\(|fetchAll\(|fetchRow\(" app/code --glob "*.php" -n
rg "Zend_" app/code --glob "*.php" -n
find app/code -name "*.php" -exec wc -l {} + 2>/dev/null | sort -rn | head -25
rg "->load\(|getCollection\(" app/code --glob "*.php" -n -C 2
```

### Step 3: Performance / optimization

```bash
# Hot-path plugins (checkout / catalog / quote / interceptor targets)
rg "Magento\\\\Checkout|Magento\\\\Quote|Magento\\\\Catalog|Magento\\\\Framework\\\\View\\\\Element\\\\Template|Magento\\\\Framework\\\\App\\\\Action" app/code --glob "di.xml" -n
rg "ini_set\s*\(\s*['\"]memory_limit" app/code --glob "*.php" -n
rg "ObjectManager::getInstance|ObjectManagerInterface" app/design app/code --glob "*.phtml" -n
rg "createBlock\(|helper\(" app/design app/code --glob "*.phtml" -n
```

### Step 4: Security

```bash
# Custom controllers — HTTP methods / CSRF (FormKey / CsrfAware / HttpPost/Get interfaces)
rg "implements |extends .*Action|HttpPostActionInterface|HttpGetActionInterface|CsrfAwareActionInterface|validateForCsrf|_validateFormKey" app/code --glob "*Controller*.php" -n
rg "->query\(|->rawQuery\(" app/code --glob "*.php" -n -C 3
rg "<preference .*Magento\\\\(Checkout|Quote|Framework\\\\DB|Framework\\\\Model\\\\ResourceModel)" app/code --glob "di.xml" -n
bin/magento deploy:mode:show 2>/dev/null
```

### Step 5: Coding standards

```bash
vendor/bin/phpcs --standard=Magento2 --report=summary app/code 2>/dev/null
```

If PHPCS missing → **"Unable to verify — PHPCS not installed"**. For full static audit use `/phpcs-phpstan-audit`.

### Step 6: Deliver report

**Required deliverables:**

1. **Executive summary** with health scores (1–10)
2. **Critical / High / Medium** findings (simple + technical where needed)
3. **Code refs** (`file:line`) for top issues
4. **Quick wins** + **roadmap** (Immediate / Short / Medium)
5. **Google Docs–friendly finding cards** in **simple words** (not markdown tables, not jargon-heavy)

## Finding card format (required for Google Doc)

Use plain-language cards. Keep technical paths on one line only.

```
ISSUE
Name: [short plain title]
Priority: Must fix now | High | Medium | Low
Area: Code quality | Speed | Security | Standards
In simple words: [1–2 sentences anyone can understand]
What could go wrong for the business: [sales / trust / risk / downtime]
What we recommend: [clear next step]
Effort: Small | Medium | Large
Where we saw it (for the technical team): app/code/.../File.php:123
```

Duplicate one card per finding. Order: Must fix now → High → Medium.  
Chat may keep slightly more technical notes; the **Google Doc paste** must stay simple.

## Inventory block (in report)

```
INVENTORY
Magento version: …
Deploy mode: …
app/code modules (enabled / present): …
Theme(s): …
ObjectManager::getInstance hits (app/code): N
->load( hits (app/code): N
PHPCS summary: … or Unable to verify
```

## Health scores (1–10)

Score and justify briefly:

- Overall
- Code quality
- Performance
- Security
- Maintainability

## Roadmap

- **Immediate** (0–2 weeks)
- **Short** (1–2 months)
- **Medium** (3–6 months)

## Severity guide

| Level | Examples |
|---|---|
| Critical | Dev mode in prod; SQL injection risk; checkout-breaking core preference |
| High | OM abuse; around plugins on checkout/catalog; raw SQL; N+1 on hot paths |
| Medium | InstallSchema legacy; large classes; deprecated APIs; template helpers |
| Low | Style-only / cleanup (prefer `/phpcs-phpstan-audit` for bulk sniffs) |

## Link with `/explain-code-with-file-reference`

Use together:

| When | Action |
|---|---|
| After publishing a finding | Offer `/explain-code-with-file-reference <file:line or module>` so the team can understand the flow behind the evidence |
| User asks “what does this finding mean?” | Hand off to `/explain-code-with-file-reference` with the finding’s `file:line` — do not expand into a full redesign unless asked |
| Explaining first, auditing second | If the user already ran explain on a module, scope `/code-audit app/code/Vendor/Module` and reuse those file refs as evidence |

In each Critical/High finding card, when helpful, add:

`Explain next: /explain-code-with-file-reference <path:line>`

## Related skills

| Skill | When |
|---|---|
| `/explain-code-with-file-reference` | Trace / explain a finding’s `file:line` or module (paired skill) |
| `/phpcs-phpstan-audit` | Deep PHPCS + PHPStan |
| `/security-scan` | Headers / patch / broader security |
| `/performance-scan` | Storefront weight / CWV |
| `/reproduce-step` | Explain/reproduce a log error (not code findings) |
| `/audit-report` | Full multi-category client report |
| `/quick-wins` | Effort-S extract |

## Additional resources

- Checklist: [references/audit-checklist.md](references/audit-checklist.md)
- Internal markdown template: [references/report-template.md](references/report-template.md)
- Google Doc cards: [docs/google-doc-reports/02-code-audit.md](../../docs/google-doc-reports/02-code-audit.md)

## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using
[02-code-audit.md](../../docs/google-doc-reports/02-code-audit.md).

Use **simple finding cards**, not markdown tables or heavy jargon.
Write for non-technical readers; keep paths under “Where we saw it”.
Output under: **Google Doc — paste below**.
Do not invent findings.
