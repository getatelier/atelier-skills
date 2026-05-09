---
name: atelier.audience-insights
description: When the user wants to understand who their audience is or validate audience assumptions. Also use when the user mentions "audience research," "demographics," "who searches for," "target audience," "buyer persona data," or "audience behavior." Returns age, gender, interests data from search behavior analysis.
category: Research
integrations:
  required: []
  optional: [dataforseo]
---

# Audience Insights

Understand who is actually searching for your topics.

**Output:** Demographic profile of searchers with behavioral insights and persona validation.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use Full Mode
- If `dataforseo=false` → Use Basic Mode with WebSearch

---

## Step 2: Gather Inputs

### Option A: Use Project Knowledge

Check the `Knowledge:` line in the `<atelier-context>` block.

If knowledge exists, extract:

- Existing audience assumptions
- Target keywords/topics
- Niche definition

### Option B: Ask User

If no project knowledge or user wants specific analysis:

```
"What topic or niche should I analyze?

Examples:
- 'remote work productivity'
- 'sustainable fashion'
- 'B2B SaaS marketing'
- 'personal finance for millennials'

Or provide specific keywords:
- 'project management software'
- 'vegan recipes'
- 'home workout equipment'"
```

---

## Step 3: Generate Analysis Keywords

From the topic/niche, generate 5-10 keywords that represent user search behavior:

**Include mix of:**

- Broad topic keywords: `[topic]`
- Problem keywords: `how to [solve problem]`
- Product keywords: `best [solution] for [audience]`
- Comparison keywords: `[solution] vs [alternative]`

**Example for "remote work productivity":**

```
- "remote work tools"
- "work from home tips"
- "how to stay productive working from home"
- "best project management software"
- "remote team communication"
- "home office setup ideas"
```

---

# Full Mode (with DataForSEO)

## Step 4a: Gather Demographics with DataForSEO

### 4a.1: Search Demographics

Use `mcp__dataforseo__keywords_data_google_trends_demography`:

- keywords: [analysis keywords]
- location_name: "United States"
- language_name: "English"

**Extract:**

- Age distribution (18-24, 25-34, 35-44, 45-54, 55-64, 65+)
- Gender distribution (male/female)

### 4a.2: Geographic Interest

Use `mcp__dataforseo__keywords_data_google_trends_explore`:

- keywords: [analysis keywords]
- location_name: "United States"
- language_code: "en"
- item_types: ["google_trends_map"]

**Extract:**

- Regional interest (by state/region)
- Urban vs rural patterns
- Top metros

### 4a.3: Related Interests

Use `mcp__dataforseo__keywords_data_google_trends_explore`:

- keywords: [analysis keywords]
- location_name: "United States"
- language_code: "en"
- item_types: ["google_trends_queries_list"]

**Extract:**

- Related queries (what else they search)
- Rising queries (emerging interests)
- Topic associations

### 4a.4: Search Behavior Patterns

Use `mcp__dataforseo__dataforseo_labs_google_keyword_suggestions`:

- keyword: [primary keyword]
- location_name: "United States"
- language_code: "en"
- limit: 50

**Extract:**

- Question patterns (what they ask)
- Modifier patterns (how they refine searches)
- Intent signals

### 4a.5: Temporal Patterns

Use `mcp__dataforseo__keywords_data_google_trends_explore`:

- keywords: [analysis keywords]
- location_name: "United States"
- language_code: "en"
- time_range: "past_12_months"
- item_types: ["google_trends_graph"]

**Extract:**

- Day of week patterns
- Seasonal patterns
- Time of day (if available)

---

# Basic Mode (without DataForSEO)

## Step 4b: Research Demographics with WebSearch

**Tell the user:**

> "I'll research audience demographics using available sources. For precise demographic data, connect DataForSEO in Atelier → Integrations."

### 4b.1: Industry Demographics

Use WebSearch:

