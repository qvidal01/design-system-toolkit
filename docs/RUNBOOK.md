---
runbook: true
repo: design-system-toolkit
status: paused
type: tool
updated: 2026-12-01
health: unknown
deploy: not deployed
next: review runbook
owner: aiqso
verdict: archive
---

# design-system-toolkit — Runbook

## Purpose

This repository builds self-contained Claude Design design-system cards from a product's existing brand assets and design tokens. It is intended for brand-only systems or token sets without a web component build: configure Brand, Color, Type, or simple Component cards, render them for visual verification, and then push them to a Claude Design design system through DesignSync MCP. Products with a real React/shadcn and Tailwind component library should use the official `design-sync` CLI instead.

## Stack

- Python 3 builder modules in `dscards/`.
- Standalone HTML/CSS cards with inline SVG assets and an `@dsCard` marker.
- A POSIX shell render helper using headless Chrome for screenshots.
- DesignSync MCP for registering and pushing generated cards.

## Where it runs

The builders run locally with Python 3, and card verification runs locally through headless Chrome. Generated cards are intended for a `claude.ai/design` design system. The repository documents no deployed service, host, or runtime environment of its own.

## Run / deploy

Build the documented demo and render-check its color card:

```bash
python3 examples/build_demo.py
verify/render.sh out/colors.html out/c.png 820x560
```

Generated `out/` content and PNG screenshots are ignored by Git. There is no documented deployment for this repository. To publish cards, follow the README's DesignSync MCP sequence: identify the design-system project, finalize the plan, write files, register assets, confirm with `list_files`, then refresh the design system and check its Published setting.

## Health & recovery

Health is unknown: the repository documents no automated test suite, CI check, or live health endpoint. The available mechanical check is to regenerate a card and render it to a screenshot for visual inspection. After a push, use DesignSync `list_files` to confirm the files; if cards do not appear, verify that `register_assets` was run, then refresh or reopen the design system.

## Current status

The latest commit is `4de7033` from 2026-09-02, which relicensed the repository to MIT and removed client-specific example configs. The preceding commits added a proprietary-license document that was superseded, Network Sentinel and Subjectly examples, a full example design system, multi-family typography specimens, and the reusable card builders. With the latest commit less than 180 days old but more than 30 days old as of 2026-12-01, the repository is paused under the requested recency rule.

Verdict reason: Archive it because development is currently paused, but its reusable builders, verification workflow, and worked examples remain worth keeping.

## Links

- [Repository README](../README.md)
- No Odoo project is named in the repository documentation.
