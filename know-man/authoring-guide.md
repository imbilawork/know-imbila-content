---
title: "Authoring Guide"
description: "How to write and format content for know.imbila.ai — front matter, markdown syntax, shortcodes, and the difference between what you write and what readers see."
date: 2026-03-26
author: "Craig Leppan"
access_tier: "free"
topics: ["know-platform", "contributing", "authoring"]
industries: []
difficulty: "beginner"
preview_sections: 4
toc: true
draft: false
---

## The basics

Content on know.imbila.ai is written in Markdown — the same format used in GitHub READMEs, Notion pages, and most technical documentation. If you've ever written a README, you already know enough to contribute.

The key difference between a plain markdown file and a Know-ready file is the **front matter** — a block of metadata at the top of the file that tells the platform what your content is, who it's for, and how to display it.

## Front matter

Every content file starts with a YAML front matter block between triple dashes. This is required — files without it won't build.

```yaml
---
title: "Your Title Here"
description: "A one-line summary that appears in search results, social cards, and content listings."
date: 2026-03-26
author: "Your Name"
access_tier: "free"
topics: ["ai", "security"]
industries: ["finance"]
difficulty: "intermediate"
preview_sections: 2
toc: true
draft: false
---
```

Here's what each field does:

**title** (required) — The display title. Keep it under 80 characters. This appears as the page heading, in browser tabs, and in search results.

**description** (required) — A one-line summary. Used for meta tags, social sharing previews, search result snippets, and content cards on listing pages. Make it specific and useful — this is often the first thing a reader (or agent) sees.

**date** (required) — Publication date in YYYY-MM-DD format. Used for sorting and display.

**author** (required) — Your name as you'd like it displayed.

**access_tier** (required) — One of three values:
- `free` — Visible to everyone, including AI agents
- `email` — Requires email authentication (magic code login)
- `paid` — Reserved for future premium content (Stripe integration)

**topics** (required) — A list of topic tags. At least one is required. These create the taxonomy pages and power filtering. Use lowercase, hyphenated values: `["ai", "machine-learning", "enterprise-architecture"]`.

**industries** (optional) — Industry tags for content specific to a sector: `["finance", "manufacturing", "healthcare"]`.

**difficulty** (optional) — One of `beginner`, `intermediate`, or `advanced`. Helps readers find content at their level.

**preview_sections** (optional, default 1) — How many heading-level sections are visible before the content gate kicks in. For email-gated content, set this to show enough value that the reader wants to unlock the rest.

**toc** (optional, default true) — Whether to show a table of contents. Set to `false` for short pieces.

**draft** (optional) — Set to `true` while working. Draft content won't appear in production builds but is visible when running Hugo locally with the `-D` flag.

## Markdown formatting

Standard markdown renders beautifully on Know. Here's a reference of what's supported and how it looks.

### Headings

```markdown
## Section heading (H2)
### Subsection (H3)
#### Detail heading (H4)
```

Use H2 (`##`) for major sections. These appear in the table of contents and create the visual structure of your page. H1 (`#`) is reserved for the page title — don't use it in content.

### Text formatting

```markdown
**Bold text** for emphasis.
*Italic text* for terms or subtle emphasis.
`inline code` for commands, file names, and technical terms.
[Link text](https://example.com) for hyperlinks.
```

### Code blocks

Fenced code blocks with language hints get syntax highlighting:

````markdown
```python
def hello():
    print("Hello from know.imbila.ai")
```
````

Supported languages include: `python`, `javascript`, `bash`, `go`, `rust`, `sql`, `yaml`, `toml`, `json`, `html`, `css`, and many more.

### Tables

```markdown
| Column A | Column B | Column C |
|----------|----------|----------|
| Row 1    | Data     | Data     |
| Row 2    | Data     | Data     |
```

Tables render with styled headers, alternating row backgrounds, and responsive scrolling on mobile.

### Images

```markdown
![Alt text description](images/my-diagram.png)
```

Store images in an `images/` folder alongside your content file. Use descriptive alt text — it's read by screen readers and AI agents.

### Blockquotes

```markdown
> This is a blockquote. Use it for callouts, quotes from sources,
> or to highlight key statements.
```

### Lists

```markdown
- Bullet point one
- Bullet point two
  - Nested point

1. Numbered step one
2. Numbered step two
```

## Know shortcodes

Beyond standard markdown, Know provides shortcodes for richer content. These use Hugo's shortcode syntax.

### Gated content

Wrap sections that should only be visible to authenticated users:

