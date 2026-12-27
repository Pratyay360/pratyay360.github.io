---
title: Forgit's default behaviour and targetting a particular instances
date: '2026-11-25T18:15:17Z'
updated: '2026-12-02T00:00:00Z'
description: >-
  Learn how forgit runs commands across all configured git forges in parallel by
  default and how to target a single forge.
draft: false
tags:
  - cli
  - forgit
  - go
  - open-source
  - git
  - github
  - gitlab
  - gitea
  - forgejo
isCJKLanguage: false
headless: false
slug: default-behaviour
---
By default, Forgit runs an action against all configured forges in parallel. Every forge that has a token in  `$HOME/.config/forgit/config.toml` takes part, so one command can list or create repositories across GitHub, GitLab, Codeberg, and self-hosted instances at once.

## Targeted operations on a single forge

Pass `--instance <forge>` To run the action on one forge only:

```bash
forgit repo create testrepo --instance github --public
```

`--instance` Accepts a built-in forge name (`github`, `gitlab`, `forgejo`, `bitbucket`, `sourcehut`) or the `name` of any custom `[[instance]]` from your configuration.

## Related

- [**Configure Forgit**](/guides/forgit/configure-forgit) — define forges, password manager commands, and custom instances
- [**Forgit:** One CLI for all Git forges](/guides/forgit/forgit-a-cli-for-all-the-gitforges) — installation and CLI comparison
