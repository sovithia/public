# CLAUDE.md

## Project Overview

This repository contains a **Propeller Ads Pop-Under JavaScript library** — a single, pre-built/minified JavaScript file (`propelleradspopunder.js`) for serving pop-under advertisements via the Propeller Ads network (graizoah.com).

**Author:** Sovithia S (sen.sov@gmail.com)
**Created:** October 2020

## Repository Structure

```
public/
└── propelleradspopunder.js   # Minified ad-serving script (~59KB, single line)
```

This is a minimal repository with no build system, tests, or additional tooling.

## Technology

- **Language:** JavaScript (ES5-compatible, heavily obfuscated/minified)
- **Pattern:** IIFE (Immediately Invoked Function Expression)
- **Runtime:** Browser — uses `XMLHttpRequest`, dynamic `<script>` injection, `atob()` for base64 decoding
- **Ad Zones:** IDs `3604013`, `3604012` on `graizoah.com`

## Development Workflow

There is no build, test, or lint pipeline. The JavaScript file is pre-built and ready for direct embedding in web pages via a `<script>` tag.

- **No package.json** — no npm dependencies or scripts
- **No test framework** — no automated tests
- **No linter/formatter** — no ESLint, Prettier, etc.
- **No CI/CD** — no GitHub Actions or other pipelines

## Git Conventions

- **Default branch:** `master`
- **Remote:** origin
- Commit messages use imperative mood (e.g., "Create propelleradspopunder.js")

## Key Notes for AI Assistants

1. The sole code file is **minified/obfuscated** — variable names are single-letter with suffixes (e.g., `$._Eu`, `$.Bb`). Do not attempt to refactor or prettify it unless explicitly asked.
2. Configuration values (zone IDs, domains, tokens) are **base64-encoded** within the script.
3. This file is likely **generated output** from a separate source — modifications should be made with care since the original source is not in this repo.
4. There are no dependencies to install and no build steps to run.
