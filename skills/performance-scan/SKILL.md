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

Focused performance audit for Magento storefronts.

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

Test at least: Homepage, PLP, PDP, Cart, Login.

```bash
curl -s https://SITE/page | wc -c
curl -sI https://SITE/page | grep -i content-length
# Browser: document.querySelectorAll('*').length
# Browser: document.scripts.length
```

| Metric | Good | Warning | Critical |
|---|---|---|---|
| HTML decoded | < 200 KB | 200–500 KB | > 500 KB |
| DOM nodes | < 1,500 | 1,500–5,000 | > 5,000 |
| Scripts | < 50 | 50–100 | > 100 |
| Load time | < 3s | 3–5s | > 5s |

### Step 2: JavaScript audit

```bash
rg "deps" app/design/ app/code/ --glob "requirejs-config.js" -n
```

| Module type loading globally | Should load on |
|---|---|
| Checkout modules | Cart / checkout only |
| Payment gateway JS | Checkout only |
| Quote / B2B modules | Quote / checkout only |
| Bundle product JS | Bundle PDP only |

Also check: minify on, basic JS merge **off** when HTTP/2 is in use (Adobe guidance).

### Step 3: CSS analysis

```bash
bin/magento config:show dev/css/use_css_critical_path 2>/dev/null
find pub/static -name "styles-m.min.css" -exec wc -c {} + 2>/dev/null | head -5
```

| CSS metric | Good | Bad |
|---|---|---|
| `styles-m.min.css` | < 300 KB | > 500 KB |
| Critical CSS enabled | Yes | No |
| Render-blocking sheets | 1–2 | > 3 |
| Inline CSS blocks | < 10 KB | > 50 KB |

### Step 4: Image optimization

```bash
# Browser checks:
# document.querySelectorAll('img:not([width]), img:not([height])').length
# document.querySelectorAll('img[loading="lazy"]').length
# document.querySelectorAll('img:not([alt]), img[alt=""]').length
```

| Check | Good |
|---|---|
| Images with width + height | > 90% |
| Meaningful alt text | > 90% |
| Lazy loading below the fold | Enabled |
| Image CDN / optimization | Present if high traffic |

### Step 5: Third-party scripts

Categorize every third-party script:

| Category | Action |
|---|---|
| Analytics | Consolidate; defer |
| Consent / CMP | Required; keep CSS out of HTML if possible |
| Payments | Load on checkout only |
| Ads / social pixels | Gate on consent; defer |
| Search / personalization | Confirm necessity |
| Email / chat widgets | Defer; check for errors |

### Step 6: Cache & FPC status

```bash
curl -sI https://SITE/ | grep -iE "x-magento-cache|x-varnish|via.*varnish|age:|cf-ray|x-cdn|x-fastly"
bin/magento cache:status 2>/dev/null
curl -sI --http2 https://SITE/ 2>&1 | head -1
```

### Step 7: Backend performance (if code available)

```bash
rg "around" app/code/ --glob "di.xml" -n -i
rg "->load\(\)|getCollection\(\)" app/code/ --glob "*.php" -n -C 3
rg "section" app/code/ --glob "sections.xml" -n
rg "<index " app/code/ --glob "db_schema.xml" -n
bin/magento indexer:status 2>/dev/null
```

### Step 8: Generate findings

```markdown
| Page / area | Metric | Value | Threshold | Severity | Recommendation |
```

```markdown
| Metric | Homepage | PLP | PDP |
|---|---|---|---|
| HTML (decoded) | | | |
| DOM nodes | | | |
| Scripts | | | |
| Load time | | | |
```

## Additional resources

- Thresholds: [references/performance-thresholds.md](references/performance-thresholds.md)


## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using:

[04-performance-scan.md](../../docs/google-doc-reports/04-performance-scan.md)

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.
Use issue cards, not dense technical tables.
Output under: **Google Doc — paste below**.
Do not invent findings.

