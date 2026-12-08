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

Review the Magento frontend: theme architecture, accessibility, responsive design,
DOM complexity, and UX issues. Based on real storefront findings.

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
# Identify theme
curl -s https://SITE/ | grep -oP 'static/version\d+/frontend/[^/]+/[^/]+'

# Or from code
cat app/design/frontend/*/*/theme.xml 2>/dev/null

# Theme type detection
curl -s https://SITE/ | grep -c "require.js\|requirejs"  # > 0 = Luma/Blank stack
curl -s https://SITE/ | grep -c "alpine\|Alpine"         # > 0 = likely Hyvä
curl -s https://SITE/ | grep -c "react\|React"           # > 0 = possibly PWA Studio
```

**Theme comparison:**

| Theme | Stack | Performance profile |
|---|---|---|
| Blank/Luma child | RequireJS + Knockout + jQuery | Heavy JS; needs careful optimization |
| Hyvä | Alpine.js + Tailwind | Lightweight; modern CWV |
| PWA Studio | React | SPA; different audit approach |
| Custom Blank child | RequireJS + Knockout + jQuery | Same as Luma; check customization depth |

**Real examples:**
- **Bailey-Pottery:** `baileypot/luma_child` (Luma-based) → Strategic High finding
- **Tilbar:** `Betanet/tilebar` (Blank-based custom) → Maintainability 4/10

### Step 2: DOM & markup analysis

**Measure per page:**

| Metric | How to check | Good | Tilbar | Bailey-Pottery |
|---|---|---|---|---|
| DOM nodes | `document.querySelectorAll('*').length` | < 1,500 | **10,831** | **8,696** |
| HTML decoded | `curl -s URL \| wc -c` | < 200 KB | **2.6 MB** | **1.19 MB** |
| Duplicate content | Search for repeated text blocks | 0 | 3x story blocks | 16–32x menu items |
| Inline `<style>` | Count and measure | < 10 KB total | **167 KB** (OneTrust) | — |

**Check for megamenu bloat (common issue):**

```bash
# Count how many times a menu item appears
curl -s https://SITE/ | grep -oc "menu-item-name"
# If > 2, likely duplicated for responsive versions
```

**Real example (Bailey-Pottery):** "Velvet Series" appeared 16 times,
"Teachers Palette" 32 times in homepage HTML due to Ves_Megamenu
duplicating content for different breakpoints. → High finding.

### Step 3: Accessibility (WCAG)

**Quick WCAG checks:**

```bash
# Images without alt
# document.querySelectorAll('img:not([alt]), img[alt=""]').length

# Links without accessible name
# document.querySelectorAll('a:not([aria-label]):not([title])').filter(a => !a.textContent.trim()).length

# Skip-to-content link
curl -s https://SITE/ | grep -i "skip.*content\|skip.*main"

# Form labels
# document.querySelectorAll('input:not([aria-label]):not([id])').length
```

**Common Magento WCAG issues:**

| Issue | WCAG | Severity | Real example |
|---|---|---|---|
| Pinch-zoom disabled | 1.4.4 | High | Tilbar: `user-scalable=no` |
| Images without alt | 1.1.1 | High | Bailey-Pottery: 81 images |
| Links with CSS as name | 2.4.4 | Medium | Bailey-Pottery: product image links |
| SVG icons without title | 1.1.1 | Low | Bailey-Pottery: "Facebook Icon 2" |
| Empty H1 tags | 1.3.1 | Medium | Tilbar: empty H1 on collections |

### Step 4: Responsive & viewport

```bash
# Check viewport meta
curl -s https://SITE/ | grep -oP 'name="viewport"[^>]*content="[^"]*"'

