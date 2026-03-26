---
title: "Plain Text to Styled Render"
description: "How to submit raw text, notes, or unformatted documentation and have the Know platform render it as a polished, readable manual — with formatting requests, style hints, and the human/agent editorial pipeline."
date: 2026-03-26
author: "Craig Leppan"
access_tier: "free"
topics: ["know-platform", "contributing", "formatting", "authoring"]
industries: []
difficulty: "beginner"
preview_sections: 4
toc: true
draft: false
---

## You don't need to be a markdown expert

Not everyone writes in markdown. Not every piece of documentation starts life as a structured file with front matter and shortcodes. Sometimes you have plain text notes from a workshop. Sometimes you have a Google Doc export. Sometimes you have a brain dump in a .txt file that contains genuinely useful knowledge but looks terrible.

Know is designed to handle this. You submit your raw content with a formatting request, and the platform — through a combination of automated processing and editorial review — turns it into a clean, styled document.

The result looks the same as any other Know page: branded, navigable, searchable, and agent-readable.

## How it works

The plain-text-to-render pipeline has three paths depending on how much help you need.

### Path 1: Add front matter yourself

If you're comfortable with markdown but your content is missing the Know front matter, this is the quickest route. Take your existing markdown file, add the front matter block at the top, and submit it.

Before:
```
# How We Deployed LLMs at Scale

We ran into three problems when deploying LLMs in production...
```

After:
```yaml
---
title: "How We Deployed LLMs at Scale"
description: "Lessons from deploying large language models in a South African enterprise environment — infrastructure, cost, and team challenges."
date: 2026-03-26
author: "Your Name"
access_tier: "free"
topics: ["llm", "enterprise", "deployment"]
industries: ["technology"]
difficulty: "intermediate"
toc: true
draft: false
---

# How We Deployed LLMs at Scale

We ran into three problems when deploying LLMs in production...
```

That's enough. The site engine handles everything else — the table of contents, the navigation, the styling, the JSON API output.

### Path 2: Submit with a formatting request

If your content is plain text, loosely structured, or in a non-markdown format, submit it with a `.formatting-request.md` companion file that tells the editorial team (human or agent) what you want.

Create your content file as-is — even if it's just paragraphs of text — and add a companion file next to it:

```
explainers/
  my-topic.md                    ← Your raw content
  my-topic.formatting-request.md ← Your instructions
```

The formatting request file is a plain-language description of what you want. It's not published — it's instructions for the editor. Here's an example:

```markdown
# Formatting Request: my-topic.md

## Content type
Explainer

## Audience
Mid-level developers who know Python but haven't worked with LLMs before.

## Structure request
- The first three paragraphs should be the free preview
- The implementation section should be gated (email tier)
- The code examples need syntax highlighting (Python)
- The comparison section would work well as a table

## Style notes
- I've written this conversationally — keep that tone, just clean up the structure
- The section starting "What nobody tells you" is the most important insight, make it stand out
- Add a callout box around the cost warning

## What I don't want
- Don't rewrite my examples, just format them
- Don't add content I didn't write — just restructure what's there

## Topics / tags
ai, llm, python, deployment
```

### Path 3: Submit raw text and let the platform handle everything

For the lowest-effort path, submit your content as a plain `.txt` or `.md` file with minimal formatting and a single front matter field:

```yaml
---
title: "My Topic"
format_request: "Convert to explainer. Audience: SA business leaders. Gate the advanced section."
draft: true
---

[Your raw text content here — paragraphs, bullet points, notes, whatever you have]
```

The `format_request` field is a one-line instruction to the editorial pipeline. An agent or human editor will process your content, add proper front matter, apply markdown structure, insert appropriate shortcodes, and open a PR for your review before it goes live.

## What the formatting pipeline does

When your content enters the formatting pipeline, here's what happens:

**Structure pass** — Headings are identified and set at the right level. Paragraphs are separated. Lists are formatted. Code blocks are fenced with language hints.

**Front matter generation** — Missing fields are filled in based on the content: topics are inferred, difficulty is assessed, reading time is calculated, a description is written.

**Shortcode insertion** — Gated sections are wrapped in `{{</* gated */>}}` shortcodes. Important notes become callout boxes. The table of contents is enabled if the content has enough headings.

**Quality check** — Links are validated, images are checked, code blocks are verified for syntax, and the overall structure is reviewed against Know's content guidelines.

