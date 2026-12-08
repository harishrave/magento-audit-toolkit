# Reproduction Guide — Common Finding Types

Quick-reference commands for reproducing the most common audit findings.

## Code quality findings

### ObjectManager direct usage
```bash
rg "ObjectManager::getInstance" app/code/ --glob "*.php" -n -C 2
```
**Confirm:** File exists, code is reachable (not in dead/deprecated method).

### Raw SQL queries
```bash
rg "\->query\(|\->rawQuery\(|fetchAll\(|fetchRow\(" app/code/ --glob "*.php" -n -C 3
```
**Confirm:** Variables are concatenated into SQL (not bound parameters).

### Missing dependency injection
```bash
rg "new \\\\" app/code/ --glob "*.php" -n | grep -v "Exception\|stdClass\|DateTime\|ArrayObject"
```
**Confirm:** Magento class instantiated without factory/DI.

### God classes
```bash
find app/code/ -name "*.php" -exec wc -l {} + | sort -rn | head -20
```
**Confirm:** File exceeds 500 lines with mixed responsibilities.

### Deprecated patterns
```bash
rg "Zend_" app/code/ --glob "*.php" -n -c
rg "AbstractModel.*->save\(\)" app/code/ --glob "*.php" -n
```

## Security findings

### Version disclosure
```bash
curl -sI https://SITE/magento_version
```
**Expected:** 404 or blocked. **Finding:** Returns version string.

### Missing security headers
```bash
curl -sI https://SITE/ | grep -iE "strict-transport|content-security|x-frame|x-content-type|referrer-policy|permissions-policy"
```
**Expected:** All present. **Finding:** Missing headers listed.

### CSP violations
```bash
curl -sI https://SITE/ | grep -i "content-security-policy"
```
**Finding:** Contains `unsafe-inline`, `unsafe-eval`, or `*` wildcards.

### Admin ACL missing
```bash
# Find admin controllers without _isAllowed
for f in $(find app/code -path "*/Controller/Adminhtml/*.php" -type f); do
    grep -L "_isAllowed" "$f" 2>/dev/null
done
```

### Unescaped template output
```bash
rg "echo \\\$" app/code/ --glob "*.phtml" -n
rg "getRawValue\|getUnescapedValue" app/code/ --glob "*.phtml" -n
```
**Confirm:** Output not wrapped in `escapeHtml()` or `escapeUrl()`.

## Performance findings

### N+1 queries (collection in loop)
```bash
rg "->load\(\)" app/code/ --glob "*.php" -n -C 5 | grep -B5 "foreach\|while\|for "
rg "getCollection\(\)" app/code/ --glob "*.php" -n -C 5 | grep -B5 "foreach\|while\|for "
```

### Around plugins on hot paths
```bash
rg "around" app/code/ --glob "di.xml" -n -i
```
**Confirm:** Plugin wraps a method in checkout/catalog/cart flow.

### Missing database indexes
```bash
# List custom table indexes
rg "<index " app/code/ --glob "db_schema.xml" -n -A 3
# Compare against common WHERE clauses in models
rg "->addFieldToFilter\(" app/code/ --glob "*.php" -n | awk -F"'" '{print $2}' | sort | uniq -c | sort -rn | head -20
```

### Heavy DOM
```bash
curl -s https://SITE/ | wc -c
curl -s https://SITE/ | grep -c "<"
```
**Finding:** HTML > 500KB or > 5000 DOM nodes.

## Configuration findings

### Debug headers in production
```bash
curl -sI https://SITE/ | grep -i "x-magento-cache-debug\|x-debug\|server-timing"
```

### Deploy mode
```bash
bin/magento deploy:mode:show
```
**Finding:** Shows `developer` or `default` on production.

### Indexer issues
```bash
bin/magento indexer:status
```
**Finding:** Any indexer shows `Reindex Required` or `Processing`.

### Missing whitelist
```bash
# Find db_schema.xml without matching whitelist
for f in $(find app/code -name "db_schema.xml"); do
    dir=$(dirname "$f")
    if [ ! -f "$dir/db_schema_whitelist.json" ]; then
        echo "MISSING whitelist: $dir"
    fi
done
```

## Frontend findings

### Missing alt attributes
```bash
rg '<img ' app/design/ --glob "*.phtml" -n | grep -v 'alt='
rg 'alt=""' app/design/ --glob "*.phtml" -n
```

### Placeholder content
```bash
rg -i "lorem ipsum|default welcome|placeholder|todo|fixme|test test" app/design/ --glob "*.phtml" -n
rg -i "lorem ipsum|default welcome|placeholder|todo|fixme" app/code/ --glob "*.phtml" -n
```

## PHPCS / PHPStan findings

### Reconfirm a PHPCS violation
```bash
vendor/bin/phpcs --standard=Magento2 path/to/File.php
vendor/bin/phpcs --standard=Magento2 --report=summary app/code/Vendor/Module
```
**Confirm:** Same sniff code + line still reported. Open the file and verify the rule matches.

### Reconfirm a PHPStan error
```bash
vendor/bin/phpstan analyse path/to/File.php --level=5
vendor/bin/phpstan analyse app/code/Vendor/Module -c phpstan.neon 2>/dev/null
```
**Confirm:** Same error text / file:line. Check whether the symbol exists or types are wrong.

### Check if PHPCS issue is auto-fixable
```bash
# Audit only — do not apply unless user asks
vendor/bin/phpcbf --standard=Magento2 --dry-run path/to/File.php 2>/dev/null || true
```

## Log findings

### Exception still present
```bash
rg -n "ExceptionClassOrMessage" var/log/exception.log | tail -20
rg -n -C 20 "ExceptionClassOrMessage" var/log/exception.log | tail -100
```

### System / payment / cron logs
```bash
rg -n -i "error|exception|failed" var/log/system.log | tail -50
rg -n -i "error|fail|decline|timeout" var/log/*payment*.log 2>/dev/null | tail -50
rg -n -i "error|exception|failed" var/log/*cron*.log 2>/dev/null | tail -50
```

### Map stack to code
```bash
rg "Vendor\\\\Module\\\\ClassName|Vendor/Module" app/code/ -n --glob "*.php" | head -20
ls -lt var/report 2>/dev/null | head -10
```

**Confirm:** Message frequency, timestamps, and that cited files exist. Redact secrets/PII.

## Verification tips

1. **Always check if code is reachable** — search for class usage in DI, layout, routes
2. **For URL-based checks** — test both HTTP and HTTPS, with and without `www`
3. **For cache-dependent issues** — test with `?_=nocache` or after `bin/magento cache:flush`
4. **For theme issues** — verify which store view / theme is active
5. **For PHPCS/PHPStan** — re-run the tool on the exact path; do not trust stale reports alone
6. **For logs** — prefer recent hits; note if logs rotated or are empty
7. **Save evidence** — copy CLI output, redacted log excerpts, note timestamps
