---
name: atelier.kpi-planner
description: When the user wants to define KPIs, success metrics, or measurement frameworks for a product, feature, or project. Also use when the user mentions "KPIs," "metrics," "how do we measure," "success criteria," "north star metric," or "what should we track." Returns framework with targets, data sources, and measurement cadence. For OKRs specifically, see okr-builder.
category: Strategy
---

# KPI Planner Skill

Define the metrics that actually matter.

**Use this for**: KPI definition, metrics framework, target setting, measurement strategy
**Result**: A clear KPI framework with targets and tracking cadence

---

## How This Works

We'll work through:

1. What you're trying to achieve
2. What metrics indicate success
3. What targets make sense
4. How to track and review

---

## Quick Reference

| Command               | What It Does                                        |
| --------------------- | --------------------------------------------------- |
| `/kpi-planner`        | Start interactive session                           |
| `/kpi-planner [area]` | Focus on specific area (growth, product, marketing) |
| `/kpi-planner review` | Review existing KPIs                                |

---

## The Conversation

### Step 1: Understand the Context

Ask:

```
"What are we measuring?

1. Overall business performance
2. Product metrics
3. Marketing/Growth metrics
4. Sales metrics
5. Customer success metrics
6. Specific initiative or project
7. Other (describe)"
```

### Step 2: Define Goals

Ask:

```
"What are you trying to achieve?

- What does success look like in 3 months?
- In 12 months?
- What's the #1 thing that would change if you succeed?"
```

### Step 3: Identify North Star

Every measurement framework needs a North Star metric:

```
"What single metric, if it improved, would mean everything is working?

For example:
- SaaS: Monthly Active Users or MRR
- Marketplace: Transaction Volume
- Content: Engaged Subscribers
- E-commerce: Revenue per Visitor
- Agency: Client Retention Rate"
```

### Step 4: Build the Framework

Guide through input metrics that drive the North Star:

```markdown
## KPI Framework

### North Star Metric

[The one metric that matters most]

### Input Metrics (Leading Indicators)

Metrics you can influence that drive the North Star:

- [Input 1]
- [Input 2]
- [Input 3]

### Health Metrics (Guardrails)

Metrics that shouldn't decline as you grow:

- [Health 1]
- [Health 2]
```

### Step 5: Set Targets

For each KPI:

```
"For [KPI name]:
- What's the current value?
- What's a realistic target for next month?
- What would be a stretch goal?"
```

---

## KPI Categories

### Growth Metrics

- Acquisition (new users, signups)
- Activation (first value moment)
- Retention (coming back)
- Revenue (paying, expanding)
- Referral (bringing others)

### Product Metrics

- DAU/MAU (engagement)
- Feature adoption
- Time to value
- User satisfaction (NPS, CSAT)
- Churn rate

### Marketing Metrics

- Traffic (by source)
- Conversion rates
- CAC (customer acquisition cost)
- Lead quality
- Campaign ROI

### Sales Metrics

- Pipeline value
- Win rate
- Deal velocity
- Average deal size
- Sales cycle length

### Customer Success

- Retention rate
- Expansion revenue
- Support ticket volume
- Time to resolution
- Customer health score

---

## Output Format

```markdown
# KPI Framework: [Business/Project Name]

**Created:** [Date]
**Review Cadence:** [Weekly/Monthly]

---

## North Star Metric

**Metric:** [Name]
**Definition:** [How it's calculated]
**Current:** [Value]
**Target:** [Target] by [Date]
**Why this matters:** [Explanation]

---

## Input Metrics

### [Category 1]

| Metric | Definition       | Current | Target | Cadence |
| ------ | ---------------- | ------- | ------ | ------- |
| [Name] | [How calculated] | [X]     | [X]    | Weekly  |

### [Category 2]

[Same structure]

---

## Health Metrics (Guardrails)

| Metric | Threshold           | Current | Status |
| ------ | ------------------- | ------- | ------ |
| [Name] | Must stay above [X] | [X]     | ✓/⚠️   |

---

## Tracking Plan

### Daily Check

- [Metric to watch daily]

### Weekly Review

- [Metrics to review weekly]

### Monthly Deep Dive

- [Full KPI review]

---

## Dashboard Recommendations

**Tools:** [Suggested tools for tracking]
**Views needed:**

- [ ] North Star trend
- [ ] Input metrics breakdown
- [ ] Health metrics alerts
- [ ] Cohort analysis

---

## Next Steps

1. [Set up tracking for X]
2. [Establish baseline for Y]
3. [Schedule first review]
```

---

## Common Pitfalls

1. **Too many KPIs** - Limit to 5-7 core metrics
2. **Vanity metrics** - Track actionable metrics
3. **No clear owner** - Each KPI needs an owner
4. **No review cadence** - Schedule regular reviews
5. **Missing context** - Targets without current baseline

---

## Questions to Refine

Throughout the conversation, use:

- "What would you change if this metric improved?"
- "What would you change if this metric got worse?"
- "Who is responsible for this metric?"
- "How quickly do you need to see change?"
- "What's currently blocking improvement?"

---

## Output Quality

Before delivering:

- [ ] North Star clearly defined
- [ ] Input metrics are actionable
- [ ] Targets are specific and time-bound
- [ ] Current values established
- [ ] Review cadence set
- [ ] Tracking method identified
