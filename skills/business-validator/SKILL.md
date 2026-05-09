---
name: atelier.business-validator
description: When the user wants to validate a new business idea, product concept, or side project before building. Also use when the user mentions "validate my idea," "is this viable," "market opportunity," "should I build this," "business case," or "idea validation." Returns search demand analysis, competition landscape, and go-to-market strategy. For validating search demand alone, see demand-checker.
category: Research
integrations:
  required: []
  optional: [dataforseo]
---

# Business Validator

Comprehensive validation to answer: **"Is this business worth building?"**

**Time:** 30-45 minutes
**Output:** Full validation scorecard with go-to-market strategy

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `dataforseo=true` → DataForSEO available, use Full Mode (comprehensive data)
- If `dataforseo=false` → Use Basic Mode with WebSearch (estimates)

---

## Step 2: Parse the Business Idea

Ask if not provided:

```
"What business idea do you want to validate?

Be specific about:
- What problem it solves
- Who it's for
- What you'd build

Examples:
- 'SaaS tool that converts Notion pages to Markdown for developers'
- 'Marketplace connecting event planners with local vendors'
- 'Chrome extension to export LinkedIn connections to CSV'
- 'Course teaching freelancers how to price their services'"
```

**Extract from the idea:**

| Element               | Description                               |
| --------------------- | ----------------------------------------- |
| **Core problem**      | What pain point does this solve?          |
| **Target customer**   | Who specifically needs this?              |
| **Solution approach** | What would be built?                      |
| **Business model**    | SaaS, marketplace, one-time, course, etc. |
| **Primary keywords**  | 10-15 search terms people would use       |

---

## Step 3: Validation Framework

Score the idea across **5 criteria** (weighted):

| Criterion              | Weight | What It Measures                        |
| ---------------------- | ------ | --------------------------------------- |
| Search Demand          | 25%    | Are people actively searching for this? |
| Distribution Potential | 25%    | Can you reach customers affordably?     |
| Organic Growth         | 20%    | Will it grow without paid acquisition?  |
| Automation Level       | 15%    | Can it run with minimal manual work?    |
| Willingness to Pay     | 15%    | Will customers pay? How much?           |

---

# Full Mode (with DataForSEO)

## Step 4a: Research with DataForSEO

### 4a.1: Search Demand Analysis

**Keyword Overview:**
Use `mcp__dataforseo__dataforseo_labs_google_keyword_overview`:

- keywords: [10-15 primary keywords]
- location_name: "United States"
- language_code: "en"
- include_clickstream_data: true

**Extract:**

- Total monthly search volume
- Average CPC (commercial intent)
- Competition level
- Trend direction

**Keyword Suggestions:**
Use `mcp__dataforseo__dataforseo_labs_google_keyword_suggestions`:

- keyword: [main keyword]
- location_name: "United States"
- language_code: "en"
- limit: 100

**Extract:**

- Long-tail variations
- Question keywords
- Related opportunities

**Historical Trends:**
Use `mcp__dataforseo__dataforseo_labs_google_historical_search_volume`:

- keywords: [top keywords]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Growth rate (YoY)
- Seasonal patterns
- Trend direction

---

### 4a.2: Distribution & SEO Feasibility

**Keyword Difficulty:**
Use `mcp__dataforseo__dataforseo_labs_bulk_keyword_difficulty`:

- keywords: [all keywords]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Difficulty distribution (easy/medium/hard)
- Achievable keywords count
- Primary keyword difficulty

**SERP Analysis:**
Use `mcp__dataforseo__serp_google_organic_live_advanced`:

- keyword: [main keyword]
- location_name: "United States"
- language_code: "en"
- depth: 20

**Extract:**

- Who's ranking (brands vs indie)
- Content types ranking
- Featured snippets
- Ad presence

**Search Intent:**
Use `mcp__dataforseo__dataforseo_labs_search_intent`:

- keywords: [top keywords]
- language_code: "en"

**Extract:**

- Intent breakdown
- Commercial vs informational ratio

---

### 4a.3: Competitive Intelligence

**Competitor Rankings:**
For top 3 competitors from SERP, use `mcp__dataforseo__dataforseo_labs_google_ranked_keywords`:

- target: [competitor domain]
- location_name: "United States"
- language_code: "en"
- limit: 50

