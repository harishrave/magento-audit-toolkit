---
name: performance-scan
description: >-
  Performance-focused scan of a Magento 2 / Adobe Commerce project. Measures
  DOM size, HTML weight, JS/CSS payload, script count, third-party tag overhead,
  RequireJS dependencies, CSS critical path, FPC status, and Core Web Vitals indicators.
  Use when the user says /performance-scan, asks for a performance audit, page speed
  review, frontend weight analysis, or Core Web Vitals check.
disable-model-invocation: true
---

# Performance Scan — Magento & PHP

Focused performance audit. Measures the metrics that matter most for
Magento storefronts based on patterns from real Magento audit engagements.

## How to run

```
/performance-scan
/performance-scan https://example.com
/performance-scan homepage
/performance-scan all-pages
```

## Performance checklist

```
Performance Scan Progress:
- [ ] Step 1: Page weight & DOM size
- [ ] Step 2: JavaScript audit
- [ ] Step 3: CSS analysis
- [ ] Step 4: Image optimization
- [ ] Step 5: Third-party scripts
- [ ] Step 6: Cache & FPC status
- [ ] Step 7: Backend performance (if code available)
- [ ] Step 8: Generate findings
```

### Step 1: Page weight & DOM size

**Test these pages** (minimum):

| Page | URL pattern |
|---|---|
| Homepage | `/` |
| Category/PLP | `/category-name.html` |
| Product/PDP | `/product-name.html` |
| Collections | `/all-collections` or `/collections` |
| Cart | `/checkout/cart/` |
| Login | `/customer/account/login/` |

**For each page, measure:**

```bash
# HTML size (decoded)
curl -s https://SITE/page | wc -c

# HTML size (compressed, on the wire)
curl -sI https://SITE/page | grep -i content-length

# DOM node count (via browser)
# document.querySelectorAll('*').length

# Script count
# document.scripts.length
```

**Thresholds from real audits:**

| Metric | Good | Warning | Critical | Sample A | Sample B |
|---|---|---|---|---|---|
| HTML decoded | < 200 KB | 200–500 KB | > 500 KB | **1.19 MB** (home) | **496 KB** (home) |
| DOM nodes | < 1,500 | 1,500–5,000 | > 5,000 | **8,696** (home) | **10,831** (collections) |
| Scripts | < 50 | 50–100 | > 100 | **248** (home) | **170** (category) |
| Load time | < 3s | 3–5s | > 5s | **3.3s** (home) | **5.4s** (collections) |

### Step 2: JavaScript audit

```bash
# If codebase available — count RequireJS deps in default.xml
rg "deps" app/design/ --glob "requirejs-config.js" -n
rg "deps" app/code/ --glob "requirejs-config.js" -n

# Check if checkout JS loads on non-checkout pages (common issue)
# In browser console on homepage:
# performance.getEntriesByType('resource').filter(r => r.name.includes('Checkout')).length
# Should be 0 on homepage/PLP/PDP

# JS bundling status
# Look for bundle_*.js files or requirejs-min-resolver.min.js
```

**Real example (Sample B):** ~3.3 MB decoded JS across 140–170 scripts on every page.
Checkout, payment, and quotation modules loaded on the homepage. → High finding.

**Real example (Sample A):** 248 scripts on homepage. → High finding.

**Common JS offenders:**

| Module loading globally | Should load on |
|---|---|
| `Magento_Checkout/*` | Cart/checkout only |
| `PayPal_Braintree/*` | Checkout only |
| `Cart2Quote_Quotation/*` | Quote/checkout only |
| `Vendor_OneStepCheckout/*` (one-step checkout) | Checkout only |
| `Magento_Bundle/*` | Bundle PDP only |

### Step 3: CSS analysis

```bash
# If URL available — check CSS files
# In browser: performance.getEntriesByType('resource').filter(r => r.name.includes('.css'))

# Check if critical CSS is enabled
bin/magento config:show dev/css/use_css_critical_path 2>/dev/null

# CSS file sizes (from theme)
find pub/static -name "styles-m.min.css" -exec wc -c {} + 2>/dev/null | head -5
find pub/static -name "styles-l.min.css" -exec wc -c {} + 2>/dev/null | head -5
```

