---
name: atelier.demand-checker
description: When the user wants a quick check on whether people are searching for a topic, keyword, or product idea. Also use when the user mentions "search volume," "keyword demand," "is anyone searching for," "search interest," or "keyword research." Returns search volume, difficulty, intent, and go/no-go recommendation. For full business validation, see business-validator.
category: Research
integrations:
  required: []
  optional: [dataforseo]
---

# Demand Checker

Quick validation to answer: **"Is anyone actually searching for this?"**

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use Full Mode
- If `dataforseo=false` → Use Basic Mode with WebSearch

---

## Step 2: Understand the Idea

Ask the user if not provided:

```
"What's the idea you want to validate?

Examples:
- A feature: 'AI-powered image cropping for social media'
- A content topic: 'Guide to remote team management'
- A marketing angle: 'Eco-friendly packaging for e-commerce'
- A product: 'Notion template for freelance invoicing'"
```

**Extract from the idea:**

- **Core concept**: What is it?
- **Target audience**: Who would search for this?
- **Primary keywords**: 5-7 search terms people would use

---

## Step 3: Generate Keywords

From the idea, generate 5-7 keywords that potential users would search for.

**Keyword types to include:**

- Direct search: `[concept] tool`, `[concept] app`
- Problem search: `how to [solve problem]`
- Alternative search: `[concept] alternative`, `best [concept]`
- Comparison: `[concept] vs [competitor]`

**Example for "AI image cropping for social media":**

```
- "ai image cropper"
- "auto crop images for instagram"
- "social media image resizer"
- "ai photo cropping tool"
- "resize images for social media"
```

---

# Full Mode (with DataForSEO)

## Step 4a: Research with DataForSEO

Run these tools to gather data:

### 4a.1: Keyword Overview

Use `mcp__dataforseo__dataforseo_labs_google_keyword_overview`:

- keywords: [array of 5-7 keywords]
- location_name: "United States"
- language_code: "en"
- include_clickstream_data: true

**Extract:**

- Monthly search volume (sum across keywords)
- Average CPC (commercial intent indicator)
- Competition level
- Trend direction

### 4a.2: Keyword Difficulty

Use `mcp__dataforseo__dataforseo_labs_bulk_keyword_difficulty`:

- keywords: [same array]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Difficulty score for each keyword (0-100)
- Count of keywords by difficulty bracket

### 4a.3: Search Intent

Use `mcp__dataforseo__dataforseo_labs_search_intent`:

- keywords: [same array]
- language_code: "en"

**Extract:**

- Intent breakdown: Commercial, Transactional, Informational, Navigational

### 4a.4: Keyword Suggestions (Optional)

If primary keywords have low volume, expand with:

Use `mcp__dataforseo__dataforseo_labs_google_keyword_suggestions`:

- keyword: [primary keyword]
- location_name: "United States"
- language_code: "en"
- limit: 20

---

# Basic Mode (without DataForSEO)

## Step 4b: Research with WebSearch

**Tell the user:**

> "I'll validate demand using web research. For precise metrics (exact search volume, difficulty scores), connect DataForSEO in Atelier → Integrations."

### 4b.1: Search Volume Estimation

Use WebSearch:

```
"[primary keyword] search volume"
"[primary keyword] monthly searches"
```

Look for:

- Volume estimates from SEO blogs/tools
- Google Trends data
- Forum discussions about demand

### 4b.2: Competition Assessment

Use WebSearch:

```
"[primary keyword]"
"best [concept] tools"
"[concept] alternatives"
```

Analyze:

- Number of results
- Quality of top-ranking content
- Presence of major brands vs indie tools
- Ad presence (indicates commercial value)

### 4b.3: Intent Analysis

From search results, manually assess:

- Are results product pages (transactional)?
- Are results guides/tutorials (informational)?
- Are results comparison posts (commercial)?

### 4b.4: Trend Direction

Use WebSearch:

```
"[concept] trend 2025"
"[concept] growing"
```

Or check Google Trends manually if needed.

---

## Step 5: Calculate Demand Score

### Scoring Rubric (0-5 scale)

#### Search Volume Score (0-2 points)

| Monthly Searches | Score |
| ---------------- | ----- |
| 10,000+          | 2.0   |
| 5,000-10,000     | 1.5   |
| 1,000-5,000      | 1.0   |
| 500-1,000        | 0.5   |
| <500             | 0.0   |

**Modifier:** +0.3 if CPC > $5 (high commercial value)