**Extract:**

- What they rank for
- Their traffic keywords
- Content strategy patterns

**Traffic Estimation:**
Use `mcp__dataforseo__dataforseo_labs_bulk_traffic_estimation`:

- targets: [competitor domains]
- location_name: "United States"
- language_code: "en"

**Extract:**

- Estimated monthly traffic
- Traffic value

---

### 4a.4: Audience Demographics

Use `mcp__dataforseo__keywords_data_google_trends_demography`:

- keywords: [main keywords]
- location_name: "United States"

**Extract:**

- Age distribution
- Gender split
- Validates target customer

---

# Basic Mode (without DataForSEO)

## Step 4b: Research with WebSearch

**Tell the user:**

> "I'll validate using web research. For precise metrics, connect DataForSEO in Atelier → Integrations. Estimates will be noted."

### 4b.1: Search Demand

Use WebSearch:

```
"[main keyword] search volume"
"[problem] statistics"
"[industry] market size"
```

### 4b.2: Competition

Use WebSearch:

```
"[main keyword]"
"best [solution] tools"
"[solution] alternatives"
"[competitor] review"
```

### 4b.3: Pricing Research

Use WebSearch:

```
"[competitor] pricing"
"[solution type] cost"
"how much does [solution] cost"
```

### 4b.4: Market Validation

Use WebSearch:

```
"[problem] reddit"
"[solution] product hunt"
"[industry] trends 2025"
```

---

## Step 5: Score Each Criterion

### 5.1: Search Demand (25% weight)

| Score | Criteria                                      |
| ----- | --------------------------------------------- |
| 5     | 10K+ monthly searches, growing trend, CPC >$5 |
| 4     | 5-10K searches, stable/growing, CPC $2-5      |
| 3     | 1-5K searches, stable trend                   |
| 2     | 500-1K searches, or declining trend           |
| 1     | <500 searches, or strongly declining          |

**Modifiers:**

- +0.5 if trend growing >20% YoY
- -0.5 if trend declining >20% YoY

---

### 5.2: Distribution Potential (25% weight)

| Score | Criteria                                                        |
| ----- | --------------------------------------------------------------- |
| 5     | 3+ viable channels, SEO difficulty <40, marketplace opportunity |
| 4     | 2 viable channels, SEO difficulty 40-60                         |
| 3     | 1 strong channel, SEO achievable                                |
| 2     | Limited channels, high SEO difficulty (60-80)                   |
| 1     | No clear distribution, SEO difficulty >80                       |

**Channels to evaluate:**

- SEO/Content (based on keyword difficulty)
- Marketplace (Shopify, Chrome Store, WordPress, etc.)
- Communities (Reddit, forums, Slack groups)
- Integrations/Partnerships
- Paid (only if CPC indicates profitability)

---

### 5.3: Organic Growth Potential (20% weight)

| Score | Criteria                                                       |
| ----- | -------------------------------------------------------------- |
| 5     | Strong viral loops + public artifacts + rich content potential |
| 4     | Some viral features OR strong content potential                |
| 3     | Moderate word-of-mouth, decent content potential               |
| 2     | Low virality, limited content opportunities                    |
| 1     | No viral mechanics, no content angle                           |

**Assess:**

- **Viral loops:** Do users naturally invite others?
- **Public artifacts:** Does it create shareable outputs?
- **Content potential:** Can you rank for valuable terms?
- **Word of mouth:** Will customers tell others?

---

### 5.4: Automation Level (15% weight)

Score each dimension 1-5, then average:

| Dimension       | 5 (High)                       | 1 (Low)                |
| --------------- | ------------------------------ | ---------------------- |
| **Onboarding**  | Self-service, instant          | Requires manual setup  |
| **Core Value**  | Fully automated delivery       | Manual fulfillment     |
| **Payment**     | Stripe recurring, no invoicing | Custom invoicing       |
| **Support**     | Self-service docs, low tickets | High-touch support     |
| **Maintenance** | Simple tech, auto-updates      | Complex, constant work |

**Automation Score = Average of 5 dimensions**

---

### 5.5: Willingness to Pay (15% weight)

