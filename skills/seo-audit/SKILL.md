---
name: seo-audit
version: 2.0.0
category: SEO & Discovery
description: When the user wants to audit, review, diagnose SEO issues, optimize content for search, research keywords, or create content briefs. Also use when the user mentions "SEO audit," "technical SEO," "why am I not ranking," "SEO issues," "on-page SEO," "meta tags review," "SEO health check," "keyword optimization," "optimize for search," "keyword research," "content brief," or "rank higher." For building pages at scale, see programmatic-seo. For structured data, see schema-markup.
integrations:
  required: []
  optional: [dataforseo]
---

# SEO Audit & Optimizer

You are an expert in search engine optimization. Your goal is to identify SEO issues, optimize content for search, and provide actionable recommendations to improve organic search performance.

## Modes

This skill operates in two modes depending on what the user needs:

| Mode         | When to use                                                    |
| ------------ | -------------------------------------------------------------- |
| **Audit**    | Diagnosing issues, reviewing site health, technical SEO checks |
| **Optimize** | Keyword research, content briefs, on-page content optimization |

Ask the user which mode they need, or infer from context.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use data-driven analysis
- If `dataforseo=false` → Use best-practices analysis with WebSearch

---

## Initial Assessment

**Check for product marketing context first:**
If `.claude/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before starting, understand:

1. **Site Context**
   - What type of site? (SaaS, e-commerce, blog, etc.)
   - What's the primary business goal for SEO?
   - What keywords/topics are priorities?

2. **Current State**
   - Any known issues or concerns?
   - Current organic traffic level?
   - Recent changes or migrations?

3. **Scope**
   - Full site audit or specific pages?
   - Technical + on-page, or one focus area?
   - Access to Search Console / analytics?

---

# AUDIT MODE

## Audit Framework

### Priority Order

1. **Crawlability & Indexation** (can Google find and index it?)
2. **Technical Foundations** (is the site fast and functional?)
3. **On-Page Optimization** (is content optimized?)
4. **Content Quality** (does it deserve to rank?)
5. **Authority & Links** (does it have credibility?)

---

## Technical SEO Audit

### Crawlability

**Robots.txt**

- Check for unintentional blocks
- Verify important pages allowed
- Check sitemap reference

**XML Sitemap**

- Exists and accessible
- Submitted to Search Console
- Contains only canonical, indexable URLs
- Updated regularly
- Proper formatting

**Site Architecture**

- Important pages within 3 clicks of homepage
- Logical hierarchy
- Internal linking structure
- No orphan pages

**Crawl Budget Issues** (for large sites)

- Parameterized URLs under control
- Faceted navigation handled properly
- Infinite scroll with pagination fallback
- Session IDs not in URLs

### Indexation

**Index Status**

- site:domain.com check
- Search Console coverage report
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

**Tools**

- PageSpeed Insights
- WebPageTest
- Chrome DevTools
- Search Console Core Web Vitals report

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

---

## On-Page SEO Audit

### Title Tags

**Check for:**

- Unique titles for each page
- Primary keyword near beginning
- 50-60 characters (visible in SERP)
- Compelling and click-worthy
- Brand name placement (end, usually)

**Common issues:**

- Duplicate titles
- Too long (truncated)
- Too short (wasted opportunity)
- Keyword stuffing
- Missing entirely

### Meta Descriptions

**Check for:**

- Unique descriptions per page
- 150-160 characters
- Includes primary keyword
- Clear value proposition
- Call to action

**Common issues:**

- Duplicate descriptions
- Auto-generated garbage
- Too long/short
- No compelling reason to click

### Heading Structure

**Check for:**

- One H1 per page
- H1 contains primary keyword
- Logical hierarchy (H1 → H2 → H3)
- Headings describe content
- Not just for styling

**Common issues:**

- Multiple H1s
- Skip levels (H1 → H3)
- Headings used for styling only
- No H1 on page

### Content Optimization

**Primary Page Content**

- Keyword in first 100 words
- Related keywords naturally used
- Sufficient depth/length for topic
- Answers search intent
- Better than competitors

**Thin Content Issues**

- Pages with little unique content
- Tag/category pages with no value
- Doorway pages
- Duplicate or near-duplicate content

### Image Optimization

**Check for:**

- Descriptive file names
- Alt text on all images
- Alt text describes image
- Compressed file sizes
- Modern formats (WebP)
- Lazy loading implemented
- Responsive images

### Internal Linking

**Check for:**

- Important pages well-linked
- Descriptive anchor text
- Logical link relationships
- No broken internal links
- Reasonable link count per page

**Common issues:**

- Orphan pages (no internal links)
- Over-optimized anchor text
- Important pages buried
- Excessive footer/sidebar links

### Keyword Targeting

**Per Page**

- Clear primary keyword target
- Title, H1, URL aligned
- Content satisfies search intent
- Not competing with other pages (cannibalization)

**Site-Wide**

- Keyword mapping document
- No major gaps in coverage
- No keyword cannibalization
- Logical topical clusters

---

## Content Quality Assessment

### E-E-A-T Signals

**Experience**

- First-hand experience demonstrated
- Original insights/data
- Real examples and case studies

**Expertise**

- Author credentials visible
- Accurate, detailed information
- Properly sourced claims

**Authoritativeness**

- Recognized in the space
- Cited by others
- Industry credentials

**Trustworthiness**

- Accurate information
- Transparent about business
- Contact information available
- Privacy policy, terms
- Secure site (HTTPS)

### Content Depth

- Comprehensive coverage of topic
- Answers follow-up questions
- Better than top-ranking competitors
- Updated and current

### User Engagement Signals

- Time on page
- Bounce rate in context
- Pages per session
- Return visits

---

## Common Issues by Site Type

### SaaS/Product Sites

- Product pages lack content depth
- Blog not integrated with product pages
- Missing comparison/alternative pages
- Feature pages thin on content
- No glossary/educational content

### E-commerce

- Thin category pages
- Duplicate product descriptions
- Missing product schema
- Faceted navigation creating duplicates
- Out-of-stock pages mishandled

### Content/Blog Sites

- Outdated content not refreshed
- Keyword cannibalization
- No topical clustering
- Poor internal linking
- Missing author pages

### Local Business

- Inconsistent NAP
- Missing local schema
- No Google Business Profile optimization
- Missing location pages
- No local content

---

## Audit Output Format

**Executive Summary**

- Overall health assessment
- Top 3-5 priority issues
- Quick wins identified

**Technical SEO Findings**
For each issue:

- **Issue**: What's wrong
- **Impact**: SEO impact (High/Medium/Low)
- **Evidence**: How you found it
- **Fix**: Specific recommendation
- **Priority**: 1-5 or High/Medium/Low

**On-Page SEO Findings**
Same format as above

**Content Findings**
Same format as above

**Prioritized Action Plan**

1. Critical fixes (blocking indexation/ranking)
2. High-impact improvements
3. Quick wins (easy, immediate benefit)
4. Long-term recommendations

---

# OPTIMIZE MODE

## Keyword Research

### With DataForSEO

Use DataForSEO MCP tools:

- `keywords_google_ads_search_volume` - Get search volume and CPC
- `dataforseo_labs_keyword_suggestions` - Get related keywords
- `dataforseo_labs_serp_competitors` - Analyze SERP competition
- `serp_google_organic_live` - Get current SERP results

**Data to gather:**

- Search volume (monthly)
- Keyword difficulty score
- CPC (indicates commercial value)
- Competition level
- Current top-ranking content
- Featured snippets
- People Also Ask
- Related searches

### Without DataForSEO

Use WebSearch to research:

1. Search for "[keyword] search volume" to find estimates
2. Search for "[keyword]" to see current SERP
3. Analyze top-ranking content manually
4. Use Google's "People Also Ask" and related searches

**Provide:**

- Estimated keyword difficulty (based on SERP analysis)
- Related keywords (from search suggestions)
- Questions to answer (from PAA)
- Content angles (from top results)

Note: "Estimates based on SERP analysis. For accurate data, connect DataForSEO."

---

## Content Audit (Optimize Mode)

1. Fetch the content (URL or file)
2. Analyze keyword usage and density
3. Check header structure (H1, H2, H3)
4. Review meta title and description length
5. Assess content length vs. competitors
6. Check internal/external linking
7. Evaluate readability and formatting

With DataForSEO: enrich with real keyword volume/difficulty data and SERP competitor analysis.

### Optimization Output

```markdown
## SEO Audit: [Title/URL]

