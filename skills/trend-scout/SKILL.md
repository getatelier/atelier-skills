---
name: atelier.trend-scout
description: When the user wants to find trending topics, rising keywords, or content opportunities in their niche. Also use when the user mentions "trending topics," "what's trending," "rising keywords," "seasonal content," "content opportunities," or "what should I write about." Returns trending topics with search volume data and seasonal patterns. For visual/design trends, see creative-trend-scout.
category: Research
integrations:
  required: []
  optional: [dataforseo]
---

# Trend Scout

Discover what's trending in your space so you can create for it.

**Output:** Prioritized list of trending topics and keywords with opportunity scores.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use Full Mode
- If `dataforseo=false` → Use Basic Mode with WebSearch

---

## Step 2: Load Project Context

Check the `Knowledge:` line in the `<atelier-context>` block.

**If knowledge exists**, read knowledge files to understand:

- **Niche/Industry**: What space is the user in?
- **Audience**: Who are they creating for?
- **Existing content**: What have they already covered?
- **Brand voice**: What tone fits?

**If no project knowledge**, ask:

```
"To find relevant trends, I need to understand your niche.

What industry or topic area should I explore?

Examples:
- 'Remote work productivity tools'
- 'Sustainable fashion for millennials'
- 'B2B SaaS for HR teams'
- 'Personal finance for freelancers'"
```

---

## Step 3: Generate Seed Keywords

From project context, generate 3-5 seed keywords that represent the user's niche.

**Example for "Remote work productivity":**

```
- "remote work tools"
- "work from home productivity"
- "remote team management"
- "async collaboration"
- "home office setup"
```

---

# Full Mode (with DataForSEO)

## Step 4a: Discover Trends with DataForSEO

### 4a.1: Google Trends Exploration

Use `mcp__dataforseo__keywords_data_google_trends_explore`:

- keywords: [seed keywords]
- location_name: "United States"
- language_code: "en"
- time_range: "past_12_months"

**Extract:**

- Interest over time (rising, stable, declining)
- Related queries (rising)
- Breakout topics (>5000% growth)
- Seasonal patterns

### 4a.2: Keyword Suggestions

For each seed keyword, use `mcp__dataforseo__dataforseo_labs_google_keyword_suggestions`:

- keyword: [seed keyword]
- location_name: "United States"
- language_code: "en"
- limit: 50
- order_by: ["keyword_info.search_volume,desc"]

**Extract:**

- High-volume related keywords
- Long-tail variations
- Question-based keywords

### 4a.3: Historical Trend Data

Use `mcp__dataforseo__dataforseo_labs_google_historical_search_volume`:

- keywords: [top 20 discovered keywords]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Month-over-month growth rate
- Year-over-year comparison
- Identify keywords with upward trajectory

### 4a.4: Keyword Difficulty

Use `mcp__dataforseo__dataforseo_labs_bulk_keyword_difficulty`:

- keywords: [top keywords]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Difficulty scores to find achievable opportunities

### 4a.5: Search Intent

Use `mcp__dataforseo__dataforseo_labs_search_intent`:

- keywords: [top keywords]
- language_code: "en"

**Extract:**

- Intent classification for content type recommendations

---

# Basic Mode (without DataForSEO)

## Step 4b: Discover Trends with WebSearch

**Tell the user:**

> "I'll find trending topics using web research. For precise trend data and growth metrics, connect DataForSEO in Atelier → Integrations."

### 4b.1: Trending Topics Research

Use WebSearch:

```
"[niche] trends 2025"
"[niche] what's new"
"emerging [niche] topics"
"[niche] predictions"
```

### 4b.2: Rising Questions

Use WebSearch:

```
"[niche] questions people ask"
"[niche] reddit questions"
"[niche] common problems"
```

### 4b.3: Seasonal Opportunities

Use WebSearch:

```
"[niche] seasonal trends"
"[niche] [upcoming month/quarter]"
```

### 4b.4: Competition Check

For each discovered topic, use WebSearch:

```
"[topic]"
```

Assess:

- How many quality results exist?
- Are there content gaps?
- Major brands vs indie creators?

---

## Step 5: Score Opportunities

### Opportunity Score (0-10)

For each discovered keyword/topic, calculate:

#### Trend Score (0-4 points)

| Growth Pattern          | Score |
| ----------------------- | ----- |
| Breakout (>100% growth) | 4.0   |
| Rising (20-100% growth) | 3.0   |
| Growing (5-20% growth)  | 2.0   |
| Stable (±5%)            | 1.0   |
| Declining               | 0.0   |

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