```markdown
{{</* gated tier="email" */>}}

## Advanced Implementation

This section is only visible after email authentication.
Your detailed, high-value content goes here.

{{</* /gated */>}}
```

The gate displays a clean lock icon with a "sign in with email" prompt. After authentication, the content reveals seamlessly. Place the gate after you've delivered real value — if the free preview is thin, readers won't bother authenticating.

### Callout boxes

Four types of callout for different purposes:

```markdown
{{</* callout type="info" title="Note" */>}}
Background information the reader should be aware of.
{{</* /callout */>}}

{{</* callout type="warning" title="Caution" */>}}
Something that could go wrong if the reader isn't careful.
{{</* /callout */>}}

{{</* callout type="tip" title="Pro tip" */>}}
A practical suggestion that saves time or effort.
{{</* /callout */>}}

{{</* callout type="example" title="Example" */>}}
A worked example or case study.
{{</* /callout */>}}
```

Each type renders with a distinct colour and icon. Use them sparingly — one or two per major section is plenty.

## File and folder structure

Content is organised into sections by folder:

```
explainers/          → know.imbila.ai/explainers/your-slug/
manuals/             → know.imbila.ai/manuals/your-slug/
reports/             → know.imbila.ai/reports/your-slug/
reference/           → know.imbila.ai/reference/your-slug/
toolkits/            → know.imbila.ai/toolkits/your-slug/
know-man/            → know.imbila.ai/know-man/your-slug/
```

Your filename becomes the URL slug. Use lowercase kebab-case:

```
explainers/what-is-retrieval-augmented-generation.md
→ know.imbila.ai/explainers/what-is-retrieval-augmented-generation/
```

### Images and assets

Place images in an `images/` subfolder next to your content:

```
explainers/
  my-explainer.md
  images/
    architecture-diagram.png
    workflow.svg
```

Reference them with relative paths: `![Diagram](images/architecture-diagram.png)`

Use SVG for diagrams where possible — they're sharp at any size and smaller than PNGs. For photos or screenshots, use compressed PNGs or JPEGs.

## What GitHub shows vs what Know renders

Your markdown file is readable in both places, but the experience is different.

**On GitHub**, readers see raw markdown with basic rendering — no navigation, no branding, no table of contents sidebar, no content gating, no search. Shortcodes like `gated` and `callout` appear as plain text tags.

**On know.imbila.ai**, the same file renders with full styling, responsive layout, structured data for AI agents, a table of contents, breadcrumb navigation, topic tags, reading time estimates, related content suggestions, and content gating with email authentication.

You don't need to choose between the two. Write clean markdown that reads well on GitHub. The shortcodes and front matter are unobtrusive enough that the GitHub experience stays clean, while Know adds the full publishing layer on top.

{{< gated tier="email" >}}

## Advanced formatting

### Multi-part manuals

For long manuals that span multiple pages, create a folder with an `_index.md` and individual chapter files:

```
manuals/
  my-big-manual/
    _index.md              ← Manual overview and introduction
    01-getting-started.md  ← Chapter 1
    02-core-concepts.md    ← Chapter 2
    03-advanced-usage.md   ← Chapter 3
    images/
      diagram.svg
```

The `_index.md` serves as the landing page for the manual. Individual chapter files are listed as sub-pages. Number-prefixed filenames control the order.

### Custom HTML in markdown

If you need something markdown can't express — an interactive demo, an embedded visualization, a custom layout — you can use raw HTML directly in your markdown file. Hugo renders it as-is.

```html
<div style="background: rgba(237,175,66,0.10); padding: 1.5rem; border-radius: 10px; margin: 1rem 0;">
  <strong>Custom styled block</strong>
  <p>This renders as raw HTML within the markdown flow.</p>
</div>
```

Use this sparingly. Most content should be pure markdown for maximum portability and agent readability.

### Metadata for agents

AI agents read your content through the JSON API. The front matter fields map directly to the JSON response:

```json
{
  "title": "Your Title",
  "access_tier": "free",
  "topics": ["ai", "security"],
  "description": "Your description",
  "content_plain": "Full plaintext content...",
  "content_html": "Full HTML content..."
}
```

Write your `description` field with agents in mind — it's the first thing they see when querying the API. Be specific about what the content covers and who it's for.

{{< /gated >}}

## Next steps

- [Connecting Your Repo](/know-man/connecting-repos/) — Register your own repo as a content source
- [Plain Text to Styled Render](/know-man/plain-text-to-render/) — Submit raw text and request formatting
- [Best Practices](/know-man/best-practices/) — What makes content great on Know
