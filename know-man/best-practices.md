---
title: "Best Practices"
description: "What makes great content on know.imbila.ai — structure, readability, gating strategy, agent-friendliness, and the South African context that makes Know content distinctive."
date: 2026-03-26
author: "Craig Leppan"
access_tier: "free"
topics: ["know-platform", "contributing", "best-practices"]
industries: []
difficulty: "beginner"
preview_sections: 5
toc: true
draft: false
---

## Write for two audiences

Every page on Know is read by humans and machines. Your content should serve both without compromise.

For humans, that means clear language, practical examples, logical structure, and enough context that someone can act on what they've read. For machines — AI agents, search engines, structured data consumers — that means clean markdown, accurate front matter, descriptive headings, and metadata that correctly represents the content.

The good news: writing that's clear for humans is almost always clear for machines. The front matter does the rest.

## Start with the reader's question

The best Know content answers a question the reader already has. Before you write, define that question. Put it in your description field.

Weak: `description: "An overview of RAG technology."`

Strong: `description: "How retrieval-augmented generation works, what it costs to deploy, and how South African enterprises are using it to build smarter internal tools."`

The strong version tells both a human and an agent exactly what they'll get. It contains the search terms someone would actually type.

## Structure for scanning

Most readers scan before they read. Structure your content so scanning works:

**Headings tell the story.** A reader should understand the shape of your content just by reading the H2s in the table of contents. "What is RAG?" → "How the architecture works" → "Implementation patterns" → "Cost reality check" → "Where to start" tells a complete story at the heading level.

**First sentences carry weight.** The first sentence of each section should summarise what follows. Readers who are scanning will read these and skip the rest. Make them count.

**Short paragraphs.** One to three sentences per paragraph. Long blocks of text are hostile to scanning, especially on mobile. If a paragraph runs past four sentences, break it.

**Tables over lists for comparisons.** When you're comparing options, approaches, or tools, a table is almost always clearer than bullet points. Tables are also better for agent consumption.

## The gating sweet spot

Content gating is a balance. Gate too early and readers leave without getting value — you lose the lead and the trust. Gate too late and there's no reason to authenticate.

The rule: **deliver genuine value before the gate.** The free preview should give the reader something useful — a framework, a key insight, a practical takeaway. The gated section should go deeper — implementation details, code examples, cost breakdowns, case studies.

For explainers, `preview_sections: 2` or `3` usually works. Give the "what" and "why" for free, gate the "how" and "deep dive."

For manuals, `preview_sections: 1` is fine — the overview section tells the reader what the manual covers, and they authenticate to access the step-by-step content.

For reference docs, consider making everything free. Reference material is most valuable when it's frictionless. The authentication data comes from the manuals and reports that reference docs point to.

## Write with South Africa in mind

Know is built for South African technology leaders. The best content reflects that context without being parochial.

**Name local companies.** When you give examples, include at least one South African company, institution, or sector. A CTO at Discovery, a startup founder at Workshop 17, a manufacturing COO in Durban — these are your readers. They want to see their world reflected in the content.

**Acknowledge local constraints.** Bandwidth, load shedding, rand/dollar exchange rates, skills gaps, regulatory differences (POPIA vs GDPR) — these are real factors that affect how technology is adopted in South Africa. Content that ignores them feels imported.

**But don't be insular.** The best Know content connects local context to global trends. "Here's what's happening worldwide. Here's what it means for South Africa specifically." That combination is what readers can't get from Stratechery or ChatGPT.

## Formatting principles

### Markdown over HTML

Use standard markdown for everything you can. Markdown is portable, agent-readable, and renders well on both GitHub and Know. Only reach for raw HTML when markdown genuinely can't express what you need.

### Code blocks matter

Technical content lives and dies by its code examples. Follow these rules:

- Always specify the language: ` ```python ` not ` ``` `
- Keep examples complete and runnable where possible
- Include comments for non-obvious lines
- Show output when it's relevant to understanding

### Images earn their place

Don't add images for decoration. Add them when they explain something words can't — architecture diagrams, workflow charts, screenshots of UIs. Every image should pass the test: "Does this help the reader understand something faster than text alone?"

Use SVG for diagrams (sharp at any size, small file). Use compressed JPEG/PNG for photos and screenshots. Always write descriptive alt text.

### Tables for data

Any time you're comparing more than two things on more than two dimensions, use a table. Tables are scannable, agent-friendly, and visually clean on Know.

```markdown
| Approach | Cost (ZAR/month) | Accuracy | Setup time |
|----------|-------------------|----------|------------|
| Option A | R 500             | Medium   | 1 hour     |
| Option B | R 2,000           | High     | 1 week     |
| Option C | Free              | Low      | 10 minutes |
```

## Front matter accuracy

The front matter isn't optional decoration — it powers search, filtering, API responses, and the llms.txt manifest. Treat it with the same care as the content itself.

**Description**: Write it like a search result snippet. Under 160 characters. Specific enough that a reader knows whether to click.

**Topics**: Use existing tags where they fit. Check `know.imbila.ai/topics/` for the current list. Consistent tagging makes the whole library more navigable.

**Difficulty**: Be honest. If your content assumes knowledge of Python and cloud infrastructure, it's not beginner-level. Mark it intermediate or advanced. Readers trust the label.

**Access tier**: Default to `free` unless the content has clear "premium" value (detailed implementation guides, cost breakdowns, case studies with specific numbers). The free tier builds trust and traffic. The email tier captures leads. Use both intentionally.

{{< gated tier="email" >}}

## Content strategy for repo owners

If you're connecting an entire repo to Know, think about the content as a collection, not just individual files.

### Create a reading path

Order your content so a new reader can follow a logical progression. Use your section index (`_index.md`) to describe this path explicitly:

```markdown
Start with the [Overview](/manuals/my-project/overview/), then work through
the [Core Concepts](/manuals/my-project/core-concepts/) before diving into
the [Implementation Guide](/manuals/my-project/implementation/).
```

### Mix access tiers intentionally

In a multi-file manual, consider this pattern:
- Overview → free (hook)
- Core concepts → free (value)
- Getting started → free (activation)
- Advanced implementation → email (depth)
- Case studies → email (proof)
- Templates and tools → email (utility)

The free content establishes trust and authority. The email content delivers the deep value that justifies the authentication.

### Maintain consistently

A connected repo that goes stale reflects poorly on the entire library. If you're connecting a repo, commit to keeping the content current. At minimum:
- Review content quarterly for accuracy
- Update date fields when you make significant changes
- Remove content that's no longer relevant rather than leaving it to decay

### Cross-reference other Know content

Link to related content elsewhere in the library. This builds the network effect — readers who land on your content discover other relevant material, and vice versa.

```markdown
For more on the security implications, see the
[LLM Security for SA Enterprises](/manuals/llm-security/) manual.
```

{{< /gated >}}

## The simplest rule

If you remember nothing else from this guide, remember this: write the content you wish existed when you were trying to learn this topic. That's what Know is for — filling the gap between "I need to understand this" and "I found a clear, practical, trustworthy explanation."

## Next steps

- [Getting Started](/know-man/getting-started/) — The overview if you haven't read it yet
- [Authoring Guide](/know-man/authoring-guide/) — Detailed formatting reference
- [Connecting Your Repo](/know-man/connecting-repos/) — Register your repo
- [Plain Text to Styled Render](/know-man/plain-text-to-render/) — Submit raw text
