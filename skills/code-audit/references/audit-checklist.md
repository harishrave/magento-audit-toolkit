# Code Audit Checklist

Complete checklist for Magento 2 / PHP project audits.

## Environment

- [ ] Magento version current with latest security patches
- [ ] PHP version matches Magento system requirements
- [ ] Deploy mode is `production` on live site
- [ ] Composer dependencies have no known CVEs (`composer audit`)
- [ ] All indexers are valid (`bin/magento indexer:status`)
- [ ] All caches enabled in production
- [ ] Cron is running and not stale
- [ ] Redis/Valkey configured for sessions and cache
- [ ] OpenSearch/Elasticsearch configured and healthy
- [ ] `app/etc/env.php` has proper cache/session backends

## Code quality

- [ ] No `ObjectManager::getInstance()` in custom code
- [ ] No raw SQL queries — use repositories and collections
- [ ] Constructor dependency injection used consistently
- [ ] No `new ClassName()` for Magento classes (use factories)
- [ ] Plugin types appropriate (`before`/`after` preferred over `around`)
- [ ] No god classes (files > 500 lines)
- [ ] No god methods (methods > 50 lines)
- [ ] Proper use of service contracts (interfaces)
- [ ] `db_schema.xml` used instead of legacy install scripts
- [ ] `db_schema_whitelist.json` present for all schema files
- [ ] Data patches in `Setup/Patch/Data/` not `InstallData`
- [ ] PHPCS Magento2 standard passes
- [ ] PHPStan level 5+ passes on `app/code/`
- [ ] No `@` error suppression operator
- [ ] Proper exception handling (not empty catch blocks)

## Security

- [ ] Latest APSB security patches applied
- [ ] Admin URL is not `/admin`
- [ ] `magento_version` endpoint disabled/blocked
- [ ] Strong CSP headers (no `unsafe-inline`/`unsafe-eval`)
- [ ] HSTS header present
- [ ] `X-Frame-Options` header present
- [ ] `X-Content-Type-Options: nosniff` present
- [ ] No sensitive data in `app/etc/env.php` committed to git
- [ ] Admin controllers have `_isAllowed()` ACL check
- [ ] No `echo` without `escapeHtml()` in `.phtml` templates
- [ ] File permissions correct (no world-writable)
- [ ] Two-factor auth enabled for admin
- [ ] No debug/profiler headers in production (`x-magento-cache-debug`)

## Performance

- [ ] No `around` plugins on hot paths (checkout, catalog)
- [ ] No collection loading inside loops (N+1)
- [ ] Database indexes match query patterns
- [ ] Full page cache (FPC) working (verify with headers)
- [ ] Block caching configured properly
- [ ] No heavy observers on frequent events
- [ ] Static content deployed and versioned
- [ ] JS bundling / minification configured
- [ ] CSS minification enabled
- [ ] Image optimization in place
- [ ] Flat catalog evaluated (if large catalog)
- [ ] Async email sending enabled

## Extensions

- [ ] All extensions actively maintained (last update < 12 months)
- [ ] No extensions override core via `preference` unnecessarily
- [ ] Extension code passes PHPCS Magento2 standard
- [ ] No abandoned/EOL extensions
- [ ] License compatibility verified
- [ ] Extension conflicts checked (same events/plugins)

## Database

- [ ] Declarative schema (`db_schema.xml`) for all custom tables
- [ ] Proper foreign keys and indexes defined
- [ ] No oversized tables without archival strategy
- [ ] Log tables have rotation/cleanup
- [ ] `cron_schedule` table not bloated
- [ ] Quote cleanup configured
- [ ] Customer/order data compliant with privacy regulations

## Frontend

- [ ] Theme inherits cleanly (no copy-paste overrides)
- [ ] DOM size reasonable (< 3000 nodes ideal)
- [ ] All images have meaningful `alt` attributes
- [ ] Mobile responsive (viewport meta + breakpoints)
- [ ] No leftover placeholder content
- [ ] Third-party scripts audited and necessary
- [ ] Web accessibility basics (ARIA labels, focus management)
- [ ] Core Web Vitals within acceptable range
