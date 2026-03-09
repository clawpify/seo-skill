---
name: seo-shopify
description: Audit and fix SEO on Shopify stores. Use when the user mentions "Shopify SEO," "Shopify product SEO," "Shopify meta tags," "product page ranking," "Shopify schema," "Liquid SEO," "Shopify store audit," or "e-commerce product SEO."
version: 1.0.0
---

# Shopify SEO

Platform-specific SEO for Shopify stores. Complements seo-audit with e-commerce and Shopify-native checks.

## Shopify SEO Basics

**Online Store > Preferences:** Title and meta description for homepage. Customize per product/collection in product/collection settings or via theme.

**Theme SEO:** Meta tags live in `theme.liquid`, `product.liquid`, `collection.liquid`. JSON-LD is often injected in theme or via apps.

## Product Page SEO

### Title & Meta

- **Lead with product name + primary keyword.** Shopify default appends store name (wastes 20–30 chars); use custom meta templates.
- **Title:** 30–70 chars visible in SERP. Avoid truncation.
- **Meta description:** 150–160 chars, includes keyword, value proposition, CTA.
- **H1:** Product name; most themes set this automatically.

### Product Schema

Required for rich snippets. Include:
- `@type`: Product
- `name`, `description`, `image`
- `offers` with `price`, `priceCurrency`, `availability`
- `aggregateRating` for reviews (review app or built-in)

Incomplete schema = no rich snippets. Valid schema can double CTR.

### Descriptions

- **150–400 words** per product, unique.
- Use headings, bold, lists; avoid walls of text.
- Include variants, specs, use cases.
- Long-tail keywords naturally.

### Images

- Compress under 200 KB; Shopify serves WebP.
- Keyword-rich alt text on every image.
- Multiple angles; highlight key features.

### Internal Linking

- Link to parent collection, related products, blog posts.
- Descriptive anchor text.
- Improves crawl and session duration.

## Collection Pages

- **Thin content:** Add unique descriptions, 100+ words.
- **Pagination:** `?page=2` — ensure canonicals and noindex on paginated pages if needed.
- **Faceted filters:** Can create duplicate URLs; use `rel="canonical"` and/or `noindex` on filter combos.
- **Nesting:** Limit to 3 levels max to avoid duplicate content.

## URL Structure

- `/products/handle` — clean, descriptive handles.
- `/collections/handle` — same for collections.
- Avoid `/collections/category/products/product` deep nesting.

## Sitemap & Discovery

- **sitemap.xml:** Shopify generates automatically at `/sitemap.xml`.
- **products.json:** `https://store.myshopify.com/products.json` — used by crawlers for product discovery.
- Submit sitemap to search engines.

## Common Shopify SEO Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Default meta title (store name appended) | Pushes keywords past 60 chars; up to 40% traffic loss | Custom meta templates, lead with product name |
| Thin/duplicate descriptions | Hard to rank; poor UX | 150–400 words, unique per product |
| Oversized images, no alt text | Slow load; no image search | Compress <200 KB, descriptive alt |
| Incomplete Product schema | No rich snippets | Price, availability, AggregateRating |
| Deep collection nesting | Duplicate content | Max 3 levels; proper canonicals |
| Keyword stuffing | Spam signal; lower rankings | Natural, helpful copy |
| Too many apps | Slow page speed | Use Built for Shopify apps; audit impact |
| Discontinued products indexed | High bounce; poor crawl | Remove or noindex; fix internal links |

## Theme & Liquid

**Where meta lives:**
- `theme.liquid` — global head
- `product.liquid` — product-specific meta
- `collection.liquid` — collection meta

**JSON-LD:** Often in `product.liquid` or injected by SEO apps. Verify by rendering the page and inspecting `script[type="application/ld+json"]`..

## Google Merchant Center

- Required for "Popular Products" and Shopping.
- Use the platform's Merchant Center integration.
- Sync product data, prices, availability.

## Page Speed

- Target <3s desktop, <9s mobile.
- Compress images, limit apps.
- Use Built for Shopify apps when possible.

## Related Skills

- **seo-audit:** Full technical and on-page audit
- **seo-developer:** Implementing meta, schema, and fixes in Liquid/theme code
