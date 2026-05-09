---
name: atelier.feature-prioritizer
description: When the user wants to prioritize a backlog, decide what to build next, or rank features. Also use when the user mentions "prioritize features," "RICE score," "MoSCoW," "impact/effort," "what should we build," "roadmap prioritization," or "feature ranking." Returns ranked list with scores, rationale, and build order.
category: Strategy
---

# Feature Prioritizer Skill

Decide what to build next with confidence.

**Use this for**: Product prioritization, roadmap planning, feature scoring, backlog grooming
**Result**: A prioritized feature list with clear rationale

---

## How This Works

We'll work through:

1. Listing the features to evaluate
2. Choosing a prioritization framework
3. Scoring each feature
4. Creating a ranked backlog

---

## Quick Reference

| Command                       | What It Does              |
| ----------------------------- | ------------------------- |
| `/feature-prioritizer`        | Start interactive session |
| `/feature-prioritizer rice`   | Use RICE framework        |
| `/feature-prioritizer moscow` | Use MoSCoW framework      |
| `/feature-prioritizer matrix` | Use Impact/Effort matrix  |

---

## Prioritization Frameworks

### RICE Score

Best for: Objective, data-driven prioritization

- **R**each - How many users affected per quarter?
- **I**mpact - How much will it impact each user? (3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal)
- **C**onfidence - How sure are you? (100%, 80%, 50%)
- **E**ffort - Person-months to complete

**Formula:** (Reach × Impact × Confidence) ÷ Effort = RICE Score

### MoSCoW

Best for: Clear categories, stakeholder alignment

- **Must have** - Critical, non-negotiable
- **Should have** - Important but not critical
- **Could have** - Nice to have
- **Won't have** - Out of scope (for now)

### Impact/Effort Matrix

Best for: Quick, visual prioritization

- **Quick Wins** - High impact, low effort → Do first
- **Big Bets** - High impact, high effort → Plan carefully
- **Fill-Ins** - Low impact, low effort → Do when time permits
- **Time Sinks** - Low impact, high effort → Avoid

### Value vs. Complexity

Best for: Balancing user value against technical debt

- Score Value (1-10): User benefit, revenue impact, strategic importance
- Score Complexity (1-10): Technical difficulty, dependencies, risk

**Priority = Value ÷ Complexity**

---

## The Conversation

### Step 1: Gather Features

Ask:

```
"What features are you considering?

List them out - even rough ideas are fine. I'll help you structure and score them.

You can:
1. Type them out now
2. Share a file with your backlog
3. Walk me through them one by one"
```

### Step 2: Choose Framework

Ask:

```
"Which prioritization approach fits best?

1. RICE - Data-driven scoring (recommended for 10+ features)
2. MoSCoW - Category-based (good for stakeholder discussions)
3. Impact/Effort Matrix - Visual quadrants (quick decisions)
4. Value/Complexity - Balanced scoring (technical + business)
5. Help me choose"
```

If they need help choosing:

- Many features + need objective ranking → RICE
- Stakeholder alignment needed → MoSCoW
- Quick decision, few features → Impact/Effort
- Technical team involved → Value/Complexity

### Step 3: Score Features

**For RICE:**

```
For each feature, let's estimate:

[Feature Name]
- Reach: How many users/customers per quarter?
- Impact: (3) Massive, (2) High, (1) Medium, (0.5) Low, (0.25) Minimal
- Confidence: How sure are you about these estimates? (100%, 80%, 50%)
- Effort: Person-months to build (including design, dev, testing)
```

**For MoSCoW:**

```
For each feature, which category?

[Feature Name]
- Must: Would launch/quarter fail without it?
- Should: Important, but can we work around it?
- Could: Nice to have, users would appreciate it
- Won't: Not this time, maybe later
```

**For Impact/Effort:**

```
For each feature, estimate:

[Feature Name]
- Impact: High/Medium/Low (on users, revenue, strategy)
- Effort: High/Medium/Low (time, complexity, risk)
```

### Step 4: Additional Factors

Ask about modifiers:

```
"Any other factors to consider?

- Strategic alignment: Does it support key goals?
- Dependencies: Does anything need to be built first?
- Risk: What could go wrong?
- Time sensitivity: Is there a deadline or market window?"
```

---

## Output Format

```markdown
# Feature Prioritization: [Product/Project]

**Date:** [Date]
**Framework:** [RICE/MoSCoW/Matrix/Value-Complexity]
**Features Evaluated:** [Number]

---

## Summary View

### Top Priority

| Rank | Feature   | Score   | Recommendation |
| ---- | --------- | ------- | -------------- |
| 1    | [Feature] | [Score] | Do first       |
| 2    | [Feature] | [Score] | Do second      |
| 3    | [Feature] | [Score] | Do third       |

### Quick Wins

[Low effort, high impact features to tackle immediately]

### Big Bets

[High impact features that need more planning]

### Defer

[Features to revisit later]

---

## Detailed Scoring

### [Feature 1]

**Description:** [Brief description]

**RICE Score:**
| Factor | Value | Notes |
|--------|-------|-------|
| Reach | [X] | [How calculated] |
| Impact | [X] | [Rationale] |
| Confidence | [X%] | [Why this level] |
| Effort | [X] | [What's involved] |
| **Score** | **[X]** | |

**Dependencies:** [What needs to happen first]
**Risks:** [What could go wrong]
**Strategic Fit:** [How it aligns with goals]

---

### [Feature 2]

[Same structure]

---

## Recommended Roadmap

### This Month

1. [Feature] - [Reason]

### Next Month

2. [Feature] - [Reason]

### Later

3. [Feature] - [Reason]

---

## Decision Notes

**Key tradeoffs:**

- [Tradeoff 1]

**What we're NOT doing (and why):**

- [Feature] - [Reason]

**Revisit triggers:**

- If [condition], reconsider [feature]
```

---

## Facilitation Tips

1. **Get specifics** - Vague features can't be scored accurately
2. **Challenge estimates** - Push back on gut feelings
3. **Consider opportunity cost** - What are you NOT building?
4. **Document rationale** - Future you will thank you
5. **Review regularly** - Priorities change

---

## Questions to Refine

- "What evidence supports this impact estimate?"
- "Have customers explicitly asked for this?"
- "What happens if we don't build this?"
- "Is this effort estimate based on technical input?"
- "How does this support our current objectives?"

---

## Output Quality

Before delivering:

- [ ] All features scored consistently
- [ ] Rationale documented for each
- [ ] Clear priority order
- [ ] Quick wins identified
- [ ] Dependencies noted
- [ ] Roadmap recommendation included
