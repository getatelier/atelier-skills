---
name: atelier.content-gap-finder
description: 'When the user wants to find content gaps — keywords competitors rank for that they''re missing. Also use when the user mentions "content gaps," "competitor keywords," "what am I missing," "keyword gap analysis," or "topics competitors cover." Returns prioritized keyword opportunities. Input: competitor domains.'
category: Research
integrations:
  required: []
  optional: [dataforseo]
---

# Content Gap Finder

Discover what competitors rank for that you're missing.

**Output:** Prioritized list of content gaps with opportunity scores and recommendations.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use Full Mode
- If `dataforseo=false` → Use Basic Mode with WebSearch

---

## Step 2: Gather Inputs

### Required: Competitor Domains

Ask if not provided:

```
"Which competitors should I analyze?

Provide 1-3 competitor domains:
- Example: 'notion.so, coda.io, airtable.com'
- Example: 'hubspot.com, mailchimp.com'

Tip: Choose competitors who rank well for topics you care about."
```

### Optional: Your Domain

```
"What's your domain? (optional)

If provided, I'll identify gaps where they rank and you don't.
If not provided, I'll show their top keywords for you to evaluate."
```

### Optional: Focus Area

```
"Any specific topic focus? (optional)

Examples:
- 'Only content about pricing'
- 'Focus on tutorial content'
- 'Product comparison keywords'

Leave blank to analyze all content."
```

---

## Step 3: Load Project Context

Check the `Knowledge:` line in the `<atelier-context>` block.

If knowledge exists, use it to:

- Filter results by relevance to user's niche
- Identify which gaps align with user's audience
- Prioritize opportunities that fit brand

---

# Full Mode (with DataForSEO)

## Step 4a: Analyze Competitors with DataForSEO

### 4a.1: Competitor Ranked Keywords

For each competitor, use `mcp__dataforseo__dataforseo_labs_google_ranked_keywords`:

- target: [competitor domain]
- location_name: "United States"
- language_code: "en"
- limit: 100
- order_by: ["keyword_data.keyword_info.search_volume,desc"]
- filters: [["ranked_serp_element.serp_item.rank_group", "<=", 20]]

**Extract:**

- Keywords they rank for (top 20 positions)
- Their ranking position
- Search volume
- URL ranking

### 4a.2: Your Ranked Keywords (if domain provided)

Use same tool for user's domain to identify:

- Keywords you already rank for
- Your current positions

### 4a.3: Identify Gaps

Compare competitor keywords against your keywords:

- **True gaps:** They rank, you don't appear in top 100
- **Position gaps:** You both rank, but they're higher
- **Opportunity gaps:** They rank top 10, you rank 20+

### 4a.4: Enrich Gap Data

For top 50 gaps, use `mcp__dataforseo__dataforseo_labs_bulk_keyword_difficulty`:

- keywords: [gap keywords]
- location_name: "United States"
- language_code: "en"

And `mcp__dataforseo__dataforseo_labs_search_intent`:

- keywords: [gap keywords]
- language_code: "en"

### 4a.5: Competitor Comparison (Optional)

Use `mcp__dataforseo__dataforseo_labs_google_competitors_domain`:

- target: [user domain]
- location_name: "United States"
- language_code: "en"

To discover additional competitors and validate competitive landscape.

---

# Basic Mode (without DataForSEO)

## Step 4b: Analyze Competitors with WebSearch

**Tell the user:**

> "I'll analyze competitor content using web research. For comprehensive keyword data and exact rankings, connect DataForSEO in Atelier → Integrations."

### 4b.1: Discover Competitor Content

For each competitor, use WebSearch:

```
site:[competitor.com]
```

And:

```
"[competitor] blog"
"[competitor] resources"
"[competitor] guides"
```

### 4b.2: Identify Their Top Content

Use WebSearch to find what they rank for:

```
"[competitor]" [niche keyword]
[niche topic] site:[competitor.com]
```

### 4b.3: Check Your Coverage

For each discovered topic, use WebSearch:

```
[topic] site:[your-domain.com]
```

Identify:

- Topics they cover that you don't
- Topics where they rank higher

### 4b.4: Assess Opportunity

For each gap, use WebSearch:

```
[gap keyword]
```

Evaluate:

- Search result quality
- Competition level
- Your ability to compete

---

## Step 5: Score Gaps

### Gap Opportunity Score (0-10)

For each gap, calculate:

#### Volume Score (0-3 points)

| Monthly Searches | Score |
| ---------------- | ----- |
| 10,000+          | 3.0   |
| 5,000-10,000     | 2.5   |
| 1,000-5,000      | 2.0   |
| 500-1,000        | 1.0   |
| <500             | 0.5   |

#### Difficulty Score (0-3 points)

| Keyword Difficulty | Score |
| ------------------ | ----- |
| 0-30 (Easy)        | 3.0   |
| 31-50 (Medium)     | 2.0   |
| 51-70 (Hard)       | 1.0   |
| 71+ (Very Hard)    | 0.0   |

#### Competitor Position Score (0-2 points)

| Their Position | Score                 |
| -------------- | --------------------- |
| #1-3           | 2.0 (proven valuable) |
| #4-10          | 1.5                   |
| #11-20         | 1.0                   |
| #21+           | 0.5                   |

#### Relevance Score (0-2 points)

| Relevance to Your Niche | Score |
| ----------------------- | ----- |
| Core topic              | 2.0   |
| Related topic           | 1.0   |
| Tangential              | 0.5   |

**Gap Score = Volume + Difficulty + Position + Relevance** (max 10)