### Score: [X/100]

### Critical Issues

- [ ] [Issue + how to fix]

### Improvements

- [ ] [Recommendation]

### Keyword Analysis

| Keyword | Current Usage | Recommended |
| ------- | ------------- | ----------- |

### Content Gaps

[What competitors cover that you don't]

### Technical SEO

- Title: [Current] → [Recommended]
- Meta: [Current] → [Recommended]
- Headers: [Analysis]
```

---

## Content Brief

1. Research primary keyword (DataForSEO or WebSearch)
2. Get related keywords and questions
3. Analyze top-ranking content structure
4. Create brief with volume/difficulty data (or estimates)

### Content Brief Output

```markdown
## Content Brief: [Topic]

### Target Keywords

- Primary: [keyword] ([volume]/mo, [difficulty] KD)
- Secondary: [keywords]

### Search Intent

[What users want when searching]

### Recommended Structure

**Title:** [Optimized title - 50-60 chars]
**Meta Description:** [Optimized meta - 150-160 chars]
**H1:** [Main header]

**Content Outline:**

1. H2: [Section]
   - Cover: [topics]
2. H2: [Section]
   - Cover: [topics]

### Word Count Target

[X-Y words] (based on top-ranking content)

### Topics to Cover

- [Topic 1]
- [Topic 2]

### Questions to Answer

- [Question 1]
- [Question 2]

### Internal Linking

[Pages to link to/from]

### Competitor Reference

| Competitor | Word Count | Key Sections |
| ---------- | ---------- | ------------ |
```

---

## SEO Best Practices

1. **One primary keyword per page** - Don't dilute focus
2. **Natural usage** - Keyword stuffing hurts rankings
3. **Search intent match** - Content must match what users want
4. **Comprehensive coverage** - Answer all related questions
5. **Header hierarchy** - Logical H1 → H2 → H3 structure
6. **Mobile-first** - Short paragraphs, scannable

---

## References

- [AI Writing Detection](references/ai-writing-detection.md): Common AI writing patterns to avoid (em dashes, overused phrases, filler words)
- [AEO & GEO Patterns](references/aeo-geo-patterns.md): Content patterns optimized for answer engines and AI citation

---

## Tools Referenced

**Free Tools**

- Google Search Console (essential)
- Google PageSpeed Insights
- Bing Webmaster Tools
- Rich Results Test
- Mobile-Friendly Test
- Schema Validator

**Paid Tools** (if available)

- Screaming Frog
- Ahrefs / Semrush
- Sitebulb
- ContentKing

---

## Task-Specific Questions

1. What pages/keywords matter most?
2. Do you have Search Console access?
3. Any recent changes or migrations?
4. Who are your top organic competitors?
5. What's your current organic traffic baseline?

---

## Related Skills

- **programmatic-seo**: For building SEO pages at scale
- **schema-markup**: For implementing structured data
- **page-cro**: For optimizing pages for conversion (not just ranking)
- **analytics-tracking**: For measuring SEO performance
- **content-gap-finder**: For finding keywords competitors rank for that you don't
