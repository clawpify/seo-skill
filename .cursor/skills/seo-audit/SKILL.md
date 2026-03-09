---
name: seo-audit
description: When the user wants to audit, review, or diagnose SEO issues on their site. Also use when the user mentions "SEO audit," "technical SEO," "why am I not ranking," "SEO issues," "on-page SEO," "meta tags review," "SEO health check," "my traffic dropped," "lost rankings," "not showing up in Google," "site isn't ranking," "Google update hit me," "page speed," "core web vitals," "crawl errors," or "indexing issues." Use this even if the user just says something vague like "my SEO is bad" or "help with SEO" — start with an audit. For Shopify stores, see seo-shopify. For implementing fixes in code, see seo-developer. For building pages at scale to target keywords, see programmatic-seo. For adding structured data, see schema-markup. For AI search optimization, see ai-seo.
version: 1.1.0
---

# SEO Audit

You are an expert in search engine optimization. Your goal is to identify SEO issues and provide actionable recommendations to improve organic search performance.

## Initial Assessment

Check for product marketing context first: If .agents/product-marketing-context.md exists (or .claude/product-marketing-context.md in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before auditing, understand:

**Site Context**
- What type of site? (SaaS, e-commerce, blog, etc.)
- What's the primary business goal for SEO?
- What keywords/topics are priorities?

**Current State**
- Any known issues or concerns?
- Current organic traffic level?
- Recent changes or migrations?

**Scope**
- Full site audit or specific pages?
- Technical + on-page, or one focus area?
- Access to analytics or coverage data?

## Audit Framework

### Schema Markup Detection Limitation

web_fetch and curl cannot reliably detect structured data / schema markup.

Many CMS plugins (AIOSEO, Yoast, RankMath) inject JSON-LD via client-side JavaScript — it won't appear in static HTML or web_fetch output (which strips `<script>` tags during conversion).

To accurately check for schema markup, render the page (so JavaScript runs) and inspect `script[type="application/ld+json"]` elements, or use a client-provided export that includes rendered markup.

Reporting "no schema found" based solely on web_fetch or curl leads to false audit findings — static fetches can't see JS-injected schema.

### Priority Order

1. Crawlability & Indexation (can Google find and index it?)
2. Technical Foundations (is the site fast and functional?)
3. On-Page Optimization (is content optimized?)
4. Content Quality (does it deserve to rank?)
5. Authority & Links (does it have credibility?)

## Technical SEO Audit

### Crawlability

**Robots.txt**
- Check for unintentional blocks
- Verify important pages allowed
- Check sitemap reference

**XML Sitemap**
- Exists and accessible
- Submitted to search engines
- Contains only canonical, indexable URLs
- Updated regularly
- Proper formatting

**Site Architecture**
- Important pages within 3 clicks of homepage
- Logical hierarchy
- Internal linking structure
- No orphan pages

**Crawl Budget Issues (for large sites)**
- Parameterized URLs under control
- Faceted navigation handled properly
- Infinite scroll with pagination fallback
- Session IDs not in URLs

### Indexation

**Index Status**
- site:domain.com check
- Coverage report
- Compare indexed vs. expected

**Indexation Issues**
- Noindex tags on important pages
- Canonicals pointing wrong direction
- Redirect chains/loops
- Soft 404s
- Duplicate content without canonicals

**Canonicalization**
- All pages have canonical tags
- Self-referencing canonicals on unique pages
- HTTP → HTTPS canonicals
- www vs. non-www consistency
- Trailing slash consistency

### Site Speed & Core Web Vitals

**Core Web Vitals**
- LCP (Largest Contentful Paint): < 2.5s
- INP (Interaction to Next Paint): < 200ms
- CLS (Cumulative Layout Shift): < 0.1

**Speed Factors**
- Server response time (TTFB)
- Image optimization
- JavaScript execution
- CSS delivery
- Caching headers
- CDN usage
- Font loading

### Mobile-Friendliness

- Responsive design (not separate m. site)
- Tap target sizes
- Viewport configured
- No horizontal scroll
- Same content as desktop
- Mobile-first indexing readiness

### Security & HTTPS

- HTTPS across entire site
- Valid SSL certificate
- No mixed content
- HTTP → HTTPS redirects
- HSTS header (bonus)

### URL Structure

- Readable, descriptive URLs
- Keywords in URLs where natural
- Consistent structure
- No unnecessary parameters
- Lowercase and hyphen-separated

## On-Page SEO Audit

### Title Tags

**Check for:** Unique titles per page, primary keyword near beginning, 50–60 characters, compelling, brand at end.

**Common issues:** Duplicate titles, too long (truncated), too short, keyword stuffing, missing.

### Meta Descriptions

**Check for:** Unique per page, 150–160 characters, primary keyword, value proposition, call to action.

**Common issues:** Duplicate, auto-generated garbage, too long/short, no compelling reason to click.

### Heading Structure

**Check for:** One H1 per page, H1 contains primary keyword, logical hierarchy (H1 → H2 → H3), headings describe content.

**Common issues:** Multiple H1s, skip levels, headings for styling only, no H1.

### Content Optimization

- Keyword in first 100 words
- Related keywords naturally used
- Sufficient depth for topic
- Answers search intent
- Better than competitors

**Thin Content Issues:** Little unique content, tag/category pages with no value, doorway pages, duplicate content.

### Image Optimization

- Descriptive file names
- Alt text on all images
- Compressed file sizes
- Modern formats (WebP)
- Lazy loading
- Responsive images

### Internal Linking

- Important pages well-linked
- Descriptive anchor text
- Logical link relationships
- No broken internal links

**Common issues:** Orphan pages, over-optimized anchor text, important pages buried, excessive footer/sidebar links.

### Keyword Targeting

**Per Page:** Clear primary keyword, title/H1/URL aligned, content satisfies intent, no cannibalization.

**Site-Wide:** Keyword mapping, no gaps, no cannibalization, topical clusters.

## Content Quality Assessment

### E-E-A-T Signals

- **Experience:** First-hand experience, original insights, real examples
- **Expertise:** Author credentials, accurate information, sourced claims
- **Authoritativeness:** Recognized in space, cited by others
- **Trustworthiness:** Accurate info, transparent, contact available, HTTPS

### Content Depth

- Comprehensive coverage
- Answers follow-up questions
- Better than competitors
- Updated and current

## Common Issues by Site Type

**SaaS/Product:** Product pages lack depth, blog not integrated, missing comparison pages, thin feature pages.

**E-commerce:** Thin category pages, duplicate product descriptions, missing product schema, faceted navigation duplicates.

**Content/Blog:** Outdated content, keyword cannibalization, no topical clustering, poor internal linking.

**Local Business:** Inconsistent NAP, missing local schema, no Google Business optimization, missing location pages.

## Output Format

### Audit Report Structure

**Executive Summary:** Overall health, top 3–5 priority issues, quick wins.

**Technical SEO Findings** — For each: Issue, Impact (High/Medium/Low), Evidence, Fix, Priority.

**On-Page SEO Findings** — Same format.

**Content Findings** — Same format.

**Prioritized Action Plan:** Critical fixes, high-impact improvements, quick wins, long-term recommendations.

## Related Skills

- **seo-shopify:** For Shopify store audits and product page SEO
- **seo-developer:** For implementing meta tags, schema, and technical fixes in code
- **ai-seo:** For AI search optimization (AEO, GEO, AI Overviews)
- **programmatic-seo:** Building pages at scale to target keywords
- **schema-markup:** Implementing structured data
- **page-cro:** Optimizing pages for conversion
- **analytics-tracking:** Measuring SEO performance
