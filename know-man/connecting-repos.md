---
title: "Connecting Your Repo"
description: "How to register your GitHub repository as a content source for know.imbila.ai — the content.toml config, tagging, directory mapping, and the approval process."
date: 2026-03-26
author: "Craig Leppan"
access_tier: "free"
topics: ["know-platform", "contributing", "repos", "configuration"]
industries: []
difficulty: "intermediate"
preview_sections: 4
toc: true
draft: false
---

## How repo connections work

know.imbila.ai doesn't store content in its own codebase. The site engine is a pure rendering layer. Content lives in external GitHub repos — and a single configuration file, `content.toml`, maps those repos to sections on the site.

When the site builds, a script reads `content.toml`, clones each registered repo, copies the content into Hugo's build directory, and renders it. Your repo is the source of truth. Know is just the lens.

This means any public GitHub repo with markdown files can become part of the Know library. Your internal docs, your open-source project's guides, your research notes — if it's markdown in a repo, Know can render it.

## The content.toml file

The connection between repos and the site is defined in `content.toml`, which lives in the [site engine repo](https://github.com/imbilawork/know.imbila.ai). Each content source is a `[[source]]` block:

```toml
[[source]]
name    = "my-project-docs"
repo    = "https://github.com/youruser/your-repo.git"
branch  = "main"
path    = "/docs"
target  = "/manuals/my-project"
enabled = true
```

Here's what each field does:

**name** — A unique identifier for this content source. Used in build logs and the content cache. Keep it short and descriptive: `"imbila-know-content"`, `"llm-security-guide"`, `"company-ai-playbook"`.

**repo** — The full Git clone URL. Public repos use HTTPS. Private repos require a GitHub token configured in the site's CI secrets.

**branch** — Which branch to pull from. Almost always `"main"`. Use a different branch if you want to stage content before it goes live.

**path** — The directory inside your repo to pull content from. Use `"/"` for the whole repo, or `"/docs"` to only pull from a subdirectory. This lets you keep your code and documentation in the same repo without publishing your source code as content.

**target** — Where the content mounts in Hugo's directory structure. This determines the URL path. `"/manuals/my-project"` means your content appears at `know.imbila.ai/manuals/my-project/`. Use `"/"` to merge content into the root (only for the primary content repo).

**enabled** — Set to `false` to temporarily disconnect a source without removing it from the config.

## How to submit your repo

To connect your repo to Know, you submit a pull request that adds your `[[source]]` block to `content.toml`. Here's the process:

### Step 1: Prepare your repo

Make sure your markdown files have the required front matter. At minimum, every file needs:

```yaml
---
title: "Page Title"
description: "One-line summary."
date: 2026-01-01
author: "Author Name"
access_tier: "free"
topics: ["your-topic"]
---
```

If your repo has existing markdown without front matter, don't worry — see [Plain Text to Styled Render](/know-man/plain-text-to-render/) for how to request formatting assistance.

You also need a section index file (`_index.md`) at the root of whatever directory you're mounting. This defines the section title and description:

```yaml
---
title: "My Project Documentation"
description: "Technical documentation for the My Project platform."
---
```

### Step 2: Submit a registration request

Fork the [site engine repo](https://github.com/imbilawork/know.imbila.ai), add your source block to `content.toml`, and open a PR. Use this template:

```toml
[[source]]
name    = "your-repo-name"
repo    = "https://github.com/youruser/your-repo.git"
branch  = "main"
path    = "/"                      # or "/docs" etc.
target  = "/manuals/your-section"  # where it appears on the site
enabled = true
```

In the PR description, include:

- **What the content is** — a brief description of the repo and its documentation
- **Who maintains it** — contact person or team
- **Content type** — manuals, explainers, reference, etc.
- **Suggested topics** — tags for discoverability
- **Access tier** — whether the content should be free, email-gated, or mixed

### Step 3: Review and approval

The Know team reviews the PR for:

- Content quality and relevance to the Know library
- Front matter completeness (the CI will flag issues automatically)
- No conflicts with existing section paths
- Repo accessibility (must be public, or access token must be arranged)

Once approved and merged, your content is live on the next build — typically within 60 seconds.

## Tagging and taxonomy

Tags are how readers and agents find your content. They're defined per-file in the front matter, but you should think about them at the repo level too.

### Topic tags

Topics are the primary taxonomy. They create browsable topic pages at `know.imbila.ai/topics/your-topic/`. Use existing tags where possible to cluster content:

Common topics: `ai`, `machine-learning`, `llm`, `rag`, `security`, `enterprise`, `cloud`, `devops`, `data`, `python`, `javascript`, `automation`, `compliance`, `infrastructure`

SA-specific: `south-africa`, `popia`, `load-shedding`, `rand-economics`, `bbbee`

### Industry tags

Optional but useful for sector-specific content: `finance`, `manufacturing`, `healthcare`, `retail`, `mining`, `professional-services`, `government`, `education`

### Difficulty levels

Mark content as `beginner`, `intermediate`, or `advanced`. This helps readers filter for their level and helps agents recommend appropriate content.

### Tagging strategy for a whole repo

If your repo contains multiple files, maintain consistent tagging across them. A repo about LLM security might tag every file with `["llm", "security"]` and vary the third tag by subtopic: `["llm", "security", "prompt-injection"]`, `["llm", "security", "data-privacy"]`.

## Multiple repos, one site

Know supports unlimited content sources. A typical configuration might look like:

```toml
# Imbila's main content library
[[source]]
name    = "imbila-know-content"
repo    = "https://github.com/imbilawork/know-imbila-content.git"
branch  = "main"
path    = "/"
target  = "/"
enabled = true

# A partner's open-source AI guide
[[source]]
name    = "partner-ai-guide"
repo    = "https://github.com/partner/ai-implementation-guide.git"
branch  = "main"
path    = "/content"
target  = "/manuals/ai-implementation-guide"
enabled = true

# Community contributions
[[source]]
name    = "know-community"
repo    = "https://github.com/imbilawork/know-community-content.git"
branch  = "main"
path    = "/"
target  = "/"
enabled = true

# An internal company playbook (private repo)
[[source]]
name    = "internal-playbook"
repo    = "https://github.com/company/ai-playbook.git"
branch  = "main"
path    = "/docs"
target  = "/manuals/company-ai-playbook"
enabled = true
```

Each source is independent. They can be enabled, disabled, or reconfigured without affecting other sources. If a source repo is unavailable during build, the build logs the error but continues with other sources.

{{< gated tier="email" >}}

## Advanced configuration

### Path mapping examples

Map a subdirectory to a top-level section:

```toml
path   = "/documentation/guides"
target = "/manuals/my-guides"
```
Result: `your-repo/documentation/guides/setup.md` → `know.imbila.ai/manuals/my-guides/setup/`

Map the whole repo to a nested section:

```toml
path   = "/"
target = "/reference/my-api"
```
Result: `your-repo/endpoints.md` → `know.imbila.ai/reference/my-api/endpoints/`

### Auto-rebuild triggers

When your repo is connected, you can set up automatic rebuilds. Add a GitHub Action to your repo that triggers a site rebuild when content changes:

```yaml
# .github/workflows/notify-know.yml
name: Notify Know
on:
  push:
    branches: [main]
    paths: ['docs/**', '*.md']  # Only trigger on content changes

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger know.imbila.ai rebuild
        run: |
          curl -X POST \
            -H "Accept: application/vnd.github+json" \
            -H "Authorization: Bearer ${{ secrets.KNOW_SITE_TOKEN }}" \
            https://api.github.com/repos/imbilawork/know.imbila.ai/dispatches \
            -d '{"event_type":"content-updated","client_payload":{"repo":"${{ github.repository }}"}}'
```

You'll need a GitHub PAT with repo scope, stored as `KNOW_SITE_TOKEN` in your repo's secrets. Contact the Know team to arrange this.

### Private repos

Private repos can be connected by adding a GitHub token with read access to the site engine's CI secrets. The token is referenced in the build environment, not in `content.toml` (secrets never go in config files).

Contact the Know team to set this up. You'll need to create a fine-grained personal access token with read-only access to your repo's contents.

### Content adapters (future)

The roadmap includes content adapters — lightweight transformers that convert non-standard markdown into Know-compatible format at build time. This will allow repos with different front matter schemas, non-standard markdown extensions, or restructured text to be rendered without modifying the source files.

{{< /gated >}}

## Next steps

- [Authoring Guide](/know-man/authoring-guide/) — How to format content for Know
- [Plain Text to Styled Render](/know-man/plain-text-to-render/) — Submit raw text for formatting
- [Best Practices](/know-man/best-practices/) — Content strategy for Know
