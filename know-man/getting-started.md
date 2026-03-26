---
title: "Getting Started with Know"
description: "How know.imbila.ai works, what it does with your content, and three ways to start contributing — from zero technical knowledge to full repo integration."
date: 2026-03-26
author: "Craig Leppan"
access_tier: "free"
topics: ["know-platform", "contributing", "getting-started"]
industries: []
difficulty: "beginner"
preview_sections: 5
toc: true
draft: false
---

## What is know.imbila.ai?

know.imbila.ai is a free, open content platform that takes plain text files from GitHub repositories and renders them as clean, readable, searchable technical documents. Think of it as a publishing layer that sits on top of your existing GitHub content.

You write markdown in a repo. Know turns it into a polished manual, report, or explainer — with navigation, table of contents, search, structured data for AI agents, and a consistent reading experience that works on any device.

The content stays yours. It lives in your repo, under your control. Know just renders it.

## How the architecture works

The platform has two parts:

**The site engine** — a Hugo-based rendering system hosted at know.imbila.ai. It handles layout, styling, navigation, search, authentication, and all the things that make content readable. You never need to touch this.

**Content repos** — GitHub repositories containing markdown files. These are the source of truth. The site engine pulls from these repos at build time, renders the content, and publishes it to the web.

The connection between content repos and the site engine is managed by a single configuration file called `content.toml`. When a content repo is registered in this file, any push to its `main` branch triggers a site rebuild. Your latest content goes live automatically.

## Three ways to contribute

There are three paths into Know, depending on your comfort level and what you're trying to do.

### Path 1: Write a single page

If you have a topic you want to write about — an explainer, a how-to guide, a reference document — you can contribute a single markdown file to the Imbila content repo.

1. Fork [know-imbila-content](https://github.com/imbilawork/know-imbila-content) on GitHub
2. Copy a template from `_templates/` into the right section folder
3. Write your content in markdown
4. Open a pull request

That's it. The CI pipeline validates your front matter, an editor reviews the content, and once merged it's live on know.imbila.ai.

You can do this entirely in GitHub's web editor — no terminal or local tools required.

### Path 2: Submit your own repo

If you already have a GitHub repo with documentation, guides, or technical content, you can connect it to Know. Your repo stays where it is. Know just pulls from it and renders the content.

1. Make sure your markdown files have the right [front matter](/know-man/authoring-guide/) (or request formatting help — see [Plain Text to Styled Render](/know-man/plain-text-to-render/))
2. Submit a repo registration request (see [Connecting Your Repo](/know-man/connecting-repos/))
3. Once approved, your content appears on know.imbila.ai under the section you choose

Your repo remains independent. You push updates to your repo, Know picks them up on the next build.

### Path 3: Use an agent

Know is built for both human and machine contributors. An AI agent — Claude, GPT, a custom pipeline — can clone a content repo, write content, and open a pull request just like a human would.

```bash
# Agent workflow
git clone https://github.com/imbilawork/know-imbila-content.git
cd know-imbila-content
git checkout -b content/my-new-explainer

cp _templates/explainer.md explainers/my-topic.md
# ... agent writes content ...

git add explainers/my-topic.md
git commit -m "Add explainer: My Topic"
git push origin content/my-new-explainer
gh pr create --title "Add explainer: My Topic" --body "Agent-authored content for review."
```

Agent-submitted content goes through the same review process as human content. The CI validates structure; a human or editorial agent does the quality review.

## What happens after you contribute

When your content is merged (either directly to the content repo or via your own connected repo), the following happens automatically:

1. The content repo notifies the site engine via GitHub's dispatch API
2. The site engine runs `assemble-content.sh`, which pulls the latest content from all registered repos
3. Hugo builds the site, generating HTML pages, JSON API responses, the llms.txt manifest, and the search index
4. Cloudflare Pages deploys the built site to 300+ edge locations worldwide
5. Your content is live, searchable, and accessible to both humans and AI agents

The whole process takes about 60 seconds from merge to live.

## What you don't need to worry about

When you contribute to Know, you write content. The platform handles:

- **Layout and design** — consistent, responsive, branded rendering
- **Navigation** — breadcrumbs, table of contents, section listings
- **Search** — full-text search across all content
- **SEO** — meta tags, structured data, sitemap, Open Graph
- **Agent accessibility** — JSON-LD, llms.txt, JSON API, clean semantic HTML
- **Content gating** — free, email-authenticated, and paid tiers
- **Performance** — global CDN, minified assets, lazy-loaded images

You focus on the words. Know handles the rest.

## Next steps

- [Authoring Guide](/know-man/authoring-guide/) — How to write and format content for Know
- [Connecting Your Repo](/know-man/connecting-repos/) — How to register your own repo as a content source
- [Plain Text to Styled Render](/know-man/plain-text-to-render/) — How to submit raw text and request formatting
- [Best Practices](/know-man/best-practices/) — What makes great Know content
