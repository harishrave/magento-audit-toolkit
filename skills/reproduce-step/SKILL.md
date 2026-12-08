---
name: reproduce-step
description: >-
  Reproduce and verify audit findings step by step in a Magento 2 / PHP project.
  Takes an audit finding (issue title, severity, or description) and walks through
  locating the evidence, reproducing the problem, confirming it exists, and documenting
  reproduction steps with file references and screenshots.
  Use when the user says /reproduce-step, asks to reproduce an issue, verify a finding,
  confirm a bug, or validate an audit result.
disable-model-invocation: true
---

# Reproduce Step — Verify Audit Findings

Reproduce and confirm audit findings with evidence. Each reproduction produces
a **step-by-step proof** that can be shared with the team or client.

## How to run

```
/reproduce-step <finding title or description>
```

**Examples:**

```
/reproduce-step ObjectManager direct usage in OrderExport module
/reproduce-step CSP allows unsafe-inline
/reproduce-step PHPCS Magento2 errors in app/code/Vendor/Module
/reproduce-step PHPStan undefined method in Checkout
/reproduce-step exception.log payment gateway timeout
/reproduce-step system.log cron indexer failure
```

If no finding is specified, the agent will ask what to reproduce.

## Reproduction workflow

```
Reproduce Progress:
- [ ] Step 1: Understand the finding
- [ ] Step 2: Locate evidence in code
- [ ] Step 3: Reproduce / confirm the issue
- [ ] Step 4: Document with proof
- [ ] Step 5: Assess impact
```

### Step 1: Understand the finding

Identify from the finding description:

| Field | Question |
|---|---|
| **What** | What is the issue? (e.g., "ObjectManager used directly") |
| **Where** | Category / module / file if known |
| **Why it matters** | Security risk? Performance? Maintainability? |
| **Expected state** | What should the code look like instead? |

### Step 2: Locate evidence in code

Use targeted searches based on finding type:

**Code quality issues:**
```bash
# ObjectManager direct usage
rg "ObjectManager::getInstance" app/code/ --glob "*.php" -n

# Hardcoded SQL
rg "->query\(" app/code/ --glob "*.php" -n
rg "->rawQuery\(" app/code/ --glob "*.php" -n

# Missing DI (direct instantiation)
rg "new \\\\" app/code/ --glob "*.php" -n | grep -v "Exception\|stdClass\|DateTime"

# Deprecated patterns
rg "Zend_" app/code/ --glob "*.php" -n
```

**Security issues:**
```bash
# XSS — unescaped output in templates
rg "echo \\\$" app/code/ --glob "*.phtml" -n
rg "getRawValue\|getUnescaped" app/code/ --glob "*.phtml" -n

# Admin without ACL
rg "_isAllowed" app/code/ --glob "*.php" -n -l
# Compare against admin controller list

# Sensitive data in logs
rg "->debug\(|->info\(" app/code/ --glob "*.php" -n | head -20

# Version disclosure
curl -sI https://SITE_URL/magento_version 2>/dev/null
```

**Performance issues:**
```bash
# Collection in loops
rg "getCollection\(\)|->load\(\)" app/code/ --glob "*.php" -n -C 3

# Around plugins
rg "<type name=" app/code/ --glob "di.xml" -n
rg "around" app/code/ --glob "di.xml" -n -i

# Missing indexes
rg "<index " app/code/ --glob "db_schema.xml" -n
```

**Configuration issues:**
```bash
# Check deploy mode
bin/magento deploy:mode:show 2>/dev/null

# Check env.php for sensitive config
cat app/etc/env.php | grep -E "key|password|host" 2>/dev/null

# Check indexer status
bin/magento indexer:status 2>/dev/null
```

**Frontend issues:**
```bash
# Check response headers
curl -sI https://SITE_URL/ | grep -iE "strict-transport|content-security|x-frame|x-content-type"

# DOM size (from source)
curl -s https://SITE_URL/ | wc -c

# Missing alt attributes
rg 'alt=""' app/design/ --glob "*.phtml" -n
rg '<img ' app/design/ --glob "*.phtml" -n | grep -v 'alt='
```

**PHPCS / PHPStan findings:**
```bash
# Re-run PHPCS on the cited file or module
vendor/bin/phpcs --standard=Magento2 path/to/File.php
vendor/bin/phpcs --standard=Magento2 --report=summary app/code/Vendor/Module

# Re-run PHPStan on the cited path
vendor/bin/phpstan analyse path/to/File.php --level=5
vendor/bin/phpstan analyse app/code/Vendor/Module -c phpstan.neon 2>/dev/null

# Confirm sniff / error still present
vendor/bin/phpcs --standard=Magento2 path/to/File.php | rg "SniffName|line "
```

**Log findings (exception / system / payment / cron):**
```bash
# Confirm the message still appears
rg -n "EXCEPTION_MESSAGE_OR_CLASS" var/log/exception.log | tail -20
rg -n "ERROR_FINGERPRINT" var/log/system.log | tail -20

# Show surrounding context for one occurrence
rg -n -C 15 "EXCEPTION_MESSAGE_OR_CLASS" var/log/exception.log | tail -80

# Map stack frame to code
rg "ClassName" app/code/ -n --glob "*.php" | head -20

# Related Magento report dump (if report ID mentioned)
ls -lt var/report 2>/dev/null | head -10
```

### Step 3: Reproduce / confirm the issue