# Check CSS breakpoints
grep -r "min-width\|max-width\|@media" app/design/ --include="*.less" --include="*.css" 2>/dev/null | head -20
```

**Viewport rules:**

| Viewport | Status |
|---|---|
| `width=device-width, initial-scale=1` | ✅ Good |
| `width=device-width, initial-scale=1, maximum-scale=1.0, user-scalable=no` | ❌ Blocks zoom |

**Real example (Tilbar):** Viewport had `maximum-scale=1.0, user-scalable=no`.
→ High finding (WCAG 1.4.4 violation).

**Blank/Luma responsive split:**
- `styles-m.min.css` → mobile (all widths), `media="all"`
- `styles-l.min.css` → desktop, `media="screen and (min-width: 768px)"`
- Both should be present. Only `styles-m` on `media="all"` is render-blocking.

### Step 5: JavaScript stack

```bash
# RequireJS config analysis
find app/code app/design -name "requirejs-config.js" 2>/dev/null

# Check for deps loaded globally
rg '"deps"' app/code/ --glob "requirejs-config.js" -n
rg '"deps"' app/design/ --glob "requirejs-config.js" -n

# Count inline scripts
curl -s https://SITE/ | grep -c '<script'

# Check jQuery version
# window.jQuery.fn.jquery in browser
```

**Key checks:**

| Check | Good | Bad |
|---|---|---|
| Checkout JS on homepage | Not loaded | Loaded (Tilbar issue) |
| JS minification | `*.min.js` present | Unminified files |
| RequireJS resolver | `requirejs-min-resolver.min.js` | Missing |
| Basic JS merge with HTTP/2 | Off | On (Adobe says don't) |

### Step 6: Template & layout review

```bash
# Count template overrides
find app/design -name "*.phtml" 2>/dev/null | wc -l

# Core Magento template overrides (upgrade risk)
find app/design -path "*/Magento_*" -name "*.phtml" 2>/dev/null | wc -l

# Layout XML overrides
find app/design -name "*.xml" -path "*/layout/*" 2>/dev/null | wc -l

# Check for Knockout bindings in templates
rg "data-bind=" app/design/ --glob "*.phtml" -n | wc -l
```

**Real example (Bailey-Pottery):** Knockout binding for welcome message:
`data-bind="text: 'Default welcome msg!'"` duplicated in DOM. → Medium.

### Step 7: UX issues & content QA

**Scan for placeholder/test content:**

```bash
rg -i "lorem ipsum\|default welcome\|test test\|placeholder\|todo\|fixme\|rewrew" \
    app/design/ app/code/ --glob "*.phtml" --glob "*.xml" -n 2>/dev/null

# Check for Constant Contact errors (seen in Bailey-Pottery)
curl -s https://SITE/ | grep -i "operation timed out\|error\|undefined"
```

**Common UX findings from real audits:**

| Finding | Project | Severity |
|---|---|---|
| "Default welcome msg!" still showing | Bailey-Pottery | Medium |
| Placeholder text "rewrew" in megamenu | Bailey-Pottery | Medium |
| Constant Contact widget timeout errors in DOM | Bailey-Pottery | Low |
| Product image link names are inline CSS | Bailey-Pottery | Medium |
| Social icons with wrong titles ("Facebook Icon 2") | Bailey-Pottery | Low |
| Dense specialty catalog needs better search/filters | Bailey-Pottery | Info |

### Step 8: Generate findings

**Storefront findings table:**

```markdown
| # | Title | Severity | Evidence | Recommendation |
```

**Always include positive findings:**
- Skip-to-content link present
- Lazy loading enabled
- Static versioning on
- Responsive CSS split correct
- Consent banner working

## Theme strategy recommendation

Based on the theme type, recommend a path:

| Current | Recommendation | When |
|---|---|---|
| Luma child, heavy | Evaluate Hyvä migration | CWV targets aggressive, budget allows |
| Luma child, light | Optimize in place | Adequate performance with tuning |
| Blank custom, heavy | Cut JS/CSS first, then evaluate | Tilbar approach |
| Hyvä | Optimize further | Already on modern stack |
