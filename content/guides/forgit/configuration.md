---
title: 'Forgit configuration: forge & instance configuration'
date: '2026-11-25T18:15:17Z'
updated: '2026-12-02T00:00:00Z'
description: >-
  Understand how to use forgit with multiple gitforges, configuring it with git
  instances.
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
slug: configuration
---
Forgit is modular, powerful, and comprehensive. Out of the box it needs no configuration beyond  `$HOME/.config/forgit/config.toml`. That file is designed to be hackable and extendable.

There are two ways to configure a forge:

- **Built-in tables** (`[github]`, `[gitlab]`, `[forgejo]`, `[bitbucket]`, `[sourcehut]`)
- **Custom entries** (`[[instance]]`)

## Built-in forges

Some forges are unique: there is one canonical host per API, so a token is all you need.

```toml
[github]
token = "echo $GITHUB_PAT"
```

Others are composite: several hosts speak the same API (Forgejo, Gitea), so you also set `url`.

```toml
[gitlab]
url = "https://gitlab.com"
token = "echo $GITLAB_PAT"
```

```toml
[forgejo]
url = "https://codeberg.org"
token = "echo $CODEBERG_PAT"
```

Popular Forgejo instances include [Codeberg](https://codeberg.org/), [Disroot](https://disroot.org/), [OpenCommit](https://opencommit.eu/), and [Fedora](https://forge.fedoraproject.org/).

## Custom instances

The built-in tables have a limit: each forge type appears only once. If you work across two GitLab hosts, or two Forgejo hosts, you need custom instances.

`[[instance]]` removes that limit. Give each entry a `name` (the value you pass to `--instance`) and a `type` that selects the API:

```toml
[[instance]]
name = "disroot"
type = "forgejo"
url = "https://disroot.org"
token = "echo $DISROOT_PAT"
```

```toml
[[instance]]
name = "gitgud"
type = "gitlab"
url = "https://gitgud.io"
token = "echo $GITGUD_PAT"
```

That is why mixed instances are so powerful. One config file can talk to any number of hosts, with one entry per host.

## Related

- [Configure Forgit](/guides/forgit/configure-forgit) — the full config file reference
- [Configure secrets](/guides/forgit/configure-forgit-secrets) — tokens from environment variables and password managers
- [Default behaviour](/guides/forgit/default-behaviour) — how commands fan out across instances
