# SchoolClaude Skills Repository

This repository contains 101 battle-tested Claude Code skills for the School Claude marketplace.

## What Are Skills?

Skills are structured prompts that teach Claude Code how to handle specific technical tasks with expert-level depth. Each skill lives in `skills/<name>/SKILL.md` and follows a standardized format with frontmatter, activation conditions, core patterns, examples, and principles.

## How Claude Code Loads Skills

When you install this plugin, Claude Code reads SKILL.md files and uses them as context when you invoke related tasks. Skills activate automatically based on trigger conditions described in each file's frontmatter `description` field.

## Repository Structure

```
schoolclaudeskills/
├── package.json          # Plugin metadata
├── README.md             # Full marketplace documentation
├── CLAUDE.md             # This file — harness instructions
└── skills/
    └── <skill-name>/
        └── SKILL.md      # Skill definition
```

## Skill Categories

- **Beginner (8)** — Core fundamentals every developer needs
- **Visual Design (8)** — Advanced CSS effects and UI systems
- **Animations (8)** — Physics-based and scroll-driven motion
- **Navigation & Layout (4)** — Navigation systems and CSS architecture
- **Frontend (8)** — React, TypeScript, PWA, performance
- **Backend (5)** — APIs, databases, GraphQL, Node.js
- **DevOps (4)** — CI/CD, security, testing, clean code
- **Game Design (3)** — Economy, live service, player psychology
- **UX Review (3)** — Heuristic audits and color theory
- **AI/ML (8)** — Claude API, agents, LangChain, vector DBs
- **Mobile (6)** — React Native, Flutter, offline-first
- **Python (6)** — asyncio, FastAPI, Django, data processing
- **Cloud (6)** — AWS, Vercel, Cloudflare, Supabase, Firebase
- **Data Engineering (5)** — SQL, Redis, Kafka, Elasticsearch
- **Monitoring (4)** — Observability, error tracking, analytics
- **Architecture (5)** — Monorepo, microservices, event-driven
- **i18n/Content (4)** — Internationalization, RTL, CMS
- **WebGL/Graphics (4)** — Three.js, Canvas, GLSL shaders, SVG
- **Bonus (2)** — Auth patterns, Nx monorepo

## Author

Built by **eliranabu** for [School Claude](https://schoolclaude.vercel.app) — the Hebrew-first AI learning marketplace.