```
"[topic] demographics"
"[topic] audience statistics"
"who uses [product/service]"
"[topic] user research"
```

### 4b.2: Platform Demographics

Use WebSearch:

```
"[topic] reddit demographics"
"[topic] community profile"
"[niche] customer avatar"
```

### 4b.3: Survey Data

Use WebSearch:

```
"[industry] survey 2024"
"[topic] market research report"
"[niche] consumer behavior study"
```

### 4b.4: Community Research

Use WebSearch to find and analyze:

```
"[topic] reddit"
"[topic] facebook groups"
"[topic] community forum"
```

Observe:

- Language patterns
- Common questions
- Pain points discussed
- Self-identification

---

## Step 5: Build Audience Profile

### Demographic Summary

| Dimension | Primary           | Secondary         |
| --------- | ----------------- | ----------------- |
| Age       | [dominant range]  | [secondary range] |
| Gender    | [% split]         |                   |
| Location  | [top regions]     |                   |
| Income    | [estimated range] |                   |

### Psychographic Summary

| Dimension   | Insights                         |
| ----------- | -------------------------------- |
| Goals       | [what they want to achieve]      |
| Pain points | [frustrations they express]      |
| Values      | [what matters to them]           |
| Interests   | [related topics they care about] |

### Behavioral Summary

| Dimension          | Pattern                         |
| ------------------ | ------------------------------- |
| Search timing      | [when they search]              |
| Device preference  | [mobile/desktop signals]        |
| Content preference | [video/text/tools]              |
| Purchase behavior  | [researcher/impulse/comparison] |

---

## Step 6: Validate Against Assumptions

If project knowledge includes audience assumptions, compare:

| Assumption     | Data Says | Match? |
| -------------- | --------- | ------ |
| [assumption 1] | [finding] | ✅/❌  |
| [assumption 2] | [finding] | ✅/❌  |
| [assumption 3] | [finding] | ✅/❌  |

**Key differences to address:**

- [Difference 1 and implications]
- [Difference 2 and implications]

---

## Step 7: Generate Report

