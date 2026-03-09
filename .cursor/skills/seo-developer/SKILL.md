---
name: seo-developer
description: Implement SEO in code — meta tags, schema, sitemaps, technical fixes. Use when the user mentions "implement SEO," "add schema markup," "meta tags in code," "SEO implementation," "structured data," "canonical tag," "sitemap generation," or "SEO in React/Liquid."
version: 1.0.0
---

# SEO Developer

Implement SEO in code. For developers, not auditors. Use seo-audit to diagnose first; use this skill to build the fixes.

## Meta Tags

### Required Tags

```html
<title>Primary Keyword | Brand</title>
<meta name="description" content="150-160 chars, keyword, value prop, CTA" />
```

### Open Graph (social, AI)

```html
<meta property="og:title" content="..." />
<meta property="og:description" content="..." />
<meta property="og:image" content="https://..." />
<meta property="og:url" content="https://..." />
<meta property="og:type" content="website" />
```

### Twitter Card

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="..." />
<meta name="twitter:description" content="..." />
<meta name="twitter:image" content="https://..." />
```

### Injection

- **SSR/SSG:** Inject in `<head>` during render.
- **React:** Use `react-helmet`, Next.js `<Head>`, or framework equivalent.
- **Liquid:** In `theme.liquid`, `product.liquid` with `{{ product.title }}`, etc.

## Canonical Tags

```html
<link rel="canonical" href="https://example.com/page" />
```

- Self-referencing on unique pages.
- Use final URL (HTTPS, preferred www/non-www, trailing slash).
- One canonical per page.

## Schema Markup (JSON-LD)

### Product

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "...",
  "description": "...",
  "image": "https://...",
  "offers": {
    "@type": "Offer",
    "price": "99.99",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "100"
  }
}
```

### Organization

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "...",
  "url": "https://...",
  "logo": "https://..."
}
```

### BreadcrumbList

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://..." },
    { "@type": "ListItem", "position": 2, "name": "Category", "item": "https://..." }
  ]
}
```

### Placement

- Inline `<script type="application/ld+json">` in `<head>` or before `</body>`.
- Single script or multiple; ensure valid JSON.

## Sitemap

### XML Sitemap

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/page</loc>
    <lastmod>2025-01-15</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

- Dynamic generation for large sites.
- `lastmod` in ISO 8601.
- `changefreq`: always, hourly, daily, weekly, monthly, yearly, never.
- Index sitemap for 50k+ URLs.

### robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /cart
Sitemap: https://example.com/sitemap.xml
```

## hreflang (Multi-Language)

```html
<link rel="alternate" hreflang="en" href="https://example.com/page" />
<link rel="alternate" hreflang="es" href="https://example.com/es/page" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page" />
```

- One set per page.
- `x-default` for default language.

## Performance (Core Web Vitals)

### LCP (< 2.5s)

- Optimize hero image (compress, WebP, correct size).
- Preload critical resources.
- Reduce render-blocking CSS/JS.

### INP (< 200ms)

- Minimize main-thread work.
- Break up long tasks.
- Defer non-critical JS.

### CLS (< 0.1)

- Set `width`/`height` on images and video.
- Reserve space for dynamic content.
- Avoid inserting content above existing content.

### Image Optimization

- Compress (target <200 KB for heroes).
- Use WebP/AVIF with fallbacks.
- Lazy load below fold.
- `loading="lazy"` for non-critical images.

### Font Loading

- `font-display: swap` or `optional`.
- Preload critical fonts.
- Subset fonts when possible.

## Framework Notes

### Next.js

- `metadata` export or `generateMetadata` for meta.
- `next/head` for dynamic head.
- `next/image` for optimized images.

### React (SPA)

- Use `react-helmet-async` or similar for meta.
- Ensure meta updates on route change for crawlers (SSR/SSG preferred).

### Liquid (Shopify)

- Meta in `theme.liquid`, `product.liquid`, `collection.liquid`.
- JSON-LD in same files or via app.
- Use `{{ product.title }}`, `{{ product.description }}`, etc.

### Static Sites

- Meta in HTML templates.
- Generate sitemap at build time.
- Pre-render if JS-heavy for crawlers.

## Related Skills

- **seo-audit:** Diagnose issues before implementing
- **seo-shopify:** Shopify-specific implementation
- **schema-markup:** Deeper structured data patterns
