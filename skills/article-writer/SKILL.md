---
name: atelier.article-writer
description: When the user wants to write a blog post, article, or long-form content piece. Also use when the user mentions "write an article," "blog post," "content piece," "thought leadership," "guest post," or "write about [topic]." Returns complete draft with structure, citations, and SEO metadata. For copy on marketing pages, see copywriting.
category: Content
---

# Article Writer Skill

Write articles that establish authority.

**Use this for**: Blog posts, thought leadership, long-form content, research-backed articles
**Result**: Comprehensive, well-researched articles in your voice

---

## How This Works

I'll help you:

1. Define the article angle and structure
2. Research supporting information
3. Write a complete draft
4. Polish for publication

## Project Knowledge

Before writing, check for project knowledge files:

- `knowledge/brand-voice.md` - Voice and tone guidelines
- `knowledge/audience.md` - Target audience details
- `knowledge/positioning.md` - Brand positioning
- `knowledge/content-guidelines.md` - Content structure guidelines

Read available files to ensure the article matches the project's voice and resonates with the target audience.

---

## Quick Reference

| Command                           | What It Does               |
| --------------------------------- | -------------------------- |
| `/article-writer`                 | Start interactive session  |
| `/article-writer [topic]`         | Write about specific topic |
| `/article-writer outline [topic]` | Create outline first       |

---

## The Conversation

### Step 1: Define the Article

Ask:

```
"What article are we writing?

- Topic or title idea?
- Who's the reader? (Role, expertise level, what they need)
- Goal? (Educate, persuade, inspire, inform)
- Length target? (500, 1000, 2000+ words)
- Any specific angle or thesis?"
```

### Step 2: Research Phase

Ask:

```
"What research approach?

1. I'll research using web search (find stats, trends, expert opinions)
2. You'll provide sources/info for me to use
3. Hybrid - I'll research and you'll add specific sources
4. No research needed - opinion/experience piece"
```

If researching:

- Search for recent data, statistics
- Find expert opinions, studies
- Check competitor content on topic
- Look for unique angles

### Step 3: Create Outline

Before writing, propose:

```markdown
## Proposed Outline

**Title:** [Working title]

**Hook:** [Opening concept]

**Main Sections:**

1. [Section 1] - [What it covers]
2. [Section 2] - [What it covers]
3. [Section 3] - [What it covers]
4. [Section 4] - [What it covers]

**Conclusion:** [How it ends]

**Key Points to Make:**

- [Point 1]
- [Point 2]
- [Point 3]

Does this structure work, or should we adjust?
```

### Step 4: Write the Article

Apply voice from the project context and write:

```markdown
# [Title]

[Hook - grab attention in first line]

[Introduction - set up the problem or opportunity]

---

## [Section 1 Header]

[Content with supporting research]

[Examples or data points]

## [Section 2 Header]

[Content continuing the argument]

[Quotes or citations if relevant]

## [Section 3 Header]

[Building to conclusion]

## [Conclusion]

[Wrap up with clear takeaway]

[Call to action if appropriate]

---

_[Author bio or attribution]_
```

### Step 5: Polish

After draft, offer:

```
"Here's your draft. Want me to:

1. Add more research/examples
2. Adjust the tone
3. Make it shorter/longer
4. Strengthen a specific section
5. Add SEO optimization
6. It's good - finalize it"
```

---

## Article Types

### Educational/How-To

- Clear structure with steps
- Practical, actionable advice
- Examples and templates
- Scannable formatting

### Thought Leadership

- Strong point of view
- Industry insights
- Provocative questions
- Original frameworks

### Research-Based

- Data-driven arguments
- Multiple sources cited
- Balanced perspectives
- Credibility signals

### Opinion/Commentary

- Clear thesis statement
- Personal experience
- Acknowledges counterpoints
- Strong voice

### Case Study/Story

- Narrative structure
- Specific details
- Results and lessons
- Relatable challenges

---

## Writing Principles

### Structure

1. **Hook** - First sentence grabs attention
2. **Setup** - Why this matters to reader
3. **Substance** - The meat of the content
4. **Support** - Evidence and examples
5. **Summary** - Clear takeaway
6. **Send-off** - What to do next

### Voice

- Match project voice settings
- Write like the reader talks
- Be specific, not vague
- Use active voice
- Vary sentence length

### Research Integration

- Cite credible sources
- Use recent data when possible
- Attribute quotes properly
- Balance data with narrative

---

## Research Best Practices

When using WebSearch:

- Search for "[topic] statistics 2024 2025"
- Look for "[topic] research study"
- Find "[topic] expert opinion"
- Check industry reports

Evaluate sources:

- Recency (prefer last 2 years)
- Credibility (reputable publications)
- Relevance (directly supports point)

---

## Output Format

```markdown
# [Title]

_[Subtitle or summary line if needed]_

[Article content with proper formatting]

---

## Key Takeaways

- [Takeaway 1]
- [Takeaway 2]
- [Takeaway 3]

---

## Sources

- [Source 1]
- [Source 2]

---

**Article Stats:**

- Word count: [X]
- Reading time: [X min]
- SEO keyword: [If optimized]
```

---

## SEO Optimization

If optimizing for search:

- Target keyword in title
- Keyword in first 100 words
- Keyword in H2s naturally
- Meta description suggestion
- Internal linking opportunities

Connect to `/seo-optimizer` for full optimization.

---

## Connecting to Other Skills

- **seo-optimizer**: Get keyword research first
- **content-strategist**: Fits into larger strategy
- **content-repurposer**: Turn article into other formats
- **creative-trend-scout**: Research before writing

---

## Output Quality

Before delivering:

- [ ] Matches project voice
- [ ] Well-researched (if applicable)
- [ ] Properly structured
- [ ] Engaging hook
- [ ] Clear takeaways
- [ ] Appropriate length
- [ ] Formatted for readability
