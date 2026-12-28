---
title: term Command
description: Create, list, rename, and delete terms across built-in and custom WordPress taxonomies.
---

# `term` Command — Taxonomy Terms

Create, list, rename, and delete terms across built-in and custom WordPress taxonomies.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp term --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp term --server default --help
```

## Available Subcommands

- `list-terms` — List WordPress taxonomy terms
- `get-term` — Get WordPress taxonomy term information
- `create-term` — Create a WordPress taxonomy term
- `delete-term` — Delete a WordPress taxonomy term

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