#### Difficulty Score (0-2 points)

| Avg Keyword Difficulty | Score |
| ---------------------- | ----- |
| 0-30 (Easy)            | 2.0   |
| 31-50 (Medium)         | 1.5   |
| 51-70 (Hard)           | 1.0   |
| 71-85 (Very Hard)      | 0.5   |
| 86-100 (Extreme)       | 0.0   |

#### Intent Match Score (0-1 point)

| Intent Match                           | Score |
| -------------------------------------- | ----- |
| 70%+ commercial/transactional          | 1.0   |
| 50-70% commercial/transactional        | 0.7   |
| 30-50% commercial/transactional        | 0.4   |
| <30% commercial (mostly informational) | 0.2   |

**Total Demand Score = Volume + Difficulty + Intent** (max 5.0)

---

## Step 6: Generate Report

```markdown
# Demand Check: [Idea Name]

**Date:** [timestamp]
**Time:** ~[X] minutes

---

## Demand Score: [X.X] / 5.0

**Verdict:** [STRONG DEMAND | MODERATE DEMAND | WEAK DEMAND | NO DEMAND]

---

## Summary

| Metric            | Value                     | Assessment                 |
| ----------------- | ------------------------- | -------------------------- |
| Monthly searches  | [X,XXX]                   | [Good/Low/Very Low]        |
| Avg. difficulty   | [XX]/100                  | [Easy/Medium/Hard]         |
| Commercial intent | [XX]%                     | [Strong/Moderate/Weak]     |
| Trend             | [Rising/Stable/Declining] | [Positive/Neutral/Concern] |

---

## Keyword Analysis

### Primary Keywords

| Keyword     | Volume  | Difficulty | Intent |
| ----------- | ------- | ---------- | ------ |
| [keyword 1] | [X,XXX] | [XX]       | [type] |
| [keyword 2] | [X,XXX] | [XX]       | [type] |
| [keyword 3] | [X,XXX] | [XX]       | [type] |

### Best Opportunities

1. **"[keyword]"** - [XXX] searches, difficulty [XX] - [why it's good]
2. **"[keyword]"** - [XXX] searches, difficulty [XX] - [why it's good]

### Concerns

- [Concern 1 with data]
- [Concern 2 with data]

---

## Verdict & Recommendation

### [If score 4.0-5.0]: STRONG DEMAND

People are actively searching for this. The market exists.

**Recommendation:** Proceed with confidence. Consider:

- [Specific next step based on idea type]
- [Content angle or feature priority]

### [If score 3.0-3.9]: MODERATE DEMAND

There's interest, but [caveat based on data].

**Recommendation:** Proceed with validation. Consider:

- Testing with a landing page first
- [Specific angle to improve chances]

### [If score 2.0-2.9]: WEAK DEMAND

Limited search activity. Could indicate:

- Niche market (small but dedicated)
- Problem not yet widely recognized
- Wrong keywords (try rephrasing)

**Recommendation:** [Pivot suggestion or validation approach]

### [If score <2.0]: NO DEMAND

Insufficient evidence of people searching for this.

**Recommendation:** Don't proceed as-is. Consider:

- Different angle: [suggestion]
- Different audience: [suggestion]
- Or move to next idea

---

## Data Sources

- [List tools/searches used]
- Mode: [Full/Basic]

---

_Demand check complete. This validates search interest only — not willingness to pay or competitive feasibility._
```

---

## Quick Reference

| Score   | Verdict         | Action                  |
| ------- | --------------- | ----------------------- |
| 4.0-5.0 | STRONG DEMAND   | Proceed confidently     |
| 3.0-3.9 | MODERATE DEMAND | Proceed with validation |
| 2.0-2.9 | WEAK DEMAND     | Consider pivot          |
| <2.0    | NO DEMAND       | Don't proceed as-is     |

---

## Important Notes

### DO:

- Complete in 5-10 minutes (speed matters)
- Be honest about weak signals
- Suggest pivots when demand is low
- Cite actual numbers (volume, difficulty)

### DON'T:

- Spend more than 10 minutes
- Confuse search demand with willingness to pay
- Ignore high difficulty even with good volume
- Make up data — use "estimated" for Basic Mode

### What This Validates:

- People are searching for this topic/solution

### What This Does NOT Validate:

- Willingness to pay
- Competitive landscape depth
- Best go-to-market strategy
- Feature prioritization

For comprehensive validation, use `/business-validator`.
