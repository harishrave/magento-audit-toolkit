---
name: frontend-review
description: >-
  Frontend and theme review for Magento 2 / Adobe Commerce storefronts. Checks
  theme architecture (Luma/Blank/Hyvä), DOM size, accessibility (WCAG), viewport
  configuration, responsive design, RequireJS stack, Knockout bindings, template
  overrides, and UI/UX issues.
  Use when the user says /frontend-review, asks for a frontend audit, theme review,
  accessibility check, or UX analysis.
disable-model-invocation: true
---

# Frontend Review — Theme, Accessibility & UX

Review Magento frontend: theme architecture, accessibility, responsive design,
DOM complexity, and UX issues.

## How to run

```
/frontend-review
/frontend-review https://example.com
/frontend-review accessibility
/frontend-review theme-only
```

## Frontend checklist

```
Frontend Review Progress:
- [ ] Step 1: Theme architecture
- [ ] Step 2: DOM & markup analysis
- [ ] Step 3: Accessibility (WCAG)
- [ ] Step 4: Responsive & viewport
- [ ] Step 5: JavaScript stack
- [ ] Step 6: Template & layout review
- [ ] Step 7: UX issues & content QA
- [ ] Step 8: Generate findings
```

### Step 1: Theme architecture

```bash
curl -s https://SITE/ | grep -oP 'static/version\d+/frontend/[^/]+/[^/]+'
cat app/design/frontend/*/*/theme.xml 2>/dev/null
curl -s https://SITE/ | grep -c "require.js\|requirejs"
curl -s https://SITE/ | grep -c "alpine\|Alpine"
```

| Theme | Stack | Performance profile |
|---|---|---|
| Blank / Luma child | RequireJS + Knockout + jQuery | Heavy JS; needs careful optimization |
| Hyvä | Alpine.js + Tailwind | Lightweight; modern CWV |
| PWA Studio | React | SPA; different audit approach |
| Custom Blank child | RequireJS + Knockout + jQuery | Same as Luma; check customization depth |

### Step 2: DOM & markup analysis

| Metric | How to check | Good |
|---|---|---|
| DOM nodes | `document.querySelectorAll('*').length` | < 1,500 |
| HTML decoded | `curl -s URL \| wc -c` | < 200 KB |
| Duplicate content | Search for repeated text blocks | Minimal |
| Inline `<style>` | Count and measure | < 10 KB total |

Check navigation / megamenu for duplicated nodes across breakpoints.

### Step 3: Accessibility (WCAG)

| Issue | WCAG | Severity |
|---|---|---|
| Pinch-zoom disabled (`user-scalable=no`) | 1.4.4 | High |
| Images without alt | 1.1.1 | High |
| Links without accessible name | 2.4.4 | Medium |
| SVG icons without title / aria-label | 1.1.1 | Low |
| Empty or missing H1 | 1.3.1 | Medium |

```bash
curl -s https://SITE/ | grep -i "skip.*content\|skip.*main"
```

### Step 4: Responsive & viewport

```bash
curl -s https://SITE/ | grep -oP 'name="viewport"[^>]*content="[^"]*"'
```

| Viewport | Status |
|---|---|
| `width=device-width, initial-scale=1` | Good |
| Includes `maximum-scale=1` or `user-scalable=no` | Bad — blocks zoom |

Blank/Luma responsive split: `styles-m` (mobile, often `media=all`) and `styles-l` (desktop from 768px).

### Step 5: JavaScript stack

```bash
find app/code app/design -name "requirejs-config.js" 2>/dev/null
rg '"deps"' app/code/ app/design/ --glob "requirejs-config.js" -n
```

| Check | Good | Bad |
|---|---|---|
| Checkout JS on homepage | Not loaded | Loaded |
| JS minification | `*.min.js` present | Unminified |
| Basic JS merge with HTTP/2 | Off | On |

### Step 6: Template & layout review

```bash
find app/design -name "*.phtml" 2>/dev/null | wc -l
find app/design -path "*/Magento_*" -name "*.phtml" 2>/dev/null | wc -l
find app/design -name "*.xml" -path "*/layout/*" 2>/dev/null | wc -l
rg "data-bind=" app/design/ --glob "*.phtml" -n | wc -l
```

### Step 7: UX issues & content QA

```bash
rg -i "lorem ipsum|default welcome|test test|placeholder|todo|fixme" \
    app/design/ app/code/ --glob "*.phtml" --glob "*.xml" -n 2>/dev/null
```

| Common UX issue | Severity |
|---|---|
| Magento default welcome message still live | Medium |
| Placeholder / test content in CMS or menu | Medium |
| Broken third-party widgets in DOM | Low |
| Product image links without product name | Medium |
| Social icons with poor accessible names | Low |

### Step 8: Generate findings

```markdown
| # | Title | Severity | Evidence | Recommendation |
```

Document positives too: skip-to-content, lazy loading, static versioning, consent banner.

## Theme strategy recommendation

| Current | Recommendation |
|---|---|
| Luma/Blank child, heavy | Optimize JS/CSS first; evaluate Hyvä if CWV targets remain unmet |
| Luma/Blank child, light | Optimize in place |
| Hyvä | Optimize further on modern stack |


## Google Doc output

After completing this skill, produce a **Google Doc paste-ready** report using:

[07-frontend-review.md](../../docs/google-doc-reports/07-frontend-review.md)

Write the Google Doc body in **simple words** for non-technical readers.
Put file paths / commands only under “Where we saw it (for the technical team)”.
Use issue cards, not dense technical tables.
Output under: **Google Doc — paste below**.
Do not invent findings.

