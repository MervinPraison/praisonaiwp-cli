---
title: media Command
description: Upload local images or files to the WordPress Media Library, attach them to posts, and inspect media items.
---

# `media` Command — Media Management

Upload local images or files to the WordPress Media Library, attach them to posts, and inspect media items.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp media --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp media --server default --help
```

## Available Subcommands

- `upload-media` — Upload media to WordPress
- `get-media` — Get media/attachment information
- `get-url` — Get media URL
- `list-media` — List media/attachments

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
