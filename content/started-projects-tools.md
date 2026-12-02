---
title: Getting Started with Projects & Tools
description: >-
  Start here for a tour of open-source tools by Pratyay Mustafi: Drawy, DrawX,
  ensor, forgit, LightCMS, QCADesigner-E, and VN Video Editor.
weight: 1
draft: false
slug: started-projects-tools
taxonomies:
  tags:
    - open-source
    - cli
    - drawy
    - forgit
    - lightcms
date: '2023-11-28T19:04:56.670Z'
updated: '2026-12-02T00:00:00Z'
---
Welcome to the docs. Use the links below to jump directly to installation commands, architecture notes, and configuration examples for each project.

## Project guides

### 1. Forgit: one CLI for all Git forges

A Go command-line tool that lets you manage repositories, issues, and pull requests across GitHub, GitLab, Gitea, Forgejo, Bitbucket, and SourceHut from one config file.

- [Forgit overview & installation](@/guides/forgit/forgit-a-cli-for-all-the-gitforges.md)
- [Configure Forgit & password managers](@/guides/forgit/config.md)
- [Default multi-forge behaviour & `--instance`](@/guides/forgit/default-behaviour.md)

### 2. Ensor: find and redact hardcoded secrets

An interactive Go CLI built with Bubble Tea and Huh. It scans codebases for hardcoded secrets, extracts and redacts them into `.env` placeholders, and converts environment files between `.env`, JSON, YAML, and TOML.

- [Ensor documentation and installation guide](@/ensor.md)

### 3. Drawy & DrawX whiteboards

Whiteboard tools for real-time team collaboration and offline desktop use, built on Excalidraw:

- [Drawy overview, architecture & self-hosting](@/drawy.md) — Quick start, Cloudflare Durable Objects architecture, and deployment notes.
- [Drawy user guides](@/guides/drawy/_index.md) — Step-by-step guides for creating accounts, sharing canvases, using libraries, and privacy.
- [DrawX desktop app](@/guides/drawx.md) — 100% offline Tauri whiteboard for Linux, macOS, and Windows.

### 4. LightCMS

A Git-native, static-site-generator-neutral CMS with a live WYSIWYG preview for Zola, Hugo, Astro, Jekyll, and Eleventy.

- [LightCMS overview & setup](@/lightcms.md)

### 5. QCADesigner-E Linux AppImage

A portable Linux AppImage for Quantum-dot Cellular Automata (QCA) circuit simulation and energy dissipation estimation, with no build step or host dependencies.

- [QCADesigner-E Linux AppImage guide](@/qcadesigner-qca-simulator-power-estimation-linux.md)

### 6. VN Video Editor (VlogNow) Linux AppImage

An unofficial, Wine-powered AppImage packaging VN Video Editor for Linux with 4K export and keyframe animation.

- [VN Video Editor Linux AppImage guide](@/vn-video-editor-appimage.md)

### 7. Dynamic UPI QR code generator

Create UPI QR codes for payments and browser payment links using Rust compiled to WebAssembly.

- [Dynamic UPI getting started guide](https://dynamic-upi-qr.netlify.app/)