**For code issues:**
1. Open the file at the exact line
2. Read surrounding context (5–10 lines before/after)
3. Confirm the pattern matches the finding
4. Check if it's actually used (not dead code)

**For PHPCS / PHPStan findings:**
1. Re-run the tool on the exact file/module from the finding
2. Confirm the sniff code or PHPStan error is still reported
3. Open the cited file:line and verify the rule matches the code
4. Note if auto-fixable (`phpcbf`) vs requires manual change

**For log findings:**
1. Confirm the fingerprint still exists in the log (or note it rotated away)
2. Capture timestamp + count of recent occurrences
3. Map stack frames to `app/code` / module files that exist
4. Identify likely trigger path (checkout, cron, admin, API)
5. Do not paste secrets / PII into the reproduction write-up

**For runtime issues:**
1. Check if the site/feature is accessible
2. Use browser tools or curl to verify
3. Take a screenshot or capture output
4. Compare against expected behavior

**For configuration issues:**
1. Run the relevant CLI command
2. Compare output against expected values
3. Document the gap

### Step 4: Document with proof

**Required output format for each reproduced finding:**

```markdown
## Reproduced: [Finding Title]

**Severity:** Critical | High | Medium | Low
**Status:** ✅ Confirmed | ❌ Not reproducible | ⚠️ Partially confirmed

### Evidence

**File:** `app/code/Vendor/Module/Model/Example.php`
**Line:** 142

```php
// The problematic code
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
$product = $objectManager->create(\Magento\Catalog\Model\Product::class);
```

### Steps to reproduce

1. Open `app/code/Vendor/Module/Model/Example.php`
2. Go to line 142
3. See direct ObjectManager usage instead of constructor injection
4. This method is called from `ExampleController.php:58`

### Impact

- Breaks testability — cannot mock in unit tests
- Violates Magento coding standard (PHPCS will flag)
- Makes dependency chain invisible

### Fix recommendation

Replace with constructor injection:

```php
public function __construct(
    \Magento\Catalog\Api\ProductRepositoryInterface $productRepository
) {
    $this->productRepository = $productRepository;
}
```

**Effort:** S (< 1 hour per occurrence)
```

### Step 5: Assess impact

After reproduction, classify the confirmed finding:

| Status | Meaning | Action |
|---|---|---|
| ✅ Confirmed | Issue exists as described | Include in report with full evidence |
| ⚠️ Partial | Issue exists but different severity/scope | Update finding with actual evidence |
| ❌ Not found | Cannot reproduce | Mark as "Unable to verify" with what was checked |
| 🔄 Changed | Code was already fixed | Mark as resolved with evidence |

## Batch reproduction

To reproduce multiple findings at once:

```
/reproduce-step all critical findings
/reproduce-step security findings from last audit
```

The agent will process findings one by one, tracking progress:

```
Batch Reproduce Progress:
- [x] Finding 1: CSP unsafe-inline — ✅ Confirmed
- [x] Finding 2: Version disclosure — ✅ Confirmed
- [ ] Finding 3: Missing HSTS — ⏳ In progress
- [ ] Finding 4: ObjectManager usage — Pending
```

## Reproduction example formats

**URL / header finding:**
```bash
curl -s https://SITE/magento_version
curl -sI https://SITE/ | grep -iE "strict-transport|content-security|x-magento-cache-debug"
```

**Browser / DOM finding:**
```javascript
document.querySelectorAll('img:not([alt]), img[alt=""]').length
document.querySelectorAll('h1').length
```

**Code finding:**
```bash
rg "ObjectManager::getInstance" app/code/ --glob "*.php" -n -C 2
```

**PHPCS finding:**
```bash
vendor/bin/phpcs --standard=Magento2 app/code/Vendor/Module/Model/Example.php
# Confirm sniff + line, then open the file at that line
```

**PHPStan finding:**
```bash
vendor/bin/phpstan analyse app/code/Vendor/Module/Model/Example.php --level=5
# Confirm error text, then open the cited file:line
```

**Log finding:**
```bash
rg -n -C 20 "UniqueExceptionMessage" var/log/exception.log | tail -100
rg "Vendor\\\\Module\\\\Model\\\\Example" app/code/ -n
```

Document each result as Confirmed / Partial / Not found with the exact evidence.

## Related skills

| After reproducing | Use |
|---|---|
| Need to fix the issue | `/code-audit` for context, then implement |
| Static analysis source finding | `/phpcs-phpstan-audit` |
| Log source finding | `/logs-review` |
| Need to understand the code | `/explain-code-with-file-reference` |
| Ready to compile report | `/audit-report` |
| Want quick wins only | `/quick-wins` |

## Tips

- Always check if the code is actually **executed** (not dead code)
- For frontend issues, test both cached and uncached pages
- For security headers, test the actual production URL, not local
- For PHPCS/PHPStan, re-run the tool — do not trust a stale report alone
- For logs, prefer recent occurrences; note if the file was rotated
- When a finding says "Unable to verify", try alternative evidence sources
- Save reproduction evidence (CLI output, redacted log excerpts) for the report


## Google Doc output

After completing this skill, also produce a **Google Doc paste-ready** report using:

[11-reproduce-step.md](../../docs/google-doc-reports/11-reproduce-step.md)

Fill every section with evidence-backed findings. Leave unused rows blank or delete them.
Output the filled body in chat under a heading: **Google Doc — paste below**.
Do not invent findings.

