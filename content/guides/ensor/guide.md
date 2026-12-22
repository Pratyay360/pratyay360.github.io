---
title: 'ensor: Secret Detection, Redaction & Env CLI'
description: >-
  ensor is an open source cli tool, that detects hardcoded secrets, redacts them
  into .env placeholders interactively, and converts .env, JSON, YAML, and TOML.
date: '2026-11-17T10:25:51.812Z'
updated: '2026-12-02T00:00:00Z'
draft: false
weight: 3
slug: ensor
tags: |2-
   "cli",
      "security",
      "devops",
      "go",
      "secret",
      "open-source"
    ]
  }
image: >-
  https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/Untitled-Project-53f611.webp
---
Hardcoded secrets in codebases (API keys, database URLs, tokens) are a top cause of breaches. Most tools scan and stop there, leaving you to rotate secrets and update `.env` files by hand.

ensor detects and redacts secrets in one interactive flow. It saves found secrets in a `.env` file and replaces them across your project with placeholders you can set.

```bash
# Install
mise use github:github.com/pratyay360/ensor@latest
# or: brew install pratyay360/tap/ensor

ensor
```

## Why ensor?


| Problem                | ensor approach                          |
| ---------------------- | --------------------------------------- |
| Scanners only detect   | Finds and fixes in one pass             |
| Manual .env management | Auto-generates `.env` with clear keys   |
| Format fragmentation   | Converts `.env` ↔ JSON ↔ YAML ↔ TOML    |
| CI/CD integration      | Non-interactive JSON mode for pipelines |
| False positive fatigue | Interactive review before redaction     |


## Key features

- **50+ secret patterns:** AWS, GitHub, Slack, Stripe, JWT, private keys, database URLs, and generic high-entropy strings.
- **Interactive redaction:** the TUI prompts for each finding, so you can accept the suggested key name, customize it, or skip it.
- **Smart `.env` mapping:** if a detected value matches an existing `.env` entry, ensor reuses that key automatically.
- **Zero configuration by default.**
- **Format conversion:** `ensor convert` converts `.env` ↔ JSON ↔ YAML ↔ TOML.
- **Safe defaults:** skips `.env*`, `.git/*`, `node_modules/`, and `vendor/` by default.
- **CI/CD ready:** `ensor scan --json` for automated pipeline integration.

## Installation


| Method          | Command                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| mise            | `mise use github:github.com/pratyay360/ensor@latest`                                                                           |
| Homebrew        | `brew tap pratyay360/tap && brew install pratyay360/tap/ensor`                                                                 |
| Go install      | `go install github.com/pratyay360/ensor@latest`                                                                                |
| Shell script    | `curl -sSL https://raw.githubusercontent.com/Pratyay360/ensor/main/install.sh \| sh`                                           |
| goblin          | `curl -sf http://goblin.run/github.com/pratyay360/ensor \| PREFIX=~/.local/bin sh`                                             |
| Scoop (Windows) | `scoop bucket add pratyay360 https://github.com/pratyay360/scoop-bucket && scoop install pratyay360/ensor`                     |
| Stew            | `stew install pratyay360/ensor`                                                                                                |
| Prebuilt        | [GitHub Releases](https://github.com/Pratyay360/ensor/releases) — `.deb`, `.rpm`, `.apk`, Linux/macOS/Windows/FreeBSD binaries |


## Usage

### Scan and redact (interactive)

```bash
ensor
```

### Convert environment formats

```bash
# .env → JSON
ensor convert .env env.json

# JSON → YAML
ensor convert env.json env.yaml

# YAML → TOML
ensor convert env.yaml env.toml
```

### How it works

1. **Scan:** walks project files (respecting `.gitignore` and configurable skip paths).
2. **Detect:** runs the gitleaks/betterleaks engine plus custom patterns.
3. **Map or prompt:**
   - Match found in `.env`? Reuses the existing key.
   - New secret? Suggests a name (for example, `STRIPE_SECRET_KEY`) or prompts you.
4. **Redact:** replaces the hardcoded value with a `{KEY}` placeholder.
5. **Store:** writes secrets to `.env` (or your specified format).

## Demos

- [Interactive secret scanning and redaction (asciinema)](https://asciinema.org/a/1264776)
- [Environment file conversion (asciinema)](https://asciinema.org/a/1264777)
- [Video walkthrough on YouTube](https://www.youtube.com/watch?v=3d1xLYkeVsA)

## Best practices

- Run `ensor` before committing changes that may include credentials.
- Keep generated `.env` files out of version control (add them to `.gitignore`).
- Review redactions and check that placeholders match your app's settings.
- Use `ensor convert` when migrating configuration formats across tools and projects.

## Comparison: ensor vs. gitleaks vs. trufflehog


| Feature               | ensor               | gitleaks | trufflehog |
| --------------------- | ------------------- | -------- | ---------- |
| Detection             | ✅ (gitleaks engine) | ✅        | ✅          |
| Interactive redaction | ✅                   | ❌        | ❌          |
| Auto .env generation  | ✅                   | ❌        | ❌          |
| Format conversion     | ✅                   | ❌        | ❌          |
| TUI/Interactive       | ✅ (Bubble Tea)      | ❌        | ❌          |
| CI/CD JSON output     | ✅                   | ✅        | ✅          |
| Custom patterns       | ✅                   | ✅        | ✅          |


## Built with

- Go — single binary, cross-platform
- Bubble Tea — terminal UI framework
- Huh — forms and prompts for the TUI
- gitleaks / betterleaks — detection engine
- Cobra — CLI structure

## Links

- GitHub: [github.com/Pratyay360/ensor](https://github.com/Pratyay360/ensor)
- Releases: [github.com/Pratyay360/ensor/releases](https://github.com/Pratyay360/ensor/releases)
- Issues: [github.com/Pratyay360/ensor/issues](https://github.com/Pratyay360/ensor/issues)
- Discussions: [github.com/Pratyay360/ensor/discussions](https://github.com/Pratyay360/ensor/discussions)
- License: Apache 2.0

[![ensor interactive secret scanning and redaction asciicast](https://asciinema.org/a/1270301.svg)](https://asciinema.org/a/1270301)

[![ensor environment file conversion asciicast](https://asciinema.org/a/1270303.svg)](https://asciinema.org/a/1270303)

[![ensor CLI secret remediation workflow asciicast](https://asciinema.org/a/1270273.svg)](https://asciinema.org/a/1270273)

[![ensor CLI video walkthrough on YouTube](https://img.youtube.com/vi/3d1xLYkeVsA/hqdefault.jpg)](https://www.youtube.com/watch?v=3d1xLYkeVsA "ensor cli")
