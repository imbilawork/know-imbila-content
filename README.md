# know-imbila-content

Content library for [know.imbila.ai](https://know.imbila.ai) — free technical manuals, reports, and explainers for South African technology leaders.

This repo contains **content only**. The site engine lives at [know.imbila.ai](https://github.com/imbilawork/know.imbila.ai).

## Structure

```
explainers/     Concept explanations with interactive elements
manuals/        Step-by-step technical guides
reports/        Industry analysis and research
reference/      API docs, glossaries, quick-reference cards
toolkits/       Templates, checklists, downloadable resources
```

## Writing content

Every file is Markdown with YAML front matter. Use the templates in `_templates/` to get started:

```bash
cp _templates/explainer.md explainers/my-topic.md
```

### Front matter schema

```yaml
---
title: "Your Title Here"           # Under 80 chars
description: "One-line summary"    # For meta/social/search
date: 2026-03-26
author: "Your Name"
access_tier: "free"                # free | email | paid
topics: ["ai", "security"]        # Taxonomy tags
industries: ["finance"]            # Optional industry tags
difficulty: "beginner"             # beginner | intermediate | advanced
preview_sections: 1                # Free sections before gate
toc: true
draft: false
---
```

### Gated content

Wrap sections that require email authentication:

```markdown
{{< gated tier="email" >}}
This section is only visible to authenticated users.
{{< /gated >}}
```

### Callouts

```markdown
{{< callout type="tip" title="Pro tip" >}}
Helpful information here.
{{< /callout >}}
```

Types: `info`, `warning`, `tip`, `example`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide. The short version:

1. Fork this repo
2. Create a branch: `content/your-topic-name`
3. Write your content using a template from `_templates/`
4. Open a PR — automated checks will validate your front matter and structure
5. A reviewer (human or agent) will review and merge

## For agents

This repo is designed for both human and agent contributors. Agents can:

1. Clone the repo
2. Create content using the templates and front matter schema above
3. Push a branch and open a PR
4. Automated CI validates structure; editorial review follows

Content merged to `main` automatically triggers a rebuild of know.imbila.ai.

## Licence

Content is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) unless otherwise noted in individual files.
