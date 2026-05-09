---
name: atelier.content-repurposer
description: 'When the user wants to repurpose existing content into different formats or platforms. Also use when the user mentions "repurpose," "turn this into," "adapt for LinkedIn," "make a thread from," "newsletter version," or "reuse this content." Transforms articles or videos into social posts, threads, and newsletters. Input: source content URL or text.'
category: Content
---

# Content Repurposer Skill

Turn one piece of content into many.

**Use this for**: Repurposing blogs, podcasts, videos into social posts, newsletters, threads
**Result**: Multiple content pieces from one source, all in your voice

---

## How This Works

Give me one piece of content, and I'll create:

1. Social media posts (multiple platforms)
2. Newsletter snippets
3. Twitter/X threads
4. LinkedIn posts
5. Quote graphics text
6. Email teasers
7. And more based on your needs

---

## Quick Reference

| Command                          | What It Does               |
| -------------------------------- | -------------------------- |
| `/content-repurposer`            | Start interactive session  |
| `/content-repurposer [file/url]` | Repurpose specific content |

---

## Supported Source Formats

- Blog posts / articles
- Podcast transcripts
- Video scripts / transcripts
- Newsletter issues
- Long-form social posts
- Presentation content
- Documentation

---

## Interactive Flow

### Step 1: Get the Source Content

Ask:

```
"What content do you want to repurpose?

1. Paste the content here
2. Share a file path to read
3. Share a URL to analyze

Also tell me: What's the main topic/theme of this content?"
```

### Step 2: Understand the Goal

Ask:

```
"What formats do you need?

1. Social media pack (all platforms)
2. Twitter/X thread
3. LinkedIn posts
4. Newsletter snippet
5. Quote cards (text for graphics)
6. Email teaser
7. All of the above
8. Custom selection"
```

### Step 3: Check Voice

Use the project context for:

- Brand voice (tone, attributes)
- Target audience
- Any platform-specific guidelines

### Step 4: Extract Key Elements

From the source content, identify:

- Main thesis/message
- Key points (3-5)
- Best quotes
- Statistics/data
- Stories/examples
- Call to action

### Step 5: Create Repurposed Content

**Twitter/X Thread:**

```markdown
## Twitter Thread (X posts)

**Hook (Tweet 1):**
[Attention-grabbing opener]

**Thread:**
1/ [First point]

2/ [Second point]

3/ [Third point]

...

[Final tweet with CTA]

---

Character counts: ✓ All under 280
```

**LinkedIn Post:**

```markdown
## LinkedIn Post

[Hook line - stops the scroll]

[2-3 short paragraphs expanding the idea]

[Key insight or takeaway]

[Call to action / question for engagement]

---

Formatting: Uses line breaks for readability
Length: ~150-300 words
```

**Instagram Caption:**

```markdown
## Instagram Caption

[Hook - first line visible in preview]

[Story or insight - 2-3 short paragraphs]

[Value takeaway]

[CTA]

.
.
.

#hashtags #relevant #toyourtopic

---

Length: Under 2,200 characters
```

**Newsletter Snippet:**

```markdown
## Newsletter Snippet

**Subject line options:**

1. [Option 1]
2. [Option 2]
3. [Option 3]

**Preview text:**
[First 50-100 chars shown in inbox]

**Content:**
[Condensed version for newsletter, 150-300 words]

[Link to full content]
```

**Quote Cards:**

```markdown
## Quote Card Text

**Quote 1:**
"[Impactful quote]"
— [Attribution]

**Quote 2:**
"[Another quote]"
— [Attribution]

**Quote 3:**
"[Third option]"
— [Attribution]

---

Keep under 150 characters for legibility
```

**Email Teaser:**

```markdown
## Email Teaser

**Subject:** [Compelling subject line]

**Body:**
[Short teaser that creates curiosity]

[One key benefit or insight]

[CTA to read/watch/listen]

---

Length: 50-100 words
```

---

## Full Output Format

```markdown
# Content Repurpose Pack

**Source:** [Original content title]
**Theme:** [Main topic]
**Created:** [Date]

---

## Key Elements Extracted

- **Main message:** [Thesis]
- **Key points:** [List]
- **Best quotes:** [List]
- **Data/stats:** [If any]

---

## Twitter/X Thread

[Content]

---

## LinkedIn Post

[Content]

---

## Instagram Caption

[Content]

---

## Newsletter Snippet

[Content]

---

## Quote Cards

[Content]

---

## Email Teaser

[Content]

---

## Usage Notes

- Best posting times: [If known]
- Suggested visuals: [Ideas]
- Hashtags by platform: [Lists]
```

---

## Platform Guidelines

| Platform   | Length          | Tone                     | Best For               |
| ---------- | --------------- | ------------------------ | ---------------------- |
| Twitter/X  | 280 chars       | Punchy, direct           | Hot takes, threads     |
| LinkedIn   | 150-300 words   | Professional, insightful | Thought leadership     |
| Instagram  | 2,200 chars max | Visual, personal         | Behind-scenes, stories |
| Newsletter | 150-500 words   | Conversational           | Deep dives, exclusives |

---

## Voice Consistency

Ensure all repurposed content:

- Matches project voice tone
- Uses consistent terminology
- Maintains brand personality
- Adapts format, not message

---

## Output Quality

Before delivering:

- [ ] All formats requested are included
- [ ] Character limits respected
- [ ] Voice is consistent across pieces
- [ ] Each piece stands alone
- [ ] CTAs are appropriate per platform
- [ ] Hashtags are relevant (where applicable)
