# Magento Architecture Quick Reference

Use this to explain how Magento components connect.

## Request lifecycle

```
HTTP Request
  → index.php
    → Bootstrap::run()
      → App\Http::launch()
        → FrontController::dispatch()
          → Router matches URL → Controller
            → Controller::execute()
              → Business logic (Model/Service)
              → Result (Page / JSON / Redirect)
                → Layout::build() [if ResultPage]
                  → Block::toHtml()
                    → Template (.phtml) renders
```

## Module registration

Every module needs:
1. `registration.php` — registers with `ComponentRegistrar`
2. `etc/module.xml` — declares name, setup version, sequence (load order)

## Dependency injection (DI)

| File | Purpose |
|---|---|
| `etc/di.xml` | Global DI config (all areas) |
| `etc/frontend/di.xml` | Frontend-only DI |
| `etc/adminhtml/di.xml` | Admin-only DI |

**Types of DI configuration:**
- `<preference>` — replace interface with implementation
- `<type><plugin>` — intercept method calls (before/after/around)
- `<type><arguments>` — inject specific constructor arguments
- `<virtualType>` — create a named variant of an existing class

## Plugin execution order

```
before plugins (sortOrder ASC)
  → original method (or around plugin wrapper)
    → after plugins (sortOrder ASC)
```

**Around plugin wraps the entire call:**
```php
public function aroundMethodName($subject, callable $proceed, ...$args)
{
    // before logic
    $result = $proceed(...$args);  // calls original (or next plugin)
    // after logic
    return $result;
}
```

## Event/Observer system

1. Code dispatches: `$this->eventManager->dispatch('event_name', ['data' => $data])`
2. `events.xml` maps event to Observer class
3. Observer's `execute(Observer $observer)` runs

## Layout system

```
Page request
  → Layout XML files merged (by handle)
    → Containers define structure (header, content, sidebar)
      → Blocks assigned to containers
        → Each Block renders its template (.phtml)
          → HTML output assembled
```

**Key layout handles:**
- `default.xml` — every page
- `catalog_product_view.xml` — PDP
- `catalog_category_view.xml` — PLP
- `checkout_index_index.xml` — checkout
- `cms_index_index.xml` — homepage

## Admin UI components

```
Admin Grid/Form
  → ui_component XML defines structure
    → DataProvider supplies data (PHP class)
      → Collection or search criteria
        → DB query
  → JS renders Knockout/UI components
```

## Database layer

```
Service Contract (Interface)
  → Repository (implements interface)
    → SearchCriteria / FilterBuilder
      → Collection
        → ResourceModel
          → Database table
```

**Schema management:**
- `db_schema.xml` — table/column/index/constraint definitions (declarative)
- `db_schema_whitelist.json` — allows destructive operations
- `Setup/Patch/Data/*.php` — data migrations
- `Setup/Patch/Schema/*.php` — schema patches (rare, prefer db_schema.xml)

## Common file locations

| What | Where |
|---|---|
| Custom modules | `app/code/Vendor/Module/` |
| Theme overrides | `app/design/frontend/Vendor/theme/` |
| Composer packages | `vendor/vendor-name/module-name/` |
| Generated code | `generated/code/` (factories, proxies, interceptors) |
| Configuration | `app/etc/env.php`, `app/etc/config.php` |
| Logs | `var/log/` |
| Cache | `var/cache/`, `var/page_cache/` |
| Static assets | `pub/static/` |
| Media uploads | `pub/media/` |