```markdown
# Audience Insights: [Topic/Niche]

**Date:** [timestamp]
**Project:** [project name if available]
**Keywords Analyzed:** [count]

---

## Who Is Searching?

### Age Distribution

| Age Range | Percentage | Index vs Avg      |
| --------- | ---------- | ----------------- |
| 18-24     | [XX]%      | [above/below avg] |
| 25-34     | [XX]%      | [above/below avg] |
| 35-44     | [XX]%      | [above/below avg] |
| 45-54     | [XX]%      | [above/below avg] |
| 55-64     | [XX]%      | [above/below avg] |
| 65+       | [XX]%      | [above/below avg] |

**Primary audience:** [age range] ([XX]% of searches)

**Insight:** [What this means for content/product]

---

### Gender Distribution

| Gender | Percentage |
| ------ | ---------- |
| Male   | [XX]%      |
| Female | [XX]%      |

**Insight:** [What this means, if skewed]

---

### Geographic Distribution

**Top Regions:**

1. [Region 1] - [XX]% interest
2. [Region 2] - [XX]% interest
3. [Region 3] - [XX]% interest

**Urban/Rural:** [Pattern if discernible]

**Insight:** [Geographic targeting implications]

---

## What Do They Care About?

### Related Interests

People searching for [topic] also search for:

| Related Topic | Relevance | Opportunity                 |
| ------------- | --------- | --------------------------- |
| [topic 1]     | High      | [cross-content opportunity] |
| [topic 2]     | High      | [partnership opportunity]   |
| [topic 3]     | Medium    | [adjacent content]          |
| [topic 4]     | Medium    | [audience overlap]          |

---

### Rising Interests

Emerging topics in this audience:

| Rising Topic | Growth | Implication   |
| ------------ | ------ | ------------- |
| [topic 1]    | +[XX]% | [opportunity] |
| [topic 2]    | +[XX]% | [opportunity] |

---

### Questions They Ask

Common question patterns:

1. **"How to [X]?"** - [XX]% of searches
   - Indicates: [need for tutorials/guides]

2. **"Best [X] for [Y]?"** - [XX]% of searches
   - Indicates: [comparison/review content need]

3. **"[X] vs [Y]?"** - [XX]% of searches
   - Indicates: [decision-stage content need]

---

## How Do They Behave?

### Search Timing

| Pattern    | Finding      |
| ---------- | ------------ |
| Peak days  | [days]       |
| Peak hours | [time range] |
| Seasonal   | [pattern]    |

**Implication:** [When to publish/promote]

---

### Search Intent Breakdown

| Intent        | Percentage | Content Type Needed           |
| ------------- | ---------- | ----------------------------- |
| Informational | [XX]%      | Guides, tutorials, explainers |
| Commercial    | [XX]%      | Comparisons, reviews, lists   |
| Transactional | [XX]%      | Product pages, pricing, demos |
| Navigational  | [XX]%      | Brand content, landing pages  |

---

## Audience Persona

Based on data, your primary audience is:

### "[Persona Name]"

**Demographics:**

- Age: [range]
- Gender: [predominant or balanced]
- Location: [primary regions]

**Psychographics:**

- **Goals:** [what they want]
- **Frustrations:** [pain points from search patterns]
- **Values:** [inferred from interests]

**Behavior:**

- Searches on [days/times]
- Prefers [content type]
- At [stage] of buyer journey

**How to reach them:**

- [Channel recommendation 1]
- [Channel recommendation 2]
- [Content type recommendation]

---

## Assumption Validation

[If project knowledge exists with audience assumptions]

| Your Assumption  | Data Finding | Status        |
| ---------------- | ------------ | ------------- |
| "[assumption 1]" | [finding]    | ✅ Confirmed  |
| "[assumption 2]" | [finding]    | ⚠️ Partially  |
| "[assumption 3]" | [finding]    | ❌ Reconsider |

### Recommended Adjustments

1. **[Adjustment 1]:** [Why and how]
2. **[Adjustment 2]:** [Why and how]

---

## Actionable Recommendations

### Content Strategy

Based on audience insights:

1. **[Recommendation 1]**
   - Why: [data support]
   - How: [specific action]

2. **[Recommendation 2]**
   - Why: [data support]
   - How: [specific action]

### Messaging

Speak to:

- **Pain point:** [specific frustration]
- **Goal:** [what they want to achieve]
- **Language:** [tone/vocabulary insights]

### Timing

- Publish: [best days/times]
- Promote: [when audience is active]
- Plan for: [seasonal peaks]

---

## Summary

| Insight           | Finding         |
| ----------------- | --------------- |
| Primary age       | [range]         |
| Gender split      | [ratio]         |
| Top region        | [location]      |
| Peak interest     | [related topic] |
| Best content type | [format]        |
| Best timing       | [when]          |

---

## Data Sources

- Keywords analyzed: [list]
- Mode: [Full/Basic]
- Data freshness: [date]

---

_Use `/demand-checker` to validate specific content ideas for this audience._
_Use `/trend-scout` to find trending topics for this audience._
```

---

## Important Notes

### DO:

- Use multiple keywords for robust data
- Compare against existing assumptions
- Provide actionable recommendations
- Note data limitations in Basic Mode
- Include timing/behavioral insights

### DON'T:

- Over-interpret small sample sizes
- Ignore secondary audiences
- Make assumptions without data
- Forget regional differences

### What This Provides:

- Demographic breakdown of searchers
- Behavioral patterns
- Interest associations
- Persona validation

### What This Does NOT Provide:

- Customer interview insights
- Purchase data
- Conversion behavior
- Competitive audience analysis

For content opportunities, use `/trend-scout`.
For competitive gaps, use `/content-gap-finder`.