**PR for review** — The formatted version is committed to a branch and a PR is opened. You review the changes, request adjustments if needed, and approve when you're happy.

## Formatting hints you can use in plain text

Even in a plain text submission, you can give the formatter clear signals about your intent. These aren't markdown — they're human-readable hints that an editor (human or agent) will interpret.

```
NOTE: This paragraph is important. Make it a callout.

GATE HERE: Everything below this line should be email-gated.

TABLE: Convert the following comparison into a table:
Option A costs R500/month and supports 10 users.
Option B costs R1200/month and supports unlimited users.
Option C is free but has no support.

CODE (python): The following is a code example:
def calculate_cost(users):
    return users * 50

TIP: This is a practical suggestion — use a tip callout.

WARNING: This could go wrong. Use a warning callout.
```

These markers are stripped from the final output. They're instructions, not content.

## Examples: before and after

### Raw submission

```
AI Assessment Tools for SA Companies

There are three main ways South African companies are evaluating
their AI readiness right now. The first is self-assessment
questionnaires, which are cheap but unreliable. The second is
external consulting audits, which are expensive but thorough.
The third is automated platform assessments, which are somewhere
in between.

NOTE: Imbila offers a free 2-minute AI assessment at /ai-workshop-mastery-assessment/

The questionnaire approach
Most companies start here. You get a spreadsheet with 50 questions
about data maturity, skills, infrastructure, and strategy. Someone
fills it in. You get a score. The problem is that the person
filling it in doesn't know what they don't know.

GATE HERE

The consulting audit approach
Big firms like Accenture, Deloitte, and McKinsey all offer AI
readiness assessments. These typically cost R200K-R500K for a
mid-size company and take 6-12 weeks. What you get is thorough
but by the time the report lands the landscape has shifted.

The platform approach
Automated tools like Imbila's assessment give you a quick
baseline in minutes. They're not as deep as a consulting audit
but they're fast, free, and repeatable. Use them as a starting
point not an endpoint.

TABLE: Compare the three approaches on cost time and depth
```

### After formatting

The same content, processed by the editorial pipeline, becomes a fully structured explainer with proper front matter, headings, a gated section, a callout, and a comparison table — rendered beautifully on Know with table of contents, breadcrumbs, and full agent-readable JSON output.

The writer didn't need to know a single HTML tag or markdown shortcode. They described what they wanted in plain language, and the platform handled the rest.

{{< gated tier="email" >}}

## Bulk content migration

If you have a large body of existing documentation — an internal wiki, a Notion workspace, a collection of Google Docs — and want to migrate it to Know, the formatting pipeline can handle bulk processing.

### The process

1. **Export your content** to markdown or plain text. Most tools support this (Notion has a markdown export, Google Docs can export to .txt, wikis usually have a bulk export).

2. **Create a staging repo** on GitHub with your exported files. Don't worry about formatting — just get the text into a repo.

3. **Add a `_migration.md` file** at the repo root with instructions:

```markdown
# Migration Request

## Source
Internal Confluence wiki, ~50 pages covering our API documentation.

## Content type
Reference docs.

## Formatting notes
- Each page is a separate API endpoint
- Code examples are in Python and JavaScript
- Tables show request/response parameters
- Everything should be free tier except the authentication section

## Priority
Start with the 10 most-viewed pages (listed below):
1. authentication.md
2. rate-limiting.md
...
```

4. **Submit the repo** via the standard `content.toml` registration process, but flag it as a migration in the PR description.

5. **The editorial pipeline** processes the files in batches, opens PRs for review on each batch, and incrementally builds out the formatted documentation.

### What formats are supported

The pipeline can process content from:

- Plain text files (.txt)
- Markdown with non-standard formatting (.md)
- HTML exports (.html — converted to markdown)
- reStructuredText (.rst — converted to markdown)
- Notion exports (markdown with non-standard link format)
- Google Docs exports (.txt or .html)

The conversion isn't always perfect — complex layouts, embedded widgets, and custom formatting may need manual cleanup. But for text-heavy documentation, the automated pass typically gets 80-90% of the way there.

{{< /gated >}}

## Next steps

- [Authoring Guide](/know-man/authoring-guide/) — Full markdown and front matter reference
- [Connecting Your Repo](/know-man/connecting-repos/) — Register your repo as a content source
- [Best Practices](/know-man/best-practices/) — Content quality guidelines
