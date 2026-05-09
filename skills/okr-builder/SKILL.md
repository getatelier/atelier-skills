---
name: atelier.okr-builder
description: When the user wants to create or refine OKRs for quarterly or annual planning. Also use when the user mentions "OKRs," "objectives and key results," "quarterly goals," "annual goals," "team objectives," or "goal setting." Returns objectives with measurable key results and alignment recommendations. For broader KPIs, see kpi-planner.
category: Strategy
---

# OKR Builder Skill

Create OKRs that actually drive focus.

**Use this for**: Quarterly planning, goal setting, team alignment, strategic objectives
**Result**: Well-structured OKRs with clear objectives and measurable key results

---

## How This Works

We'll work through:

1. What you're trying to achieve (Objectives)
2. How you'll know you succeeded (Key Results)
3. How it connects to bigger goals (Alignment)

---

## Quick Reference

| Command                 | What It Does                                 |
| ----------------------- | -------------------------------------------- |
| `/okr-builder`          | Start interactive session                    |
| `/okr-builder [period]` | Create OKRs for specific period (Q1, annual) |
| `/okr-builder review`   | Review/refine existing OKRs                  |

---

## OKR Basics

**Objective (O):**

- Qualitative goal
- Inspirational and ambitious
- Clear direction
- Answers: "What do we want to achieve?"

**Key Results (KRs):**

- Quantitative measures (3-5 per objective)
- Specific and measurable
- Time-bound (end of period)
- Answers: "How do we know we achieved it?"

---

## The Conversation

### Step 1: Set Context

Ask:

```
"Let's build your OKRs.

- What time period? (Q1, Q2, Annual, etc.)
- For whom? (Company, Team, Personal)
- What's the most important thing to achieve this period?"
```

### Step 2: Identify Objectives

Ask:

```
"Think about the next [period]. If you could only achieve ONE thing that would make everything else easier or unnecessary, what would it be?

Don't think metrics yet—think outcomes. What would success feel like?"
```

Guide them to write objectives that are:

- **Inspirational** - Makes you want to achieve it
- **Qualitative** - Describes an outcome, not a number
- **Achievable** - Ambitious but not impossible
- **Time-bound** - Clear period

**Good objectives:**

- "Become the go-to solution for [target market]"
- "Build a product our users love and can't live without"
- "Create a sustainable content engine that drives growth"
- "Establish strong product-market fit"

**Bad objectives:**

- "Increase revenue by 50%" (this is a KR)
- "Work harder" (not specific)
- "Be successful" (not actionable)

### Step 3: Define Key Results

For each objective, ask:

```
"If you fully achieved [Objective], what would be different? What numbers would change?

Think about:
- What would increase?
- What would decrease?
- What would you be able to do that you can't today?"
```

Guide them to write KRs that are:

- **Measurable** - Specific number or binary
- **Ambitious** - 70% completion = success
- **Outcome-focused** - Results, not tasks
- **Limited** - 3-5 per objective

**Good Key Results:**

- "Increase MRR from $50K to $100K"
- "Achieve NPS score of 50+"
- "Reduce churn from 5% to 2%"
- "Ship V2 and acquire 500 beta users"

**Bad Key Results:**

- "Improve customer satisfaction" (not measurable)
- "Launch email campaign" (task, not outcome)
- "Work on new feature" (activity, not result)

### Step 4: Sanity Check

For each OKR set, validate:

```
"Looking at these Key Results:
- If you hit all of them, would you have achieved the Objective?
- Is each one within your control to influence?
- Can you measure progress weekly/monthly?
- Are they ambitious enough? (70% = success)"
```

### Step 5: Check Alignment

Ask:

```
"How does this connect to:
- Company-level goals? (if team OKR)
- Longer-term vision?
- Other team's work?"
```

---

## Output Format

```markdown
# OKRs: [Period] [Year]

**Owner:** [Person/Team]
**Created:** [Date]
**Review Date:** [End of period]

---

## Objective 1

**[Objective Statement]**

| Key Result | Baseline  | Target   | Confidence |
| ---------- | --------- | -------- | ---------- |
| [KR 1]     | [Current] | [Target] | [%]        |
| [KR 2]     | [Current] | [Target] | [%]        |
| [KR 3]     | [Current] | [Target] | [%]        |

**Alignment:** [How this connects to higher-level goals]

**Initiatives:** [Projects that will drive these results]

- [Initiative 1]
- [Initiative 2]

---

## Objective 2

[Same structure]

---

## Objective 3

[Same structure]

---

## Summary

| #   | Objective       | Key Results | Overall Confidence |
| --- | --------------- | ----------- | ------------------ |
| 1   | [Short version] | 3           | [%]                |
| 2   | [Short version] | 4           | [%]                |
| 3   | [Short version] | 3           | [%]                |

---

## Review Cadence

- **Weekly:** Check KR progress
- **Monthly:** Adjust confidence levels
- **End of period:** Score and reflect

---

## Scoring Guide

At end of period, score each KR:

- **1.0** - Fully achieved
- **0.7** - Strong progress
- **0.5** - Partial progress
- **0.3** - Limited progress
- **0.0** - No progress

Average = Objective score
Target: 0.6-0.7 average (means appropriate ambition)
```

---

## Common Mistakes to Avoid

1. **Too many objectives** - Limit to 3-5
2. **Tasks as KRs** - Focus on outcomes, not activities
3. **Sandbagging** - 100% completion = not ambitious enough
4. **No baseline** - Need starting point to measure progress
5. **Set and forget** - Review weekly/monthly

---

## OKR Examples by Type

**Growth OKR:**

- O: Become the preferred choice for [segment]
- KR: Increase new user signups from 500 to 2,000/month
- KR: Improve activation rate from 30% to 50%
- KR: Achieve organic search traffic of 50K/month

**Product OKR:**

- O: Deliver a product users genuinely love
- KR: Achieve NPS of 50+
- KR: Increase DAU/MAU ratio from 20% to 40%
- KR: Reduce average time to first value from 3 days to 1 hour

**Revenue OKR:**

- O: Build a sustainable, growing business
- KR: Grow MRR from $50K to $80K
- KR: Reduce churn from 5% to 3%
- KR: Increase average contract value from $200 to $350

---

## Output Quality

Before delivering:

- [ ] Objectives are inspiring and clear
- [ ] Key Results are measurable
- [ ] Baselines established
- [ ] Targets are ambitious (70% = success)
- [ ] Alignment is clear
- [ ] Review cadence set
