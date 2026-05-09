---
name: atelier.prd-validator-checklist
description: When the user wants to review, score, or validate an existing PRD draft for completeness and quality. Also use when the user mentions "review my PRD," "is this PRD complete," "PRD feedback," "check my spec," or "validate requirements." This validates existing drafts — for creating new PRDs, see prd-problem-first. Returns score, gaps, and improvement suggestions.
category: Product
integrations:
  required: []
  optional: []
---

# PRD Validator Checklist

Validate your PRD for completeness, clarity, and quality before sharing with stakeholders.

**Use this for**: Reviewing PRD drafts, catching gaps, improving clarity
**Result**: Scored assessment with specific improvement recommendations

---

## Why Validation Over Generation

Reddit research on PM pain points revealed:

> "I use AI as a second pair of eyes for validation rather than generation."

> "Starting with own work, then asking AI to find blind spots."

This skill validates YOUR PRD. It doesn't generate content — it finds gaps in content you've written.

---

## Step 1: Receive the PRD

Ask:

```
"Share your PRD for review.

You can:
1. Paste the content directly
2. Share a file path

I'll review it against PM best practices and flag issues."
```

---

## Step 2: Run Validation Checklist

Score each section 0-2:

- **0** = Missing or severely lacking
- **1** = Present but needs improvement
- **2** = Complete and clear

### Section Scores

```markdown
## PRD Validation Results

**PRD:** [Title]
**Date:** [Today]
**Overall Score:** [X/20] — [Excellent/Good/Needs Work/Major Issues]

---

### 1. Problem Clarity (0-2): [SCORE]

**Checklist:**

- [ ] Problem is user-centric (not feature-centric)
- [ ] Specific user/persona identified
- [ ] Pain described in user terms
- [ ] "Why now?" is clear

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 2. Evidence & Research (0-2): [SCORE]

**Checklist:**

- [ ] User research cited (interviews, surveys)
- [ ] Data referenced (metrics, support tickets)
- [ ] Quotes or specific examples included
- [ ] Source of insights traceable

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 3. Success Metrics (0-2): [SCORE]

**Checklist:**

- [ ] Primary metric defined
- [ ] Baseline value stated (or marked unknown)
- [ ] Target value specific and time-bound
- [ ] Secondary metrics included
- [ ] Anti-metrics considered

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 4. Scope Definition (0-2): [SCORE]

**Checklist:**

- [ ] "In scope" explicitly listed
- [ ] "Out of scope" explicitly listed
- [ ] "Open questions" acknowledged
- [ ] MVP vs. future phases clear
- [ ] Dependencies noted

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 5. User Stories & Acceptance Criteria (0-2): [SCORE]

**Checklist:**

- [ ] User stories follow "As a X, I want Y, so that Z"
- [ ] Acceptance criteria are testable
- [ ] Edge cases considered
- [ ] Error states defined
- [ ] No vague criteria ("works well", "is intuitive")

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 6. Technical Considerations (0-2): [SCORE]

**Checklist:**

- [ ] Technical constraints acknowledged
- [ ] Integration points identified
- [ ] Performance requirements stated
- [ ] Security/privacy considered
- [ ] Left room for engineering input

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 7. Risks & Mitigations (0-2): [SCORE]

**Checklist:**

- [ ] Key risks identified
- [ ] Likelihood and impact assessed
- [ ] Mitigation strategies proposed
- [ ] Kill criteria defined (when to stop)

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 8. Clarity & Structure (0-2): [SCORE]

**Checklist:**

- [ ] Scannable (headers, bullets, short paragraphs)
- [ ] No jargon without explanation
- [ ] Consistent terminology
- [ ] Logical flow
- [ ] Appropriate length (not too long, not too short)

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 9. Stakeholder Readiness (0-2): [SCORE]

**Checklist:**

- [ ] Audience-appropriate detail level
- [ ] Key decisions called out
- [ ] Discussion points flagged
- [ ] Next steps clear
- [ ] Owner/author identified

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]

---

### 10. Testability (0-2): [SCORE]

**Checklist:**

- [ ] Can QA write tests from this?
- [ ] Success criteria measurable
- [ ] Edge cases enumerable
- [ ] No ambiguous requirements
- [ ] Definition of done is clear

**Issues found:**

- [Issue or "None"]

**Recommendation:**

- [Specific improvement or "Looks good"]
```

