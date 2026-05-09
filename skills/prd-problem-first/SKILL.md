---
name: atelier.prd-problem-first
description: When the user wants to create a new PRD or product requirements document starting from the problem. Also use when the user mentions "write a PRD," "product spec," "requirements document," "define the problem," or "new feature spec." This creates new PRDs — for reviewing existing drafts, see prd-validator-checklist. Returns structured PRD document.
category: Product
integrations:
  required: []
  optional: [google_analytics]
---

# PRD Problem-First Generator

Create Product Requirements Documents that start with the problem, not the solution.

**Use this for**: Writing PRDs, feature specs, product briefs
**Result**: A complete PRD focused on user problems and measurable outcomes

---

## Why Problem-First?

Reddit research on PM pain points revealed:

> "AI-generated PRDs are empty of any real ideas or content. Just empty paragraphs of nothing."

The fix: **Force problem clarity before feature definition.**

This skill won't generate solutions until the problem is crystal clear.

---

## Step 1: Check Integration Status

Read the `<atelier-context>` block from this conversation's context.

**Based on result:**

- If `google_analytics=true` → Can inject real baseline metrics
- If `google_analytics=false` → Use placeholder metrics (user provides later)

---

## Step 2: Gather Problem Context

Before generating anything, ask these questions using AskUserQuestion:

**Question 1: The Problem**

```
"What user problem are we solving?

Describe:
1. Who has this problem? (specific user type)
2. What pain are they experiencing?
3. How do you know this is real? (research, data, feedback)"
```

**Question 2: Current State**

```
"How do users deal with this today?

1. What workarounds exist?
2. What's the cost of the current state? (time, money, frustration)
3. Why hasn't this been solved before?"
```

**Question 3: Evidence**

```
"What evidence supports this problem?

1. User research (interviews, surveys)
2. Data (metrics, support tickets)
3. Competitive gaps
4. Business drivers"
```

**If user skips evidence:**

> "I notice you don't have much evidence yet. Would you like me to help you design discovery research first? A PRD without evidence is a guess."

Offer: `[Continue anyway] [Help me plan research] [I'll gather evidence first]`

---

## Step 3: Define Success

Ask:

```
"How will we know this is successful?

1. What's the primary metric? (the one number that matters)
2. What's the current baseline? (if known)
3. What's the target? (specific, time-bound)
4. What are secondary metrics? (to watch for unintended effects)"
```

**If GA4 is connected (Full Mode):**

```
"I can pull your current metrics from Google Analytics.
What metric should I look up for the baseline?"
```

Then fetch using:

```bash
node "$HOME/.claude/skills/atelier.google-analytics-analyst/analytics-fetcher.js"
```

---

## Step 4: Scope Definition

Ask:

```
"What's IN and OUT of scope?

Be explicit about:
1. What we WILL build (minimum viable)
2. What we WON'T build (defer or never)
3. What we're UNSURE about (needs research)"
```

---

## Step 5: Generate the PRD

Using all gathered context, generate a PRD with this structure:

```markdown
# PRD: [Feature/Product Name]

**Author:** [From project context or ask]
**Date:** [Today]
**Status:** Draft

---

## Problem Statement

### Who

[Specific user type/persona with this problem]

### What Pain

[Clear description of the problem in user terms]

### Evidence

[Research, data, feedback that validates this problem]

### Current Workarounds

[How users deal with this today]

---

## Success Metrics

### Primary Metric

**[Metric name]**: [Current baseline] → [Target] by [Date]

### Secondary Metrics

- [Metric]: [Current] → [Target]
- [Metric]: [Current] → [Target]

### Anti-Metrics (Watch for)

- [Metric we don't want to harm]

---

## Scope

### In Scope (MVP)

- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

### Out of Scope (Defer)

- [Thing we're not doing now]
- [Thing we're not doing now]

### Open Questions

- [ ] [Question that needs research/decision]
- [ ] [Question that needs research/decision]

---

## User Stories

### [User Type] wants to [Goal]

**Acceptance Criteria:**

- [ ] [Testable criterion]
- [ ] [Testable criterion]
- [ ] [Testable criterion]

### [User Type] wants to [Goal]

**Acceptance Criteria:**

- [ ] [Testable criterion]
- [ ] [Testable criterion]

---

## Technical Considerations

[Leave for engineering to fill, or note known constraints]

---

## Risks & Mitigations

| Risk   | Likelihood | Impact | Mitigation |
| ------ | ---------- | ------ | ---------- |
| [Risk] | H/M/L      | H/M/L  | [Plan]     |

---

## Timeline & Milestones

[Leave for planning, or note any hard deadlines]

---

## Appendix

### Research References

- [Link to user research]
- [Link to data analysis]

### Related Documents

- [Link to related PRDs]
- [Link to design specs]
```

---

## Step 6: Validate Before Delivery

Before presenting the PRD, run through this checklist:

- [ ] Problem is specific (not "users want X")
- [ ] Evidence is cited (not assumed)
- [ ] Metrics are measurable (not "improve user experience")
- [ ] Scope is explicit (IN and OUT)
- [ ] Acceptance criteria are testable
- [ ] No solution bias in problem statement

**If any fail, ask clarifying questions before finalizing.**

---

## Anti-Patterns to Avoid

**Don't do this:**

- Start with "We will build X" (solution-first)
- Skip evidence gathering
- Use vague metrics ("better engagement")
- Assume scope is obvious
- Generate acceptance criteria without user stories

**Do this instead:**

- Start with "Users experience X problem"
- Demand evidence before proceeding
- Use specific, measurable metrics
- Explicitly state what's out of scope
- Derive acceptance criteria from user goals

---

## Output Quality

Before delivering:

- [ ] Problem statement is user-centric, not feature-centric
- [ ] Evidence section has real data/research
- [ ] Metrics are specific and time-bound
- [ ] Scope is explicit (IN, OUT, QUESTIONS)
- [ ] Acceptance criteria are testable (not vague)
- [ ] No buzzwords or filler content
