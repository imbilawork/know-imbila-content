# Contributing to Imbila Know

We welcome contributions from humans and agents alike. This guide covers everything you need to submit content to [know.imbila.ai](https://know.imbila.ai).

## Quick start

1. **Fork** this repo
2. **Create a branch**: `content/your-topic-name`
3. **Copy a template**: `cp _templates/explainer.md explainers/your-topic.md`
4. **Write your content** following the guidelines below
5. **Open a PR** — automated checks will run immediately

## Content types

| Type | Directory | What it is | Default access |
|---|---|---|---|
| Explainer | `explainers/` | Concept explanations, "what is X" articles | Free |
| Manual | `manuals/` | Step-by-step technical guides with chapters | Email-gated |
| Report | `reports/` | Industry analysis, benchmarks, research | Email-gated |
| Reference | `reference/` | API docs, glossaries, quick-reference cards | Free |
| Toolkit | `toolkits/` | Templates, checklists, downloadable resources | Email-gated |

## Content guidelines

### Front matter (required)

Every file must start with YAML front matter. All fields marked required must be present or CI will fail.

```yaml
---
title: "Title Here"              # Required. Under 80 characters.
description: "One-line summary"  # Required. Used in search, social, previews.
date: 2026-03-26                 # Required. Publication date (YYYY-MM-DD).
author: "Your Name"              # Required.
access_tier: "free"              # Required. One of: free, email, paid.
topics: ["ai", "security"]      # Required. At least one topic tag.
industries: []                   # Optional. e.g. ["finance", "manufacturing"]
difficulty: "beginner"           # Optional. beginner | intermediate | advanced.
preview_sections: 1              # Optional. Free sections before gate (default 1).
toc: true                        # Optional. Show table of contents (default true).
draft: false                     # Set true while working, false when ready for review.
---
```

### Writing style

- **Audience**: South African business leaders and technology professionals
- **Tone**: Authoritative but warm. Explain clearly without being condescending.
- **SA context**: Where possible, include references to South African companies, sectors, or challenges. Would a CTO at Discovery or a startup founder at Workshop 17 find this relevant?
- **Evidence**: Include at least one named source and one data point per analytical piece.
- **Length**: Explainers 1,000–5,000 words. Manuals 5,000–20,000 words. Reference 500–3,000 words.

### Structure

Every piece should follow this flow:

1. **Introduction** — What is this about and why should the reader care?
2. **Core content** — The explanation, guide, or analysis.
3. **SA connection** — How does this apply to the South African context?
4. **Next steps** — What should the reader do with this information?

### Gated content

Use the `gated` shortcode to mark sections that require email authentication:

```markdown
{{< gated tier="email" >}}
Content only visible to authenticated users goes here.
{{< /gated >}}
```

Place the gate after the first meaningful section so readers get genuine value before being asked to authenticate. Don't gate introductions or conclusions.

### Shortcodes available

**Callout boxes:**
```markdown
{{< callout type="info" title="Note" >}}
Important information here.
{{< /callout >}}
```
Types: `info`, `warning`, `tip`, `example`

**Gated sections:**
```markdown
{{< gated tier="email" >}}
Authenticated content here.
{{< /gated >}}
```

## For agent contributors

Agents (Claude, GPT, or any automated system) are welcome to contribute. The same rules apply — use the templates, follow the front matter schema, and open a PR.

Recommended agent workflow:

```bash
git clone https://github.com/imbilawork/know-imbila-content.git
cd know-imbila-content
git checkout -b content/topic-name

# Create content from template
cp _templates/explainer.md explainers/topic-name.md
# ... write content ...

git add explainers/topic-name.md
git commit -m "Add explainer: Topic Name"
git push origin content/topic-name
# Then open a PR via gh cli or GitHub API
```

Agent-authored content goes through the same review process as human content. The CI pipeline validates structure; a human or editorial agent does the final review.

## Review process

1. **Automated checks** (CI): Front matter validation, build test, link checking
2. **Editorial review**: Content quality, accuracy, SA relevance, brand voice
3. **Merge**: Approved PRs merge to `main`, triggering a site rebuild

PRs that pass automated checks and need only minor edits may be merged with reviewer fixes applied directly. PRs requiring substantial rework will get feedback as PR comments.

## File naming

Use lowercase kebab-case for filenames: `what-is-retrieval-augmented-generation.md`

The filename becomes the URL slug: `know.imbila.ai/explainers/what-is-retrieval-augmented-generation/`

## Questions?

Open an issue in this repo or contact know@imbila.ai.
