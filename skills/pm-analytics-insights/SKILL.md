---
name: atelier.pm-analytics-insights
description: When the user wants product analytics insights from GA4 data — feature adoption, user journeys, or engagement patterns. Also use when the user mentions "product metrics," "feature adoption," "user journey analytics," "funnel analysis," "activation rate," or "how are users using [feature]." Returns product insights with trends, segments, and recommendations.
category: Product
integrations:
  required: []
  optional: [google_analytics]
---

# PM Analytics Insights

Answer PM-specific product questions with real data from Google Analytics.

**Use this for**: Feature adoption analysis, user journey insights, engagement trends, PRD metrics
**Result**: Data-driven insights for product decisions

---

## Why This Matters

Reddit research on PM pain points revealed:

> "AI skips discovery — uses guesses instead of real data."

This skill helps you:

1. **Ground PRDs in reality** — Real metrics, not guesses
2. **Track feature adoption** — How are users actually using new features?
3. **Understand user journeys** — Where do users drop off?
4. **Make data-driven decisions** — Evidence for stakeholder conversations

---

## Marketing Analytics vs. PM Analytics

| Marketing Focus               | PM Focus                     |
| ----------------------------- | ---------------------------- |
| Acquisition (traffic sources) | Adoption (feature usage)     |
| Conversion funnels            | User journeys within product |
| Campaign performance          | Engagement patterns          |
| Bounce rates                  | Feature retention            |

This skill focuses on **product usage**, not acquisition.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `google_analytics=true` → Full Mode (real data)
- If `google_analytics=false` → Basic Mode (guidance only)

---

## Step 2: Understand the Question

Ask:

```
"What product question do you have?

Examples:
1. Feature adoption — 'What's the adoption rate for [feature]?'
2. User journey — 'Show me the path from signup to first value'
3. Engagement trends — 'Which features have declining usage?'
4. Comparison — 'Power users vs. casual users behavior'
5. PRD metrics — 'What's the current baseline for [metric]?'"
```

---

## Step 3: Query Categories

### Feature Adoption

**Questions to ask:**

```
"Which feature are you analyzing?

I'll look for:
- Usage rate (% of users who used it)
- Frequency (how often per user)
- Time to first use (days from signup)
- Retention after first use"
```

**GA4 events to check:**

- Custom events for feature usage
- Page views for feature pages
- Button clicks / interactions

### User Journey

**Questions to ask:**

```
"What journey are you analyzing?

Common PM journeys:
1. Signup to first value (activation)
2. First purchase to repeat (retention)
3. Feature discovery flow
4. Error recovery paths"
```

**GA4 data to pull:**

- Funnel exploration
- Path analysis
- User segments

### Engagement Trends

**Questions to ask:**

```
"What timeframe are you looking at?

I'll analyze:
- Session duration trends
- Feature usage over time
- Active users (DAU/WAU/MAU)
- Engagement per user type"
```

### PRD Baselines

**Questions to ask:**

```
"What metric do you need for your PRD?

Common baseline metrics:
- Current conversion rate
- Time to complete task
- Drop-off rate at step X
- Feature adoption percentage"
```

---

## Step 4: Full Mode (with GA4)

When GA4 is connected, fetch real data:

```javascript
// Use the GA4 integration to query metrics
// See google-analytics-analyst skill for API usage
```

**Output format:**

```markdown
## Analytics Insights

**Query:** [What you asked]
**Period:** [Date range]
**Confidence:** [High/Medium/Low based on sample size]

---

### Key Findings

**Metric 1:** [Value]

- Current: [X]
- Trend: [Up/Down/Stable] over [period]
- Benchmark: [If available]

**Metric 2:** [Value]

- Current: [X]
- Trend: [Up/Down/Stable]

---

### For Your PRD

You can use these metrics:

| Metric   | Current Value | Suggested Target         |
| -------- | ------------- | ------------------------ |
| [Metric] | [Value]       | [Reasonable improvement] |

---

### Caveats

- [Sample size notes]
- [Data quality notes]
- [Segments excluded]
```

---

## Step 5: Basic Mode (without GA4)

When GA4 is not connected:

```
"I can help you structure analytics questions, but I don't have access to your GA4 data.

To get real insights:
1. Connect Google Analytics in Atelier → Integrations
2. Or manually pull the data and share it with me

For now, I can:
- Help you identify what metrics to look for
- Suggest what questions to ask your analytics tool
- Structure the analysis framework"
```

**Output for Basic Mode:**

```markdown
## Analytics Framework (Manual Data Needed)

**Your Question:** [What they asked]

---

### Metrics to Pull

From GA4, look for:

1. [Specific metric] — Found in [GA4 location]
2. [Specific metric] — Found in [GA4 location]
3. [Specific metric] — Found in [GA4 location]

---

### How to Find This

**In GA4:**

1. Navigate to Reports → [Section]
2. Filter by [Criteria]
3. Set date range to [Suggestion]
4. Export and share with me

---

### What to Look For

When analyzing this data:

- [Insight to watch for]
- [Pattern to identify]
- [Red flag to note]

---

### For Your PRD

Once you have the data, your PRD should include:

- Baseline: [Metric name] = [Current value]
- Target: [Metric name] = [Target value] by [Date]
```

---

## Step 6: Generate PRD-Ready Output

If user needs this for a PRD:

```markdown
## Metrics for PRD

### Primary Metric

**[Metric name]**: [Current value] → [Target] by [Date]

**Source:** Google Analytics (queried [date])
**Confidence:** [High/Medium/Low]

### Secondary Metrics

| Metric   | Current | Target   | Timeframe |
| -------- | ------- | -------- | --------- |
| [Metric] | [Value] | [Target] | [When]    |

### Anti-Metrics (Watch for)

- [Metric we don't want to harm]
- [Quality indicator]

---

### Suggested Success Criteria

Based on this data:

- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]
```

---

## PM-Specific Query Templates

### Feature Adoption Query

```markdown
"For [Feature Name]:

1. What % of users have tried it? (adoption rate)
2. Of those who tried, how many came back? (retention)
3. What's the average frequency of use? (engagement)
4. How long after signup do users discover it? (time to adoption)"
```

### User Journey Query

```markdown
"For the [Journey Name]:

1. What % complete the full journey? (completion rate)
2. Where do most drop off? (friction point)
3. How long does the journey take? (time to complete)
4. What paths do successful users take? (happy path)"
```

### Before/After Query

```markdown
"For [Change/Launch]:

1. What was the metric before? (baseline)
2. What is it now? (current)
3. Is the change statistically significant?
4. Were there other changes in the same period?"
```

---

## Anti-Patterns to Avoid

**Don't do this:**

- Report metrics without context (sample size, timeframe)
- Compare periods with different contexts (seasonality, launches)
- Present correlation as causation
- Use vanity metrics (total users) instead of actionable ones (active users)

**Do this instead:**

- Always include sample size and confidence
- Note confounding factors
- Focus on metrics tied to user value
- Segment by user type when relevant

---

## Output Quality

Before delivering:

- [ ] Query is clear and PM-relevant
- [ ] Data source is stated (GA4 or manual)
- [ ] Confidence level is honest
- [ ] Caveats are noted
- [ ] Output is PRD-ready (if needed)
- [ ] Anti-metrics are considered