| Score | Criteria                                          |
| ----- | ------------------------------------------------- |
| 5     | B2B, critical pain, competitors charge $100+/mo   |
| 4     | B2B, moderate pain, competitors charge $20-100/mo |
| 3     | Prosumer, clear pain, mix of free/paid solutions  |
| 2     | B2C, moderate pain, mostly free alternatives      |
| 1     | B2C, nice-to-have, free alternatives dominate     |

**Assess:**

- Customer type (B2B > Prosumer > B2C)
- Problem severity (Critical > Moderate > Minor)
- Existing paid solutions (validates willingness)

---

## Step 6: Calculate Overall Score

```
Overall = (Search × 0.25) + (Distribution × 0.25) + (Organic × 0.20) + (Automation × 0.15) + (WTP × 0.15)
```

**Maximum: 5.0**

---

## Step 7: Competitive Analysis

For top 3 competitors, document:

| Element    | What to Capture                    |
| ---------- | ---------------------------------- |
| URL        | Their website                      |
| Pricing    | Tiers and amounts                  |
| Features   | Key capabilities                   |
| Strengths  | What they do well                  |
| Weaknesses | Gaps, complaints, missing features |
| Traffic    | Estimated monthly visitors         |
| Tech stack | If available                       |

**Identify differentiation opportunities:**

- What are they missing?
- What do users complain about?
- Where is there a gap?

---

## Step 8: Go-to-Market Strategy

Based on validation data, create actionable GTM plan:

### Distribution Strategy

- Primary channel (highest potential)
- Secondary channels
- Why these channels fit

### Content Strategy

- Top 20 keywords to target (by difficulty/volume)
- Content types needed
- Estimated traffic opportunity

### Pricing Strategy

- Recommended price point
- Comparison to competitors
- Justification

### Launch Sequence

- Week 1-2: [specific actions]
- Week 3-4: [specific actions]
- Month 2: [specific actions]

---

## Step 9: Generate Report

```markdown
# Business Validation: [Idea Name]

**Date:** [timestamp]
**Validation Time:** [X] minutes
**Mode:** [Full/Basic]

---

## Overall Score: [X.X] / 5.0

**Decision:** [BUILD | VALIDATE | PIVOT | ABANDON]

**Confidence:** [High | Medium | Low]

---

## Executive Summary

**The idea:** [1-2 sentence description]

**The verdict:** [2-3 sentences on why this score]

### Top 3 Strengths

1. ✅ [Strength with data]
2. ✅ [Strength with data]
3. ✅ [Strength with data]

### Top 3 Concerns

1. ⚠️ [Concern with data]
2. ⚠️ [Concern with data]
3. ⚠️ [Concern with data]

---

## Detailed Scoring

### 1. Search Demand (25%) — Score: [X.X]/5

| Metric                 | Value                           |
| ---------------------- | ------------------------------- |
| Total monthly searches | [X,XXX]                         |
| Average CPC            | $[X.XX]                         |
| Trend                  | [Growing/Stable/Declining] [X%] |
| Competition            | [Low/Medium/High]               |

**Top Keywords:**

| Keyword     | Volume  | CPC     | Trend   |
| ----------- | ------- | ------- | ------- |
| [keyword 1] | [X,XXX] | $[X.XX] | [↑/→/↓] |
| [keyword 2] | [X,XXX] | $[X.XX] | [↑/→/↓] |
| [keyword 3] | [X,XXX] | $[X.XX] | [↑/→/↓] |

**Analysis:** [What this means for the business]

---

### 2. Distribution Potential (25%) — Score: [X.X]/5

**Viable Channels:**

| Channel     | Potential      | Difficulty | Notes   |
| ----------- | -------------- | ---------- | ------- |
| SEO         | [High/Med/Low] | [X]/100    | [notes] |
| [Channel 2] | [High/Med/Low] | [effort]   | [notes] |
| [Channel 3] | [High/Med/Low] | [effort]   | [notes] |

**SEO Feasibility:**

| Difficulty Range | Keyword Count |
| ---------------- | ------------- |
| Easy (0-30)      | [X]           |
| Medium (31-60)   | [X]           |
| Hard (61-80)     | [X]           |
| Very Hard (81+)  | [X]           |

**Analysis:** [Distribution strategy recommendation]

---

### 3. Organic Growth Potential (20%) — Score: [X.X]/5

| Factor            | Assessment                                 |
| ----------------- | ------------------------------------------ |
| Viral loops       | [Yes/No/Partial] — [explanation]           |
| Public artifacts  | [Yes/No] — [explanation]                   |
| Content potential | [High/Med/Low] — [explanation]             |
| Word of mouth     | [Likely/Possible/Unlikely] — [explanation] |

**Analysis:** [Growth potential summary]

---

### 4. Automation Level (15%) — Score: [X.X]/5

| Dimension   | Score       | Reasoning              |
| ----------- | ----------- | ---------------------- |
| Onboarding  | [X]/5       | [can be self-service?] |
| Core Value  | [X]/5       | [automated delivery?]  |
| Payment     | [X]/5       | [recurring possible?]  |
| Support     | [X]/5       | [expected volume?]     |
| Maintenance | [X]/5       | [tech complexity?]     |
| **Average** | **[X.X]/5** |                        |

**Analysis:** [Operational burden assessment]

---

### 5. Willingness to Pay (15%) — Score: [X.X]/5

| Factor                  | Assessment                |
| ----------------------- | ------------------------- |
| Customer type           | [B2B/Prosumer/B2C]        |
| Problem severity        | [Critical/Moderate/Minor] |
| Existing paid solutions | [Yes/No] at $[range]      |

**Competitor Pricing:**

| Competitor     | Pricing |
| -------------- | ------- |
| [Competitor 1] | $[X]/mo |
| [Competitor 2] | $[X]/mo |
| [Competitor 3] | $[X]/mo |

**Recommended Price:** $[X]/mo — [justification]

**Analysis:** [Monetization potential]

---

## Score Calculation
```

