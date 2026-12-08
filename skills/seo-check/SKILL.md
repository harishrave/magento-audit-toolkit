---
name: seo-check
description: >-
  SEO health check for Magento 2 / Adobe Commerce storefronts. Checks H1 tags,
  meta descriptions, canonical URLs, structured data (JSON-LD), image alt attributes,
  sitemap quality, robots.txt rules, and crawl issues.
  Use when the user says /seo-check, asks for an SEO audit, SEO review,
  search optimization check, or wants to verify meta tags and structured data.
disable-model-invocation: true
---

# SEO Check — Magento Storefront

Focused SEO audit for Magento storefronts.

## How to run

```
/seo-check
/seo-check https://example.com
/seo-check sitemap-only
/seo-check structured-data
```

## SEO checklist

```
SEO Check Progress:
- [ ] Step 1: Head tags & meta
- [ ] Step 2: Heading structure (H1)
- [ ] Step 3: Image alt attributes
- [ ] Step 4: Structured data (JSON-LD)
- [ ] Step 5: Canonical URLs
- [ ] Step 6: Sitemap analysis
- [ ] Step 7: Robots.txt review
- [ ] Step 8: Crawl & URL issues
- [ ] Step 9: Generate findings
```

### Step 1: Head tags & meta

For homepage, PLP, PDP, and key CMS pages:

```bash
curl -s https://SITE/ | grep -oP '<title[^>]*>.*?</title>'
curl -s https://SITE/ | grep -oP 'name="description"[^>]*content="[^"]*"'
curl -s https://SITE/ | grep -oP 'name="robots"[^>]*content="[^"]*"'
curl -s https://SITE/ | grep -oP '<html[^>]*lang="[^"]*"'
curl -s https://SITE/ | grep -oP 'name="viewport"[^>]*content="[^"]*"'
```

Flag template-only meta descriptions that waste SERP snippet space.

### Step 2: Heading structure (H1)

```bash
curl -s https://SITE/ | grep -oiP '<h1[^>]*>.*?</h1>' | wc -l
curl -s https://SITE/ | grep -oiP '<h1[^>]*>.*?</h1>'
```

- Exactly **one H1** per indexable page
- H1 should match the page topic
- Zero or multiple H1s is a finding

### Step 3: Image alt attributes

```bash
rg '<img ' app/design/ --glob "*.phtml" -n | grep -cv 'alt='
rg 'alt=""' app/design/ --glob "*.phtml" -n | wc -l
# Browser: document.querySelectorAll('img:not([alt]), img[alt=""]').length
```

| Page type | Good alt rate | Finding if below |
|---|---|---|
| PLP / PDP | > 90% | Medium |
| Homepage | > 80% | High |
| Listing / collections | > 80% | Medium |

### Step 4: Structured data (JSON-LD)

```bash
curl -s https://SITE/product-page.html | grep -oP '<script type="application/ld\+json">.*?</script>'
```

| Page | Required schema | Optional |
|---|---|---|
| Homepage | `Organization` or `WebSite` | `SearchAction` |
| PDP | `Product` (name, sku, price, availability) | `aggregateRating`, `BreadcrumbList` |
| PLP | `BreadcrumbList` | `ItemList` |
| CMS | — | `Article`, `FAQPage` |

### Step 5: Canonical URLs

```bash
curl -s https://SITE/page | grep -oP 'rel="canonical"[^>]*href="[^"]*"'
curl -s "https://SITE/category.html?filter_param=value" | grep -oP 'rel="canonical"[^>]*href="[^"]*"'
```

Faceted / filtered URLs should canonicalize to the clean URL.

### Step 6: Sitemap analysis

```bash
curl -s https://SITE/sitemap.xml | head -50
curl -s https://SITE/sitemap.xml | grep -c '<loc>'
curl -sI https://SITE/sitemap.xml | grep -i content-length
curl -s https://SITE/sitemap.xml | grep -oP 'priority>[^<]*' | sort | uniq -c | sort -rn
curl -s https://SITE/sitemap.xml | grep -c 'alt=""'
```

| Check | Good | Bad |
|---|---|---|
| File size | < 10 MB, split if larger | Single huge file |
| Priority values | Varied (0.5–1.0) | All `1.0` |
| URL format | Clean rewritten URLs | `/catalog/product/view/id/123` |
| Image alts | Populated | All empty |
| changefreq | Realistic | All `daily` |

### Step 7: Robots.txt review

```bash
curl -s https://SITE/robots.txt
```

| Issue | Impact |
|---|---|
| Legacy Magento 1 rules (e.g. `/*.php$`) | Blocks valid URLs |
| Over-blocking (`/*&`) | Crawl budget waste |
| Aggressive `Crawl-delay` | Slows non-Google crawlers |
| Missing `Sitemap:` line | Slower discovery |
| Dead module paths | Cleanup needed |

### Step 8: Crawl & URL issues

```bash
curl -s https://SITE/ | grep -oP 'href="[^"]*\?[^"]*"' | head -20
curl -sI http://SITE/ | grep -i "location"
curl -sI https://www.SITE/ | grep -i "location"
```

Check internal links for unnecessary tracking parameters and soft-404s.

### Step 9: Generate findings

```markdown
| # | Title | Severity | Evidence | Recommendation |
```

Also document positives: correct canonicals, Product JSON-LD, HTTPS redirects, sitemap reference.


## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using:

[05-seo-check.md](../../docs/google-doc-reports/05-seo-check.md)

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.
Use issue cards, not dense technical tables.
Output under: **Google Doc — paste below**.
Do not invent findings.

