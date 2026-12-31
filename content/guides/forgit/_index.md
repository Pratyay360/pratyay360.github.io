---
title: 'Forgit: Multi Forge Git CLI Guides'
description: >-
  One CLI for GitHub, GitLab, Gitea, Forgejo, Bitbucket, and SourceHut. Install,
  configure tokens, and automate multi forge workflows.
extra:
  lastmod: '2026-12-20T00:00:00Z'
slug: _index
---
Forgit is a single CLI for every Git forge: GitHub, GitLab, Gitea, Forgejo, Bitbucket, and SourceHut. Instead of juggling `gh`, `glab`, `tea`, `hut`, and `fj`, you get one command set for repositories, issues, pull requests, and releases.

```bash
forgit repos
forgit issue list
forgit prs
forgit repo create testrepo --instance github --public
```

## Guides


| Guide                                                                                   | Description                                                                        |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Forgit: one CLI for all Git forges](/guides/forgit/forgit-a-cli-for-all-the-gitforges) | What Forgit is, how to install it, and how it compares to forge-specific CLIs.     |
| [Configure Forgit](/guides/forgit/configure-forgit)                                     | Point one config file at every forge and wire in tokens from password managers.    |
| [Configure secrets](/guides/forgit/configure-forgit-secrets)                            | Store tokens safely: environment variables, password managers, or encrypted files. |
| [Forge and instance configuration](/guides/forgit/configuratio)                         | Built-in forges vs. custom instances, and when to use each.                        |
| [Default behavior](/guides/forgit/default-behaviour)                                    | How commands fan out across all forges and how `--instance` narrows them.          |


## Quick links

- [Install Forgit](/guides/forgit/forgit-a-cli-for-all-the-gitforges)
- [Write a config file](/guides/forgit/configure-forgit)
- [Target a single forge](/guides/forgit/default-behaviour)

- [GitHub Releases](https://github.com/Pratyay360/forgit/releases)
- [Source on GitHub](https://github.com/Pratyay360/forgit)