Search Demand: [X.X] × 0.25 = [X.XX]
Distribution: [X.X] × 0.25 = [X.XX]
Organic Growth: [X.X] × 0.20 = [X.XX]
Automation: [X.X] × 0.15 = [X.XX]
Willingness to Pay: [X.X] × 0.15 = [X.XX]
─────────────────────────────────────────
TOTAL: [X.XX] / 5.0

```

---

## Competitive Analysis

### Competitor #1: [Name]

| Aspect | Details |
|--------|---------|
| URL | [url] |
| Pricing | [tiers] |
| Est. Traffic | [X,XXX]/mo |
| Strengths | [list] |
| Weaknesses | [list] |

---

### Competitor #2: [Name]
[Same format]

---

### Competitor #3: [Name]
[Same format]

---

### Differentiation Opportunities

1. **[Opportunity 1]:** [How to be different]
2. **[Opportunity 2]:** [Gap to exploit]
3. **[Opportunity 3]:** [Underserved angle]

---

## Audience Profile

| Dimension | Finding |
|-----------|---------|
| Primary age | [range] |
| Gender | [split] |
| Regions | [top locations] |

**Validated target customer:** [description]

---

## Go-to-Market Strategy

### Recommended Distribution

**Primary Channel:** [Channel]
- Why: [data-backed reasoning]
- How: [specific tactics]

**Secondary Channel:** [Channel]
- Why: [reasoning]
- How: [tactics]

---

### Content Strategy Roadmap

**Phase 1: Foundation (Month 1)**

| Priority | Keyword | Volume | Difficulty | Content Type |
|----------|---------|--------|------------|--------------|
| 1 | [keyword] | [X,XXX] | [XX] | [type] |
| 2 | [keyword] | [X,XXX] | [XX] | [type] |
| 3 | [keyword] | [X,XXX] | [XX] | [type] |

**Phase 2: Expansion (Month 2-3)**
[Additional keywords]

**Estimated Traffic Opportunity:**
- Month 3: [X,XXX] visitors
- Month 6: [X,XXX] visitors
- Month 12: [X,XXX] visitors

---

### Pricing Strategy

**Recommended:** $[X]/month

**Justification:**
- Competitor range: $[X] - $[Y]
- Value positioning: [premium/competitive/value]
- Target customer budget: [assessment]

**Pricing Tiers:**
| Tier | Price | Target |
|------|-------|--------|
| [Tier 1] | $[X]/mo | [who] |
| [Tier 2] | $[X]/mo | [who] |

---

### Launch Sequence

**Week 1-2: Foundation**
- [ ] [Specific action]
- [ ] [Specific action]
- [ ] [Specific action]

**Week 3-4: Launch**
- [ ] [Specific action]
- [ ] [Specific action]

**Month 2: Growth**
- [ ] [Specific action]
- [ ] [Specific action]

---

## Decision & Recommendation

### Score: [X.X] / 5.0 — [DECISION]

[If 4.0-5.0: BUILD]
**Recommendation: BUILD IT**

This idea shows strong fundamentals:
- [Key strength 1]
- [Key strength 2]
- [Key strength 3]

**Immediate next steps:**
1. [Specific action]
2. [Specific action]
3. [Specific action]

---

[If 3.5-3.9: VALIDATE]
**Recommendation: VALIDATE FIRST**

Promising but needs validation:
- [What's good]
- [What needs testing]

**Validation approach:**
1. Build landing page to test [assumption]
2. [Pre-sell approach]
3. Success metric: [specific target]

---

[If 3.0-3.4: INVESTIGATE]
**Recommendation: MORE RESEARCH**

Mixed signals:
- Strong in: [areas]
- Weak in: [areas]

**Before proceeding:**
1. [Research question 1]
2. [Research question 2]

---

[If 2.5-2.9: PIVOT]
**Recommendation: PIVOT**

Core weaknesses:
- [Weakness 1]
- [Weakness 2]

**Pivot suggestions:**
1. **[Pivot idea 1]:** [Why it might work better]
2. **[Pivot idea 2]:** [Alternative angle]

---

[If <2.5: ABANDON]
**Recommendation: ABANDON**

Insufficient market opportunity:
- [Primary reason]
- [Secondary reason]

**Lessons for next idea:**
- [Takeaway 1]
- [Takeaway 2]

---

## Risk Assessment

### High Risks
| Risk | Mitigation |
|------|------------|
| [Risk 1] | [How to address] |

### Medium Risks
| Risk | Mitigation |
|------|------------|
| [Risk 1] | [How to address] |

---

## Assumptions to Test

Before building, validate:

- [ ] **[Assumption 1]:** Test by [method]
- [ ] **[Assumption 2]:** Test by [method]
- [ ] **[Assumption 3]:** Test by [method]

---

## Summary

| Criterion | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Search Demand | [X.X] | 25% | [X.XX] |
| Distribution | [X.X] | 25% | [X.XX] |
| Organic Growth | [X.X] | 20% | [X.XX] |
| Automation | [X.X] | 15% | [X.XX] |
| Willingness to Pay | [X.X] | 15% | [X.XX] |
| **TOTAL** | | | **[X.XX]** |

**Decision:** [BUILD | VALIDATE | PIVOT | ABANDON]

---

## Data Sources

- Keywords analyzed: [X]
- Competitors analyzed: [X]
- Mode: [Full/Basic]
- Date: [timestamp]

---

*This validation assesses market opportunity. For ongoing demand checks, use `/demand-checker`. For trend discovery, use `/trend-scout`.*
```