**Real example (Sample B):** `styles-m.min.css` was **1.16 MB decoded** and render-blocking
(`media="all"`). No CSS critical path enabled. → High finding.

| CSS metric | Good | Bad |
|---|---|---|
| `styles-m.min.css` | < 300 KB | > 500 KB |
| Critical CSS enabled | Yes | No |
| Render-blocking sheets | 1–2 | > 3 |
| Inline CSS blocks | < 10 KB | > 50 KB |

**Real example (Sample B):** OneTrust injected 131 KB of inline CSS. → Medium finding.

### Step 4: Image optimization

```bash
# Check for missing width/height (causes CLS)
# In browser:
# document.querySelectorAll('img:not([width])').length
# document.querySelectorAll('img:not([height])').length

# Check for lazy loading
# document.querySelectorAll('img[loading="lazy"]').length

# Check for image CDN / optimization
curl -s https://SITE/ | grep -oP 'src="[^"]*"' | head -20
# Look for SpeedSize, Cloudinary, Fastly IO, etc.

# Count images without alt
# document.querySelectorAll('img:not([alt]), img[alt=""]').length
```

**Real examples:**
- **Sample B (external URL audit):** 199/229 homepage images missing width/height → Medium
- **Sample A (external URL audit):** 81 images with no alt on homepage → High

### Step 5: Third-party scripts

Identify and categorize all third-party scripts:

| Category | Common scripts | Action |
|---|---|---|
| Analytics | GTM, GA4, WeltPixel_GA4 | Consolidate; defer |
| Consent | OneTrust, CookieYes | Required; optimize CSS |
| Payments | Braintree, Cardknox, Affirm | Load on checkout only |
| Social | Clarity, Metricool, Bing UET, Facebook | Gate on consent; defer |
| Search | Bloomreach | Evaluate necessity |
| Email | Constant Contact, Listrak | Defer; check for errors |
| Other | Grin SDK, reCAPTCHA | Load where needed only |

**Real example (Sample A):** Clarity, GTM, GA, Bing, Facebook, Metricool,
CookieYes, Constant Contact, Braintree, reCAPTCHA, Network Solutions seal
— all loaded on every page. → Medium finding.

### Step 6: Cache & FPC status

```bash
# Check FPC headers
curl -sI https://SITE/ | grep -i "x-magento-cache"

# Check cache status
bin/magento cache:status 2>/dev/null

# Check Varnish
curl -sI https://SITE/ | grep -i "x-varnish\|via.*varnish\|age:"

# Check CDN
curl -sI https://SITE/ | grep -i "cf-ray\|x-cdn\|x-cache\|x-fastly"

# HTTP/2 or HTTP/3
curl -sI --http2 https://SITE/ 2>&1 | head -1
```

**Key rule:** With HTTP/2, do NOT enable basic JS merging or default bundling
(Adobe's official guidance).

### Step 7: Backend performance (if code available)

```bash
# Around plugins on hot paths
rg "around" app/code/ --glob "di.xml" -n -i

# Collection loading in loops
rg "->load\(\)" app/code/ --glob "*.php" -n -C 3 | grep -B3 "foreach\|while\|for "

# Customer data sections (should be minimal)
rg "section" app/code/ --glob "sections.xml" -n
# 22 sections in Sample B was flagged as Medium

# Missing database indexes
rg "<index " app/code/ --glob "db_schema.xml" -n

# Indexer status
bin/magento indexer:status 2>/dev/null
```

### Step 8: Generate findings

**Performance findings table format:**

```markdown
| Page / area | Metric | Value | Threshold | Severity | Recommendation |
```

**Output a summary like:**

```markdown
### Performance summary

| Metric | Homepage | PLP | PDP | Collections |
|---|---|---|---|---|
| HTML (decoded) | X KB | X KB | X KB | X KB |
| DOM nodes | X | X | X | X |
| Scripts | X | X | X | X |
| CSS (decoded) | X KB | X KB | X KB | X KB |
| Load time | X s | X s | X s | X s |
| Images (no alt) | X/Y | X/Y | X/Y | X/Y |
| Images (no size) | X/Y | X/Y | X/Y | X/Y |
```

## Additional resources

- Performance thresholds: [references/performance-thresholds.md](references/performance-thresholds.md)
