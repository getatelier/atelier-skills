---
name: atelier.brand-voice-extractor
description: When the user wants to define, extract, or document their brand voice from existing content. Also use when the user mentions "brand voice," "tone of voice," "writing style guide," "how we sound," "voice and tone," or "brand personality." Returns voice guide with tone characteristics, vocabulary patterns, and usage examples.
category: Marketing
---

# Brand Voice Extractor Skill

Capture what makes a voice unique.

**Use this for**: Documenting brand voice, analyzing client voice, creating voice guides
**Result**: A comprehensive voice profile that can be used across all content

---

## How This Works

Give me writing samples, and I'll:

1. Analyze the voice patterns
2. Identify tone and personality
3. Extract key characteristics
4. Create a reusable voice guide

---

## Quick Reference

| Command                           | What It Does              |
| --------------------------------- | ------------------------- |
| `/brand-voice-extractor`          | Start interactive session |
| `/brand-voice-extractor [source]` | Analyze specific content  |

---

## Integration

- **Notion** (optional): Save voice guide to Notion database

---

## The Conversation

### Step 1: Gather Samples

Ask:

```
"To capture voice accurately, I need examples. Please share:

1. 3-5 pieces of content that represent the ideal voice
2. Or paste content directly
3. Or point me to files to read

Best samples: Blog posts, about page, emails, social posts, founder writing

Also helpful: Examples of what the voice should NOT sound like."
```

### Step 2: Clarify Context

Ask:

```
"A few questions about this voice:

- Whose voice is this? (Brand, person, product)
- Who's the audience?
- What's the main goal of communication? (Inform, persuade, connect, educate)
- Any specific words or phrases that MUST be used?
- Any words or phrases to AVOID?"
```

### Step 3: Analyze Patterns

From the samples, identify:

**Tone Dimensions:**

- Formal ←→ Casual
- Serious ←→ Playful
- Respectful ←→ Irreverent
- Enthusiastic ←→ Matter-of-fact
- Technical ←→ Accessible

**Sentence Patterns:**

- Average sentence length
- Use of questions
- Use of lists/bullets
- Paragraph structure

**Vocabulary:**

- Jargon level
- Complexity
- Repeated words/phrases
- Power words

**Personality Traits:**

- What character comes through?
- How do they make readers feel?
- What's their relationship to the reader?

**Unique Markers:**

- Distinctive phrases
- Recurring structures
- Signature elements

### Step 4: Create Voice Guide

```markdown
# Voice Guide: [Brand/Person Name]

**Created:** [Date]
**Based on:** [X samples analyzed]

---

## Voice Summary

**In one sentence:** [How to describe this voice]

**Personality:** [3-5 adjectives]

**Relationship to reader:** [How they relate to audience]

---

## Tone Spectrum

| Dimension | Position                     | Notes      |
| --------- | ---------------------------- | ---------- |
| Formality | [Casual/Balanced/Formal]     | [Examples] |
| Energy    | [Calm/Balanced/Energetic]    | [Examples] |
| Humor     | [Serious/Occasional/Playful] | [Examples] |
| Authority | [Peer/Guide/Expert]          | [Examples] |

---

## Voice Characteristics

### 1. [Characteristic Name]

**What it means:** [Explanation]
**How it shows up:** [Examples from samples]
**Do this:** [Guidance]
**Avoid this:** [Anti-examples]

### 2. [Characteristic Name]

[Same structure]

### 3. [Characteristic Name]

[Same structure]

---

## Writing Patterns

### Sentence Style

- Average length: [Short/Medium/Long]
- Structure preference: [Simple/Complex/Varied]
- Opening style: [How they start pieces]

### Paragraph Style

- Length: [Short/Medium/Long]
- Flow: [Direct/Story-like/Building]

### Punctuation & Formatting

- Em dashes: [Usage]
- Exclamation points: [Frequency]
- Questions: [How used]
- Lists: [Style preference]

---

## Vocabulary Guide

### Signature Words

[Words that appear frequently and feel core to the voice]

### Power Phrases

[Phrases that are distinctively theirs]

### Words to Avoid

[Words that feel off-brand]

### Jargon Policy

[When to use/avoid industry terms]

---

## Examples

### This Sounds Like Us

> "[Quote that exemplifies the voice]"

> "[Another example]"

### This Doesn't Sound Like Us

> "[Anti-example]"
> Why: [Explanation of what's wrong]

---

## Quick Reference Card

**Writing for [Brand]? Remember:**

1. [Key principle 1]
2. [Key principle 2]
3. [Key principle 3]

**Before publishing, check:**

- [ ] Would [persona] actually say this?
- [ ] Does it feel [voice adjective]?
- [ ] Would our audience relate?

---

## Application by Content Type

| Content | Emphasis | Watch For |
| ------- | -------- | --------- |
| Website | [Notes]  | [Notes]   |
| Email   | [Notes]  | [Notes]   |
| Social  | [Notes]  | [Notes]   |
| Docs    | [Notes]  | [Notes]   |
```

---

## Saving to Notion

If user wants to save to Notion:

```
"Should I save this voice guide to Notion?

- I'll need access to your Notion workspace
- Choose a database or page to save to
- The guide will be formatted for Notion"
```

---

## Saving to Knowledge Folder

After extraction, offer to save the voice guide:

```
"Would you like me to save this voice guide to your project knowledge?

I'll save it to `knowledge/brand-voice.md` where other Atelier skills can use it automatically.

This means your voice will be applied consistently across:
- Article writing
- Website copy
- Social content
- Email campaigns"
```

If user confirms, write the voice guide to `knowledge/brand-voice.md`.

## Using the Voice Guide

After extraction, the voice guide can:

1. Be saved to `knowledge/brand-voice.md` for other skills to use
2. Be referenced in content briefs
3. Be shared with team/writers
4. Be used to train the content workflow

---

## Tips for Better Extraction

1. **More samples = better accuracy**
2. **Include variety** - Different content types
3. **Include the best examples** - What they're proudest of
4. **Note context** - Who wrote what and when
5. **Update periodically** - Voice evolves

---

## Output Quality

Before delivering:

- [ ] Based on actual sample analysis
- [ ] Specific, not generic
- [ ] Includes concrete examples
- [ ] Actionable for writers
- [ ] Anti-examples included
- [ ] Quick reference provided