---

## Step 6: Categorize Gaps

### High-Priority Gaps

- Score 7+
- Competitor ranks top 10
- Achievable difficulty (<50)
- Core relevance
- **Action:** Create this content soon

### Quick Wins

- Lower volume but very low difficulty (<30)
- You can rank quickly
- **Action:** Fast content wins

### Strategic Gaps

- High volume, higher difficulty
- Important for positioning
- May need multiple pieces of content
- **Action:** Plan content series

### Position Improvements

- You rank, but they rank higher
- Update/improve existing content
- **Action:** Refresh and optimize

### Long-term Targets

- High difficulty (70+)
- Requires authority building
- **Action:** Note for future

---

## Step 7: Generate Report

```markdown
# Content Gap Analysis

**Date:** [timestamp]
**Your Domain:** [domain or "Not provided"]
**Competitors Analyzed:** [list]

---

## Executive Summary

| Metric                                | Value   |
| ------------------------------------- | ------- |
| Total gaps found                      | [X]     |
| High-priority gaps                    | [X]     |
| Quick wins                            | [X]     |
| Estimated monthly traffic opportunity | [X,XXX] |

---

## Top 10 Content Gaps

### #1: "[Keyword]"

| Metric           | Value    |
| ---------------- | -------- |
| Gap Score        | [X.X]/10 |
| Monthly Searches | [X,XXX]  |
| Difficulty       | [XX]/100 |
| Intent           | [type]   |

**Competitor Rankings:**
| Competitor | Position | URL |
|------------|----------|-----|
| [competitor 1] | #[X] | [url] |
| [competitor 2] | #[X] | [url] |

**Your Status:** [Not ranking / Ranking #XX]

**Recommendation:** [Specific content suggestion]

---

### #2: "[Keyword]"

[Same format]

---

[Continue for top 10]

---

## Gap Categories

### High-Priority Gaps (Create Soon)

| Keyword   | Volume  | Difficulty | Competitor Rank | Score |
| --------- | ------- | ---------- | --------------- | ----- |
| [keyword] | [X,XXX] | [XX]       | #[X]            | [X.X] |
| [keyword] | [X,XXX] | [XX]       | #[X]            | [X.X] |
| [keyword] | [X,XXX] | [XX]       | #[X]            | [X.X] |

---

### Quick Wins (Low Difficulty)

| Keyword   | Volume | Difficulty | Competitor Rank | Score |
| --------- | ------ | ---------- | --------------- | ----- |
| [keyword] | [XXX]  | [XX]       | #[X]            | [X.X] |
| [keyword] | [XXX]  | [XX]       | #[X]            | [X.X] |

---

### Position Improvements (You Rank Lower)

| Keyword   | Your Rank | Their Rank | Volume  | Action          |
| --------- | --------- | ---------- | ------- | --------------- |
| [keyword] | #[XX]     | #[X]       | [X,XXX] | [Update/Expand] |
| [keyword] | #[XX]     | #[X]       | [X,XXX] | [Update/Expand] |

---

### Strategic Gaps (Higher Difficulty)

| Keyword   | Volume  | Difficulty | Why Strategic |
| --------- | ------- | ---------- | ------------- |
| [keyword] | [X,XXX] | [XX]       | [reason]      |
| [keyword] | [X,XXX] | [XX]       | [reason]      |

---

## Competitor Insights

> For full competitive profiles (positioning, messaging, pricing, SWOT), use **competitor-intel**.

Per-competitor keyword strengths are summarized in the gap tables above.

---

## Content Recommendations

Based on gap analysis, prioritize creating:

### Immediate (Next 2 weeks)

1. **[Content title]**
   - Target: "[keyword]"
   - Why: [reason - volume, difficulty, competitor proof]
   - Format: [blog/guide/tool/comparison]

2. **[Content title]**
   - Target: "[keyword]"
   - Why: [reason]
   - Format: [type]

### Short-term (Next month)

3. **[Content title]**
   - Target: "[keyword]"
   - Why: [reason]

4. **[Content title]**
   - Target: "[keyword]"
   - Why: [reason]

### Strategic (Next quarter)

5. **[Content series or pillar page]**
   - Targets: [multiple keywords]
   - Why: [strategic reason]

---

## Summary

| Priority              | Count   | Est. Monthly Traffic |
| --------------------- | ------- | -------------------- |
| High-priority         | [X]     | [X,XXX]              |
| Quick wins            | [X]     | [X,XXX]              |
| Position improvements | [X]     | [X,XXX]              |
| Strategic             | [X]     | [X,XXX]              |
| **Total**             | **[X]** | **[X,XXX]**          |

---

## Data Sources

- Competitors analyzed: [list]
- Mode: [Full/Basic]
- Date: [timestamp]

---

_Use `/demand-checker [keyword]` to validate specific gaps before creating content._
```

---

## Important Notes

### DO:

- Analyze 1-3 competitors (more is noise)
- Prioritize by opportunity score
- Include competitor URLs for reference
- Suggest specific content to create
- Consider user's domain authority

### DON'T:

- List 100+ keywords without prioritization
- Ignore difficulty (can't rank for everything)
- Recommend content outside user's niche
- Forget position improvement opportunities

### What This Provides:

- Keywords competitors rank for
- Gaps where you're missing
- Prioritized content opportunities
- Competitor content insights

### What This Does NOT Provide:

- Full competitive strategy
- Backlink analysis
- Technical SEO audit

For trend discovery, use `/trend-scout`.
For idea validation, use `/demand-checker`.
