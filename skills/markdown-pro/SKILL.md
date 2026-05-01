---
name: markdown-pro
description: >
  Professional README files, technical documentation, and wiki pages.
  Activate when writing or improving documentation, READMEs, or guides.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Markdown Pro

## When to Activate
- Writing project READMEs
- Creating API documentation
- Building wiki pages or runbooks
- Writing changelogs or release notes

## Core Patterns

- **README structure**: Title + badges → Description → Demo/Screenshot → Features → Installation → Usage → API → Contributing → License
- **Badges**: Use shields.io for build status, version, license, coverage — they communicate project health instantly
- **Code blocks**: Always specify language for syntax highlighting: ` ```typescript `, ` ```bash `, ` ```json `
- **Admonitions**: Use `> [!NOTE]`, `> [!WARNING]`, `> [!TIP]` for GitHub-flavored callouts
- **Tables**: Align columns, use header separators, keep rows scannable — prefer tables over bullet lists for comparisons
- **Anchors**: Every `##` heading auto-generates an anchor — link to sections with `[text](#section-name)`
- **Mermaid diagrams**: GitHub renders Mermaid natively — use for architecture, flowcharts, sequence diagrams
- **Changelog format**: Keep a Changelog spec — Unreleased → Added/Changed/Fixed/Removed per version
- **Documentation-as-code**: Co-locate docs with code; update docs in same PR as code changes
- **Screenshots**: Use `<img>` with `width` attribute to control size; add `alt` text always

## Example Usage

```markdown
# Project Name

[![CI](https://github.com/org/repo/actions/workflows/ci.yml/badge.svg)](...)
[![npm](https://img.shields.io/npm/v/package-name)](...)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](...)

> One-line description of what this does and why it exists.

## Quick Start

```bash
npm install package-name
```

```typescript
import { doThing } from 'package-name';
doThing({ option: 'value' });
```

## API Reference

### `doThing(options)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `option`  | `string` | `'default'` | What this option does |
```

**Mermaid architecture diagram:**
```mermaid
graph TD
  Client --> API[API Gateway]
  API --> Auth[Auth Service]
  API --> DB[(Database)]
```

## Key Principles
1. Write for the reader who has 30 seconds — lead with value, defer details
2. Every code example must be copy-pasteable and working
3. Version-stamp screenshots and update them with releases
4. Use progressive disclosure: overview → getting started → detailed reference
5. Test your own installation instructions in a clean environment
