---
name: atelier.competitor-intel
description: When the user wants to analyze a competitor's content strategy, SEO performance, or market positioning. Also use when the user mentions "competitor analysis," "what are they doing," "competitor content," "competitive research," or "analyze [competitor name]." Returns profile with strengths, weaknesses, and recommendations. For comparison/alternatives page frameworks, see competitor-alternatives.
category: Marketing
integrations:
  required: []
  optional: [dataforseo]
---

# Competitor Intel Skill

Know what your competitors are doing.

**Use this for**: Competitive analysis, market research, positioning strategy, content gap analysis
**Result**: Actionable intelligence on competitors with strategic recommendations

---

## Quick Reference

| Command                          | What It Does                 |
| -------------------------------- | ---------------------------- |
| `/competitor-intel`              | Start interactive analysis   |
| `/competitor-intel [competitor]` | Analyze specific competitor  |
| `/competitor-intel compare`      | Compare multiple competitors |

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, include SEO metrics
- If `dataforseo=false` → DataForSEO not configured, focus on qualitative analysis

---

## Step 2: Identify Competitors

Ask:

```
"Who are your competitors?

1. I know my competitors (list them)
2. Help me find competitors (by industry/keywords)
3. Compare me against specific companies"
```

If they need help finding competitors:

- Search for "[industry] companies"
- Look at who ranks for their target keywords
- Check industry directories

---

## Step 3: Define Scope

Ask:

```
"What do you want to know about them?

1. Full competitive analysis (everything)
2. Positioning & messaging only
3. Content & SEO strategy
4. Pricing comparison
5. Specific aspect (you tell me)"
```

---

# Full Mode (with DataForSEO)

When `integrations.dataforseo` is `true`, include comprehensive SEO data.

## Research Process (Full Mode)

**For each competitor:**

### 1. Website Analysis

- Fetch and analyze homepage with WebFetch
- Check about page, pricing, product pages
- Review blog/content section

### 2. SEO Data (DataForSEO)

Use DataForSEO MCP tools:

```
- dataforseo_labs_ranked_keywords - Get competitor's ranking keywords
- dataforseo_labs_domain_metrics - Get domain authority and traffic
- dataforseo_labs_competitors_domain - Find similar competitors
- backlinks_summary - Get backlink profile overview
- serp_google_organic_live - Check SERP positions
```

**Data to gather:**

- Top ranking keywords (with volume)
- Estimated organic traffic
- Domain authority/rating
- Backlink count and referring domains
- Top performing content pages

### 3. Public Information

- WebSearch for recent news/press
- Social media presence
- Customer reviews
- Job postings (indicate growth areas)

## Output (Full Mode)

Include quantitative SEO data in the report:

```markdown
**SEO Performance:**
| Metric | Value |
|--------|-------|
| Estimated organic traffic | [X/month] |
| Ranking keywords | [X] |
| Domain authority | [X] |
| Referring domains | [X] |

**Top Ranking Keywords:**
| Keyword | Position | Volume |
|---------|----------|--------|
| [keyword] | #[X] | [X]/mo |
```

---

# Basic Mode (without DataForSEO)

When `integrations.dataforseo` is `false`, focus on qualitative analysis.

**Tell the user:**

> "I'll analyze your competitors using web research and manual analysis. For SEO metrics (traffic estimates, ranking keywords, backlinks), connect DataForSEO in Atelier → Integrations."

## Research Process (Basic Mode)

**For each competitor:**

### 1. Website Analysis

- Fetch and analyze homepage with WebFetch
- Check about page, pricing, product pages
- Review blog/content section

### 2. SEO Estimation (Manual)

- WebSearch for "[competitor] site:[competitor.com]" to estimate indexed pages
- Check their blog frequency manually
- Note content topics and formats
- Cannot provide: traffic estimates, keyword rankings, backlink data

### 3. Public Information

- WebSearch for recent news/press
- Social media presence
- Customer reviews
- Job postings (indicate growth areas)

## Output (Basic Mode)

Replace SEO metrics section with qualitative assessment:

```markdown
**Content & SEO (Estimated):**

- Blog frequency: ~[X] posts/month (based on dates observed)
- Content focus: [topics they write about]
- SEO presence: [Strong/Moderate/Weak] based on SERP visibility

_Note: For detailed SEO metrics (traffic, rankings, backlinks), connect DataForSEO._
```

---

## Analysis Areas (Both Modes)

### 1. Positioning & Messaging

- How they describe themselves
- Key value propositions
- Target audience signals
- Brand personality/voice

### 2. Website & Content

- Site structure and UX
- Content strategy (blog, resources)
- Lead magnets and CTAs
- Product/service pages

### 3. Pricing & Business Model

- Pricing tiers
- Business model signals
- Free vs. paid offerings
- Upsell paths

### 4. Strengths & Weaknesses

- What they do well
- Gaps in their approach
- Opportunities for you
- Threats to consider

---

## Output Template

```markdown
## Competitive Intelligence Report

**Date:** [Date]
**Competitors Analyzed:** [List]
**Your Company:** [From project context]
**Analysis Mode:** [Full/Basic]

---

## Executive Summary

[2-3 paragraph overview of key findings and recommendations]

---

## Competitor Profiles

### [Competitor 1]

**Overview:**

- Website: [URL]
- Positioning: [One-line description]
- Target Audience: [Who they serve]

**Messaging Analysis:**

- Headline: "[Their main headline]"
- Value Prop: [Key value propositions]
- Tone: [Voice/personality]

**Product/Service:**

- Offerings: [What they sell]
- Pricing: [If public]
- Differentiation: [Their unique angle]

**Content Strategy:**

- Blog frequency: [X posts/month]
- Content types: [Blog, podcast, video, etc.]
- Top topics: [What they write about]

**SEO Performance:** [Full Mode only, or qualitative in Basic Mode]

**Strengths:**

- [Strength 1]
- [Strength 2]

**Weaknesses:**

- [Weakness 1]
- [Weakness 2]

---

## Comparative Analysis

### Positioning Map

[How each competitor positions vs. you]

### Feature/Offering Comparison

| Feature   | You | Comp 1 | Comp 2 |
| --------- | --- | ------ | ------ |
| [Feature] | ✓/✗ | ✓/✗    | ✓/✗    |

### Pricing Comparison

| Tier | You | Comp 1 | Comp 2 |
| ---- | --- | ------ | ------ |

### Content Gap Analysis

**Topics they cover that you don't:**

- [Topic 1]
- [Topic 2]

> For detailed keyword-level gap analysis (rankings, volume, difficulty scores), use **content-gap-finder**.

---

## Strategic Recommendations

### Positioning Opportunities

[Where you can differentiate]

### Content Opportunities

[What to create]

### SEO Opportunities

[Keywords to target - detailed in Full Mode, general in Basic Mode]

### Threats to Address

[What to watch out for]

---

## Action Items

1. **Quick wins:** [This week]
2. **Short-term:** [This month]
3. **Long-term:** [This quarter]
```

---

## Output Quality

Before delivering:

- [ ] All requested competitors analyzed
- [ ] Data is current and accurate (or clearly marked as estimates)
- [ ] Insights are actionable
- [ ] Opportunities clearly identified
- [ ] Recommendations prioritized
- [ ] Comparison is objective
- [ ] In Basic Mode, upgrade path is mentioned for SEO data
