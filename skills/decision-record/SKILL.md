---
name: atelier.decision-record
description: When the user wants to document a product or technical decision with context and rationale. Also use when the user mentions "ADR," "decision record," "document this decision," "why did we choose," "trade-offs," or "decision log." Returns structured ADR with options considered, trade-offs, and reasoning.
category: Product
integrations:
  required: []
  optional: []
---

# Decision Record

Create lightweight decision records (ADRs) that capture context, options, and rationale.

**Use this for**: Recording product decisions, documenting trade-offs, creating institutional memory
**Result**: Structured decision document that answers "why did we decide this?"

---

## Why This Matters

Reddit research on PM pain points revealed:

> "We never documented what we learned or why we decided."

Decision records solve:

1. **Context loss** — Why did we do it this way?
2. **Re-litigation** — We already discussed this
3. **Onboarding** — New team members asking "why?"
4. **Revisiting** — When to reconsider past decisions

---

## Step 1: Capture the Decision

Ask:

```
"What decision do you need to document?

Tell me:
1. What was decided?
2. Who made the decision?
3. When was it made?
4. What's the scope/impact?"
```

---

## Step 2: Gather Context

Ask:

```
"What was the context for this decision?

1. What problem or opportunity prompted this?
2. What constraints were you working with?
3. Was there time pressure or other forcing functions?
4. Who were the stakeholders involved?"
```

---

## Step 3: Document Options

Ask:

```
"What options were considered?

For each option, I'll document:
- What it was
- Pros and cons
- Why it was or wasn't chosen"
```

**Options template:**

```markdown
### Option 1: [Name]

**Description:** [What this option would do]

**Pros:**

- [Pro 1]
- [Pro 2]

**Cons:**

- [Con 1]
- [Con 2]

**Verdict:** [Chosen / Rejected / Deferred]
**Reason:** [Why this was or wasn't chosen]
```

---

## Step 4: Generate Decision Record

```markdown
# Decision Record: [Title]

**Status:** [Proposed / Accepted / Deprecated / Superseded]
**Date:** [When decision was made]
**Decision Makers:** [Who made it]
**Stakeholders:** [Who was consulted]

---

## Summary

[One-sentence summary of the decision]

---

## Context

### Problem/Opportunity

[What prompted this decision]

### Constraints

- [Constraint 1]
- [Constraint 2]

### Forcing Functions

- [Deadline / Event / Dependency that required a decision]

---

## Options Considered

### Option 1: [Name] ✓ Chosen

**Description:** [What this option does]

**Pros:**

- [Pro 1]
- [Pro 2]

**Cons:**

- [Con 1]

**Why chosen:** [Specific reason this won]

---

### Option 2: [Name] ✗ Rejected

**Description:** [What this option would do]

**Pros:**

- [Pro 1]

**Cons:**

- [Con 1]
- [Con 2]

**Why rejected:** [Specific reason this lost]

---

### Option 3: [Name] ⏸ Deferred

**Description:** [What this option would do]

**Why deferred:** [Why this might be reconsidered later]
**Revisit when:** [Trigger for reconsideration]

---

## Decision

**We decided to:** [Clear statement of the decision]

**Primary reasons:**

1. [Reason 1]
2. [Reason 2]
3. [Reason 3]

---

## Consequences

### What this enables:

- [Positive outcome 1]
- [Positive outcome 2]

### What this prevents:

- [Trade-off 1]
- [Trade-off 2]

### What this requires:

- [Action/resource needed]
- [Ongoing commitment]

---

## Review

**Revisit this decision:** [Date or trigger]

**Reconsider if:**

- [Condition 1 changes]
- [Assumption proves wrong]
- [New option becomes available]

---

## References

- [Link to related PRD]
- [Link to discussion thread]
- [Link to research]
```

---

## Decision Statuses

| Status         | Meaning                  | When to Use                   |
| -------------- | ------------------------ | ----------------------------- |
| **Proposed**   | Under discussion         | Before decision is final      |
| **Accepted**   | Decision made            | Active decision               |
| **Deprecated** | No longer applies        | Context changed significantly |
| **Superseded** | Replaced by new decision | Link to new decision          |

---

## Quick Format (for Slack/Email)

When you need a lightweight version:

```markdown
## Decision: [Title]

**Context:** [1-2 sentences on why this came up]

**Options:**

1. [Option A] — [Key trade-off]
2. [Option B] — [Key trade-off]
3. [Option C] — [Key trade-off]

**Decision:** We're going with [Option X] because [key reason].

**Trade-off accepted:** [What we're giving up]

**Revisit if:** [Condition changes]
```

---

## Common Decision Types

### Technical Decisions

- Architecture choices
- Technology stack
- Integration approaches
- Build vs. buy

### Product Decisions

- Feature scope
- Prioritization choices
- MVP definition
- Sunset decisions

### Process Decisions

- Workflow changes
- Tool adoption
- Team structure
- Communication practices

### Strategic Decisions

- Market positioning
- Pricing changes
- Partnership choices
- Investment allocation

---

## Anti-Patterns to Avoid

**Don't do this:**

- Record the decision without the reasoning
- Skip the options that were rejected
- Forget to note constraints
- Leave out who decided

**Do this instead:**

- Always answer "why" not just "what"
- Document rejected options (they'll come up again)
- Note what made this decision necessary
- Attribute decisions clearly

---

## When to Create a Decision Record

Create a decision record when:

- [ ] Multiple viable options exist
- [ ] Stakeholders have different opinions
- [ ] The decision is hard to reverse
- [ ] New team members will ask "why?"
- [ ] You might want to revisit it later
- [ ] It affects multiple teams/areas

Don't create a decision record for:

- Trivial choices
- Obvious decisions
- Temporary workarounds (unless they become permanent)

---

## Output Quality

Before delivering:

- [ ] Context explains WHY this decision came up
- [ ] All considered options are documented
- [ ] Trade-offs are honest (not just pros for chosen option)
- [ ] Decision is clearly stated
- [ ] Consequences include negatives
- [ ] Review trigger is defined
