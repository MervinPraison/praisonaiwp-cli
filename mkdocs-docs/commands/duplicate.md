---
title: duplicate Command
description: Clone existing WordPress posts or pages (including content, metadata, and taxonomy terms) for rapid staging or editing.
---

# `duplicate` Command — Duplicate Posts

Clone existing WordPress posts or pages (including content, metadata, and taxonomy terms) for rapid staging or editing.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp duplicate --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp duplicate --server default --help
```

## Available Subcommands

- `check` — Check if content is duplicate before publishing.
- `related` — Find posts related to an existing post.
- `check-batch` — Check multiple items (sentences, paragraphs) for duplicates.

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
