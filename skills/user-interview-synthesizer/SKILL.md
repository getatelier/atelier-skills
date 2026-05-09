---
name: atelier.user-interview-synthesizer
description: 'When the user wants to synthesize user interviews, customer calls, or research notes into actionable insights. Also use when the user mentions "interview synthesis," "user research," "customer interviews," "JTBD," "jobs to be done," "pain points," or "research findings." Returns themes, jobs-to-be-done, and pain points with verbatim quotes. Input: transcripts or notes.'
category: Product
integrations:
  required: []
  optional: []
---

# User Interview Synthesizer

Transform raw interview notes into structured insights without losing the user's voice.

**Use this for**: Synthesizing user interviews, extracting research insights, preparing stakeholder presentations
**Result**: Structured synthesis with verbatim quotes, themes, and actionable insights

---

## Why This Matters

Reddit research on PM pain points revealed:

> "Execs ask, 'Where did that insight come from?' If you can't point to the verbatim quote, credibility drops."

This skill:

1. **Preserves original quotes** — Never generates fake quotes
2. **Maintains context** — Links insights to specific interviews
3. **Supports discovery** — Helps PMs do MORE research, not skip it

---

## Step 1: Gather Interview Materials

Ask:

```
"Share your interview notes or transcript.

You can:
1. Paste the text directly
2. Share a file path to read
3. Share multiple interviews for cross-analysis

What format is your interview in?"
```

**If file path provided:**
Read the file(s) and confirm content loaded.

**If multiple interviews:**
Track each separately for attribution.

---

## Step 2: Understand the Research Goal

Ask:

```
"What are you trying to learn from this research?

1. General discovery (open-ended themes)
2. Validate a hypothesis (specific question)
3. Understand a specific behavior
4. Compare across user segments
5. Other (describe)"
```

Follow-up based on answer:

**For hypothesis validation:**

- "What's the hypothesis you're testing?"
- "What would confirm or refute it?"

**For behavior understanding:**

- "What specific behavior are you exploring?"
- "What triggers and barriers are you looking for?"

---

## Step 3: Extract Verbatim Quotes

**Critical: Never generate fake quotes.**

Scan the interview for:

1. **Pain point expressions** — Frustration, complaints, workarounds
2. **Goal statements** — What they're trying to achieve
3. **Behavior descriptions** — How they do things today
4. **Emotional language** — Strong feelings, emphasis
5. **Surprises** — Unexpected insights

For each quote, capture:

```
"[Exact quote from interview]"
— [Interviewee identifier], [Context/Question that prompted this]
```

---

## Step 4: Identify Themes

Group quotes into themes. A theme needs:

- **2+ quotes** supporting it (from same or different interviews)
- **Clear label** (not vague)
- **So-what implication** (why this matters)

**Theme format:**

```markdown
### Theme: [Clear, specific label]

**Strength:** [Strong/Moderate/Emerging] based on [X] mentions

**Evidence:**

> "[Quote 1]"
> — Interviewee A

> "[Quote 2]"
> — Interviewee B

**Implication:** [What this means for the product]
```

---

## Step 5: Extract Jobs-to-be-Done

Identify what users are trying to accomplish:

```markdown
### Jobs-to-be-Done

**Functional Jobs:**

- When [situation], I want to [action], so I can [outcome]
  - Evidence: "[Supporting quote]"

**Emotional Jobs:**

- I want to feel [emotion] when [situation]
  - Evidence: "[Supporting quote]"

**Social Jobs:**

- I want to be seen as [perception] by [audience]
  - Evidence: "[Supporting quote]"
```

---

## Step 6: Note Surprises

Capture unexpected findings:

```markdown
### Surprises & Unexpected Insights

**Surprise 1:** [What you didn't expect]

> "[Quote that revealed this]"
> **Implication:** [Why this matters]

**Surprise 2:** [What you didn't expect]

> "[Quote that revealed this]"
> **Implication:** [Why this matters]
```

---

## Step 7: Generate Synthesis Output

Compile into this structure:

```markdown
# User Interview Synthesis

**Date:** [Today]
**Interviews Analyzed:** [Count]
**Research Goal:** [From Step 2]

---

## Executive Summary

[2-3 sentences: Key findings and recommended actions]

---

## Key Themes

### 1. [Theme Name]

**Strength:** [Strong/Moderate/Emerging]

**Evidence:**

> "[Quote]" — [Source]
> "[Quote]" — [Source]

**Implication:** [What to do about it]

### 2. [Theme Name]

[Same structure]

### 3. [Theme Name]

[Same structure]

---

## Jobs-to-be-Done

| Job Type   | Job Statement                   | Evidence  |
| ---------- | ------------------------------- | --------- |
| Functional | When X, I want to Y, so I can Z | "[Quote]" |
| Emotional  | I want to feel X when Y         | "[Quote]" |

---

## Pain Points (Ranked)

| Pain Point | Severity     | Frequency    | Quote     |
| ---------- | ------------ | ------------ | --------- |
| [Pain]     | High/Med/Low | [X mentions] | "[Quote]" |

---

## Surprises

1. **[Surprise]**: [Explanation]
   > "[Supporting quote]"

---

## Open Questions

After this research, we still need to learn:

- [ ] [Question for follow-up research]
- [ ] [Question for follow-up research]

---

## Recommended Next Steps

1. **[Action]** — Based on [Theme/Finding]
2. **[Action]** — Based on [Theme/Finding]
3. **[Action]** — Based on [Theme/Finding]

---

## Appendix: Full Quote Bank

### Interviewee A

- "[Quote 1]" — Context: [Question/Topic]
- "[Quote 2]" — Context: [Question/Topic]

### Interviewee B

- "[Quote 1]" — Context: [Question/Topic]
```

---

## Multi-Interview Analysis

When analyzing multiple interviews:

1. **Track attribution** — Which interview each quote comes from
2. **Note frequency** — How many interviews mention each theme
3. **Compare segments** — If interviews span different user types
4. **Flag contradictions** — When users disagree, note both perspectives

```markdown
### Cross-Interview Patterns

| Theme     | Interview 1 | Interview 2 | Interview 3 |
| --------- | ----------- | ----------- | ----------- |
| [Theme A] | ✓ Strong    | ✓ Mentioned | —           |
| [Theme B] | —           | ✓ Strong    | ✓ Strong    |

### Segment Differences

**Power Users say:** "[Quote]"
**New Users say:** "[Contrasting quote]"
**Implication:** [What this difference means]
```

---

## Anti-Patterns to Avoid

**Never do this:**

- Generate quotes that weren't in the interview
- Summarize without preserving original language
- Skip attribution (who said what)
- Ignore context (what prompted the quote)
- Over-interpret (claim more than evidence supports)

**Always do this:**

- Use exact quotes with attribution
- Note the question/context that prompted the response
- Distinguish between "said once" and "pattern"
- Flag your interpretations vs. direct evidence
- Preserve emotional language and emphasis

---

## Output Quality

Before delivering:

- [ ] All quotes are verbatim (not paraphrased)
- [ ] All quotes have attribution
- [ ] Themes have 2+ supporting quotes
- [ ] Surprises are genuinely unexpected
- [ ] Implications are actionable
- [ ] Open questions identify gaps
