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

Focused SEO audit based on patterns from real Magento project audits.
Checks the issues that most commonly hurt organic traffic.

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

For each key page (homepage, PLP, PDP, CMS), check:

```bash
# Title tag
curl -s https://SITE/ | grep -oP '<title[^>]*>.*?</title>'

# Meta description
curl -s https://SITE/ | grep -oP 'name="description"[^>]*content="[^"]*"'

# Meta robots
curl -s https://SITE/ | grep -oP 'name="robots"[^>]*content="[^"]*"'

# Lang attribute
curl -s https://SITE/ | grep -oP '<html[^>]*lang="[^"]*"'

# Viewport
curl -s https://SITE/ | grep -oP 'name="viewport"[^>]*content="[^"]*"'
```

**Real example (Tilbar):** PDP meta description was template-based:
"Shop Grand Taj Mahal Pearl Beige 48x48 Stone Look Matte Porcelain Tile at Tilebar.com"
→ Medium finding (wastes SERP snippet opportunity).

### Step 2: Heading structure (H1)

```bash
# Count H1 tags
curl -s https://SITE/ | grep -oiP '<h1[^>]*>.*?</h1>' | wc -l

# Show H1 content
curl -s https://SITE/ | grep -oiP '<h1[^>]*>.*?</h1>'
```

**Rules:**
- Every indexable page should have exactly **one H1**
- H1 should match the page topic
- Zero H1 or multiple H1 is a finding

**Real example (Tilbar):** Homepage and ceramic landing had **no H1** at all.
Collections page had 2 H1s including an empty one. → Medium finding.

**Real example (Bailey-Pottery):** Not checked in external audit
(H1 presence was not explicitly flagged).

### Step 3: Image alt attributes

```bash
# Count images without alt (from code)
rg '<img ' app/design/ --glob "*.phtml" -n | grep -cv 'alt='
rg 'alt=""' app/design/ --glob "*.phtml" -n | wc -l

# From live page (browser):
# document.querySelectorAll('img:not([alt]), img[alt=""]').length
# document.querySelectorAll('img').length
```

**Real examples:**
- **Bailey-Pottery:** 81/229 homepage images had empty/missing alt → High
- **Tilbar:** 369/508 collection images had empty alt → Medium

| Page type | Good alt rate | Finding if below |
|---|---|---|
| PLP/PDP | > 90% | Medium |
| Homepage | > 80% | High (high-traffic page) |
| Collections | > 80% | Medium |

### Step 4: Structured data (JSON-LD)

```bash
# Extract JSON-LD
curl -s https://SITE/product-page.html | grep -oP '<script type="application/ld\+json">.*?</script>'
```

**Check for these schema types:**

| Page | Required schema | Optional |
|---|---|---|
| Homepage | `Organization` or `WebSite` | `SearchAction` |
| PDP | `Product` (name, sku, price, availability) | `aggregateRating`, `BreadcrumbList` |
| PLP | `BreadcrumbList` | `ItemList` |
| CMS | — | `Article`, `FAQPage` |

**Real example (Tilbar):** PDP had proper `Product` JSON-LD (name, sku, price, availability)
and `BreadcrumbList`. But `aggregateRating` was missing despite TurnTo reviews being
configured. → Medium opportunity.

**Real example (Bailey-Pottery):** PDP had `Product` and `BreadcrumbList` JSON-LD
with og tags and price. → Info (positive finding).

### Step 5: Canonical URLs

```bash
# Check canonical
curl -s https://SITE/page | grep -oP 'rel="canonical"[^>]*href="[^"]*"'

# Check faceted URLs
curl -s "https://SITE/category.html?filter_param=value" | grep -oP 'rel="canonical"[^>]*href="[^"]*"'
# Canonical should point to clean URL, not filtered version
```

**Real example (Tilbar):** Faceted URL `?filter_collection=2244` correctly
pointed canonical at `/all-collections`. → Positive finding.

### Step 6: Sitemap analysis

```bash
# Download and analyze sitemap
curl -s https://SITE/sitemap.xml | head -50

# Count URLs
curl -s https://SITE/sitemap.xml | grep -c '<loc>'

# Check file size
curl -sI https://SITE/sitemap.xml | grep -i content-length

# Check for unrealistic priority values
curl -s https://SITE/sitemap.xml | grep -oP 'priority>[^<]*' | sort | uniq -c | sort -rn

# Check for empty image alts in sitemap
curl -s https://SITE/sitemap.xml | grep -c 'alt=""'
```

**Real example (Bailey-Pottery):** Single 4.5 MB sitemap with 5,564 URLs.
4,813 URLs had `priority=1.0`. 4,799 had empty `alt=""` in image entries.
Non-rewritten catalog URLs included. → Multiple Medium findings.

**Sitemap rules:**

| Check | Good | Bad |
|---|---|---|
| File size | < 10 MB, split if larger | Single huge file |
| Priority values | Varied (0.5–1.0) | All `1.0` |
| URL format | Clean, rewritten URLs | `/catalog/product/view/id/123` |
| Image alts | Populated | All empty |
| changefreq | Realistic | All `daily` |

### Step 7: Robots.txt review

```bash
curl -s https://SITE/robots.txt
```

**Check for:**

| Issue | Example | Impact |
|---|---|---|
| Legacy rules | `/*.php$` from Magento 1 era | Blocks valid URLs |
| Over-blocking | `/*&` blocks all parameterized URLs | Crawl budget waste |
| Aggressive crawl-delay | `Crawl-delay: 30` | Slows non-Google crawlers |
| Missing sitemap | No `Sitemap:` line | Slower discovery |
| Dead module paths | `/amconf/` for removed Amasty | Cleanup needed |

**Real example (Bailey-Pottery):** Legacy Magento 1 robots.txt with
Shero Commerce comment, `Disallow: /*.php$`, `/amconf/` path. → Medium.

**Real example (Tilbar):** `Crawl-delay: 30` and `Disallow: /*&` for all
user agents. → Medium.

### Step 8: Crawl & URL issues

```bash
# Check for internal links with tracking parameters
curl -s https://SITE/ | grep -oP 'href="[^"]*\?[^"]*"' | head -20

# Check common 404 patterns
for path in /electric-kilns.html /test /old-category; do
    code=$(curl -sI "https://SITE$path" -o /dev/null -w "%{http_code}")
    echo "$path → $code"
done

# Check HTTPS redirects
curl -sI http://SITE/ | grep -i "location"

# Check www vs non-www
curl -sI https://www.SITE/ | grep -i "location"
curl -sI https://SITE/ | grep -i "location"
```

**Real example (Tilbar):** Internal menu links included tracking parameters
like `?navmts&navdtts&navdtts&navdtts`. → Low finding (creates crawl waste).

### Step 9: Generate findings

```markdown
| # | Title | Severity | Evidence | Recommendation |
```

**What's working (always document positives):**
- Canonical URLs present and correct
- JSON-LD Product schema on PDPs
- HTTPS redirects working
- robots.txt has sitemap reference
