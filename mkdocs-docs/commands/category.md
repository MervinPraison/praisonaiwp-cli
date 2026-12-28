---
title: category Command
description: Create, list, update, and assign WordPress post categories on remote sites.
---

# `category` Command — Category Management

Create, list, update, and assign WordPress post categories on remote sites.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp category --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp category --server default --help
```

## Available Subcommands

- `set-categories` — Set post categories (replace all existing)
- `add-categories` — Add categories to post (append)
- `remove-categories` — Remove categories from post
- `list-categories` — List categories (all or for specific post)
- `search-categories` — Search for categories by name
- `create-category` — Create a new category
- `update-category` — Update an existing category
- `delete-category` — Delete a category

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
