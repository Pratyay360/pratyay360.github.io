---
title: Privacy
description: Privacy policy for forgit cli
date: '2026-12-15T09:02:40Z'
draft: false
keywords:
  - privacy
  - policy
  - forgit
tags:
  - forgit
  - privacy
  - policy
isCJKLanguage: false
headless: false
slug: privacy
---
### Privacy Statement for forgit-cli

forgit is an open-source command-line tool, licensed under Apache 2.0, so anyone can audit its code. It runs locally on your machine and lets you work across Git forges from your terminal. The publisher does not operate any backend servers, proxy services, or telemetry endpoints, and forgit collects no telemetry, analytics, or crash reports.

#### 1. Data Accessed, Transmitted, and Services Contacted

Communicates directly with the Git forges configured in the user's machine, through the configuration file.

- **GitHub**
- **Gitlab**
- **Forgejo / codeberg**
- **Sourcehut**
- **Bitbucket**

### When you execute commands that communicates with a Git forge directly forgit is no way responsible for monitoring those requests.

forgit reads tokens from your configuration file or from `FORGIT_*` Environment variables, or a command you configure (for example, a password manager CLI). Tokens are held in memory only while a command runs and are sent only to the forge they belong to. forgit does not write them to output, logs, or cache files.

All authentication tokens, API keys, and credentials are stored locally on the user’s machine. API endpoints are accessed directly through the tool itself, with no data passing through our servers. No telemetry, proxy, or cloud services are used.

### Public License Data (`forgit license`)

When running `forgit license` or `forgit license search`, `forgit` Fetches public license files from `https://raw.githubusercontent.com/spdx/license-list-data/main/`. No authentication tokens, account identifiers, or repository data are included in these requests. Template values (`--year` and `--holder`) are substituted locally only.

## Contact

If you have questions or privacy concerns regarding `forgit`, please open an issue at [https://github.com/Pratyay360/forgit/issues](https://github.com/Pratyay360/forgit/issues) or contact the publisher [Through the form.](https://app.youform.com/forms/8kgi7jvm)



*This privacy policy may be updated from time to time.*



&nbsp;
