# Performance Thresholds — Magento Reference

Thresholds for Magento storefront performance metrics.
Based on Adobe frontend-core guidance and real audit measurements.

## Page weight

| Metric | Good | Warning | Critical |
|---|---|---|---|
| HTML decoded (homepage) | < 200 KB | 200–500 KB | > 500 KB |
| HTML decoded (PLP) | < 300 KB | 300–800 KB | > 800 KB |
| HTML decoded (PDP) | < 300 KB | 300–600 KB | > 600 KB |
| HTML on the wire (gzip/br) | < 50 KB | 50–150 KB | > 150 KB |

## DOM complexity

| Metric | Good | Warning | Critical |
|---|---|---|---|
| DOM nodes (any page) | < 1,500 | 1,500–5,000 | > 5,000 |
| DOM depth | < 15 levels | 15–25 | > 25 |
| Inline `<style>` total | < 10 KB | 10–50 KB | > 50 KB |

## JavaScript

| Metric | Good | Warning | Critical |
|---|---|---|---|
| Total JS (decoded) | < 1 MB | 1–2 MB | > 2 MB |
| Script count | < 50 | 50–100 | > 100 |
| Checkout JS on non-checkout | 0 files | 1–3 files | > 3 files |
| Third-party JS | < 500 KB | 500 KB–1 MB | > 1 MB |

## CSS

| Metric | Good | Warning | Critical |
|---|---|---|---|
| `styles-m.min.css` | < 300 KB | 300–700 KB | > 700 KB |
| `styles-l.min.css` | < 200 KB | 200–500 KB | > 500 KB |
| Render-blocking CSS files | 1–2 | 3–4 | > 4 |
| Critical CSS enabled | Yes | — | No |

## Timing (server + network)

| Metric | Good | Warning | Critical |
|---|---|---|---|
| TTFB (cached) | < 200 ms | 200–600 ms | > 600 ms |
| TTFB (uncached) | < 800 ms | 800–2000 ms | > 2000 ms |
| FCP | < 1.8 s | 1.8–3 s | > 3 s |
| LCP | < 2.5 s | 2.5–4 s | > 4 s |
| Load event | < 3 s | 3–5 s | > 5 s |

## Images

| Metric | Good | Warning | Critical |
|---|---|---|---|
| Images with width+height | > 90% | 70–90% | < 70% |
| Images with meaningful alt | > 90% | 70–90% | < 70% |
| Lazy loading on below-fold | Yes | Partial | No |
| Image CDN / optimization | Active | — | None |

## Cache & Infrastructure

| Metric | Good | Warning | Critical |
|---|---|---|---|
| FPC status | HIT on repeat visit | — | MISS on repeat |
| HTTP version | HTTP/2 or HTTP/3 | HTTP/1.1 | — |
| CDN | Active (Cloudflare/Fastly) | — | None |
| Static signing | Enabled (version hash) | — | Disabled |
| JS minification | Enabled | — | Disabled |
| Basic JS merge with HTTP/2 | Off | — | On (Adobe says don't) |

## Real measurements

### Bailey-Pottery (Oct 2026)

| Page | HTML decoded | DOM nodes | Scripts | Load |
|---|---|---|---|---|
| Homepage | 1.19 MB | 8,696 | 248 | 3.34 s |
| PLP | 1.41 MB | — | — | — |
| PDP | 1.18 MB | — | — | — |
| Login | 1.13 MB | — | — | — |

### Tilbar (Nov 2026)

| Page | HTML decoded | DOM nodes | Scripts | Load |
|---|---|---|---|---|
| Homepage | 496 KB | 4,105 | ~170 | 2.25 s |
| Ceramic PLP | 422 KB | 3,263 | ~141 | 2.71 s |
| Collections | 2.61 MB | 10,831 | ~170 | 5.44 s |
| Collection | 818 KB | 5,625 | — | 3.04 s |
| PDP | 547 KB | 3,928 | ~170 | 3.58 s |