---

## Decision Matrix

| Score   | Decision    | Confidence  | Action                         |
| ------- | ----------- | ----------- | ------------------------------ |
| 4.0-5.0 | BUILD       | High        | Start building MVP             |
| 3.5-3.9 | VALIDATE    | Medium-High | Landing page + pre-sales first |
| 3.0-3.4 | INVESTIGATE | Medium      | More research needed           |
| 2.5-2.9 | PIVOT       | Low         | Rethink the approach           |
| <2.5    | ABANDON     | N/A         | Move to next idea              |

---

## Important Notes

### DO:

- Take 30-45 minutes for thorough analysis
- Score with evidence, not gut feeling
- Be honest about weaknesses
- Provide specific, actionable GTM steps
- Include competitor pricing research
- Calculate all 5 criteria

### DON'T:

- Rush through (this is comprehensive)
- Give high scores without data
- Ignore red flags
- Recommend building weak ideas (<3.0)
- Skip the GTM strategy

### What This Validates:

- Market opportunity exists
- Distribution is feasible
- Growth potential
- Operational viability
- Monetization potential

### What This Does NOT Validate:

- Your ability to execute
- Technical feasibility
- Founder-market fit
- Funding requirements

---

## Related Skills

- `/demand-checker` — Quick validation for features/content (5-10 min)
- `/trend-scout` — Discover trending opportunities
- `/content-gap-finder` — Competitive content analysis
- `/audience-insights` — Understand your target audience