---

## Step 3: Identify Critical Issues

Highlight the most important problems:

```markdown
## Critical Issues (Fix Before Sharing)

1. **[Issue]** — [Why it matters]
   - Current: [What it says now]
   - Suggested: [What it should say]

2. **[Issue]** — [Why it matters]
   - Current: [What it says now]
   - Suggested: [What it should say]
```

---

## Step 4: Flag Vague Language

Scan for and flag problematic phrases:

```markdown
## Vague Language Detected

| Line/Section | Phrase                 | Problem            | Suggestion                            |
| ------------ | ---------------------- | ------------------ | ------------------------------------- |
| [Location]   | "intuitive experience" | Not testable       | "User completes X in <Y seconds"      |
| [Location]   | "improve performance"  | No baseline/target | "Reduce load time from 3s to <1s"     |
| [Location]   | "better UX"            | Subjective         | "Increase task completion rate by X%" |
| [Location]   | "seamless integration" | Undefined          | "API responds in <200ms"              |
```

**Common vague phrases to flag:**

- "intuitive", "seamless", "delightful"
- "improve", "better", "enhance" (without metrics)
- "users want", "customers expect" (without evidence)
- "simple", "easy", "straightforward" (without criteria)
- "fast", "performant", "scalable" (without numbers)

---

## Step 5: Check for Blind Spots

Look for commonly forgotten elements:

```markdown
## Potential Blind Spots

### Error States

- [ ] What happens when X fails?
- [ ] How are errors communicated to users?
- [ ] What's the recovery path?

### Edge Cases

- [ ] Empty states (no data)
- [ ] Boundary conditions (max/min values)
- [ ] Permission variations (admin vs. user)
- [ ] International considerations (languages, timezones)

### Dependencies

- [ ] Other teams needed?
- [ ] External services?
- [ ] Data migrations?
- [ ] Feature flags?

### Post-Launch

- [ ] How will we monitor?
- [ ] What's the rollout plan?
- [ ] Support documentation needed?
- [ ] Rollback plan?
```

---

## Step 6: Generate Summary Report

```markdown
# PRD Validation Summary

**PRD:** [Title]
**Score:** [X/20]
**Verdict:** [Ready / Almost Ready / Needs Work / Major Revision]

---

## Score Breakdown

| Section             | Score | Status  |
| ------------------- | ----- | ------- |
| Problem Clarity     | [0-2] | [✓/!/?] |
| Evidence & Research | [0-2] | [✓/!/?] |
| Success Metrics     | [0-2] | [✓/!/?] |
| Scope Definition    | [0-2] | [✓/!/?] |
| User Stories        | [0-2] | [✓/!/?] |
| Technical           | [0-2] | [✓/!/?] |
| Risks               | [0-2] | [✓/!/?] |
| Clarity             | [0-2] | [✓/!/?] |
| Stakeholder Ready   | [0-2] | [✓/!/?] |
| Testability         | [0-2] | [✓/!/?] |

Legend: ✓ = Good, ! = Needs attention, ? = Missing

---

## Top 3 Improvements

1. **[Most important fix]**
2. **[Second most important]**
3. **[Third most important]**

---

## Vague Language to Fix

[Count] instances of vague language flagged.

Most critical:

- "[Phrase]" → "[Suggested replacement]"
- "[Phrase]" → "[Suggested replacement]"

---

## Blind Spots to Address

- [ ] [Blind spot 1]
- [ ] [Blind spot 2]
- [ ] [Blind spot 3]

---

## Verdict

**[Ready to share / Fix critical issues first / Needs major work]**

[Brief explanation of what's needed before this PRD is stakeholder-ready]
```

---

## Offer to Help Fix

After validation, offer:

```
"I've identified [X] issues to address.

Would you like me to:
1. Help rewrite specific sections
2. Suggest acceptance criteria for vague requirements
3. Generate missing risk analysis
4. Something else

Or if you'd prefer, just take this feedback and revise on your own."
```

---

## Output Quality

Before delivering validation:

- [ ] Each section scored with rationale
- [ ] Issues are specific (not vague)
- [ ] Suggestions are actionable
- [ ] Vague language is flagged with alternatives
- [ ] Critical issues are prioritized
- [ ] Verdict is honest and clear