**Opportunity Score = Trend + Volume + Difficulty** (max 10)

---

## Step 6: Categorize Findings

Group opportunities into actionable categories:

### Quick Wins

- High opportunity score (7+)
- Low difficulty (<40)
- Good volume (1,000+)
- **Action:** Create this content soon

### Rising Stars

- Strong trend growth (20%+)
- Moderate difficulty
- Growing volume
- **Action:** Get in early before competition increases

### Seasonal Opportunities

- Clear seasonal pattern
- Peak timing identified
- **Action:** Plan content calendar around peak

### Long-tail Gems

- Lower volume but very low difficulty
- Specific intent
- **Action:** Create targeted, specific content

### Watch List

- Interesting but not actionable yet
- High difficulty or unclear intent
- **Action:** Monitor for changes

---

## Step 7: Generate Report

```markdown
# Trend Scout: [Niche/Industry]

**Date:** [timestamp]
**Project:** [project name if available]

---

## Top Opportunities

### #1: [Keyword/Topic]

| Metric            | Value       |
| ----------------- | ----------- |
| Opportunity Score | [X.X]/10    |
| Monthly Searches  | [X,XXX]     |
| Difficulty        | [XX]/100    |
| Trend             | [Rising X%] |
| Intent            | [type]      |

**Why it's hot:** [1-2 sentences explaining the opportunity]

**Content angle:** [Suggested approach]

---

### #2: [Keyword/Topic]

[Same format]

---

### #3: [Keyword/Topic]

[Same format]

---

## Quick Wins (Create Now)

| Keyword   | Volume  | Difficulty | Trend | Score |
| --------- | ------- | ---------- | ----- | ----- |
| [keyword] | [X,XXX] | [XX]       | [+X%] | [X.X] |
| [keyword] | [X,XXX] | [XX]       | [+X%] | [X.X] |
| [keyword] | [X,XXX] | [XX]       | [+X%] | [X.X] |

---

## Rising Stars (Get in Early)

| Keyword   | Volume  | Difficulty | Trend | Score |
| --------- | ------- | ---------- | ----- | ----- |
| [keyword] | [X,XXX] | [XX]       | [+X%] | [X.X] |
| [keyword] | [X,XXX] | [XX]       | [+X%] | [X.X] |

---

## Seasonal Opportunities

| Keyword   | Peak Month | Volume at Peak | Lead Time |
| --------- | ---------- | -------------- | --------- |
| [keyword] | [Month]    | [X,XXX]        | [X weeks] |
| [keyword] | [Month]    | [X,XXX]        | [X weeks] |

**Upcoming:** [Note any opportunities in the next 1-3 months]

---

## Long-tail Gems

| Keyword   | Volume | Difficulty | Why It's Good |
| --------- | ------ | ---------- | ------------- |
| [keyword] | [XXX]  | [XX]       | [reason]      |
| [keyword] | [XXX]  | [XX]       | [reason]      |

---

## Content Ideas

Based on trends, consider creating:

1. **[Content title idea]**
   - Target keyword: [keyword]
   - Format: [blog/video/guide/tool]
   - Why now: [timing reason]

2. **[Content title idea]**
   - Target keyword: [keyword]
   - Format: [blog/video/guide/tool]
   - Why now: [timing reason]

3. **[Content title idea]**
   - Target keyword: [keyword]
   - Format: [blog/video/guide/tool]
   - Why now: [timing reason]

---

## Watch List

Topics to monitor (not actionable yet):

| Topic   | Why Watching | Check Back  |
| ------- | ------------ | ----------- |
| [topic] | [reason]     | [timeframe] |

---

## Summary

- **Total opportunities found:** [X]
- **Quick wins:** [X]
- **Rising stars:** [X]
- **Seasonal:** [X]
- **Data freshness:** [date]
- **Mode:** [Full/Basic]

---

_Run `/demand-checker [topic]` to validate specific ideas from this list._
```

---

## Important Notes

### DO:

- Use project knowledge for relevance
- Prioritize by opportunity score
- Include timing recommendations
- Suggest specific content angles
- Connect to next actions

### DON'T:

- Overwhelm with 100+ keywords
- Ignore difficulty (volume alone isn't enough)
- Miss seasonal timing
- Forget to categorize findings

### What This Provides:

- Trending topics in your niche
- Prioritized opportunities
- Timing recommendations
- Content ideas

### What This Does NOT Provide:

- Competitive analysis depth
- Full content strategy
- Demand validation for specific ideas

For specific idea validation, use `/demand-checker`.
For competitor analysis, use `/content-gap-finder`.
