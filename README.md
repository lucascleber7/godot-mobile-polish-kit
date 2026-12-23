# Godot Mobile Polish Kit

**From cardboard blockout to a polished, playable world.**

![Before and after concept artwork: graybox courtyard and polished visual direction](assets/before-after.jpg)

*Original illustrative concept artwork, not a game screenshot, benchmark, or guaranteed result.*

**1 agent skill · 4 specialist roles · 413 public GitHub references**

A practical workflow for Claude Code and compatible AI coding agents: diagnose the ugly or empty scene, select relevant resources, prototype, test and integrate without destroying approved work.

- **World designer** — terrain, roads, vegetation and coherent places.
- **Technical artist** — geometry, materials, lighting and LOD.
- **Gameplay integrator** — interaction, collision, animation and UI.
- **Mobile QA** — reproducible verification and actual device performance.

## Start here

Clone or download this repository and give your agent the path to [the skill](skills/godot-mobile-polish/SKILL.md), or copy its complete folder into a supported skills directory. For Claude Code, four role definitions are available in [.claude/agents/](.claude/agents/). Compatible hosts can invoke specialists; other hosts can run the reviews sequentially.

Example prompt:

> Use the godot-mobile-polish skill. My Godot world looks like cardboard and feels empty. Inspect my project, choose licensed resources only when needed, improve one representative area, capture matched before/after views, test it, measure the target phone and preserve working systems.

[Agent skill](skills/godot-mobile-polish/SKILL.md) · [Resource router](skills/godot-mobile-polish/references/resources.md) · [Public catalog](PUBLIC_CATALOG.md) · [Mobile FrameCheck](https://github.com/lucascleber7/mobile-framecheck)

The kit itself needs no paid API. Some references may have separate costs or license restrictions. No automatic bulk-installation or one-click game guarantee.

## Status

Initial public documentation kit; four agent role definitions, not four agents running continuously. Structural checks passed; cross-agent behavior and Android end-to-end testing remain pending. Created with AI assistance. No private game assets included. Independent, not affiliated with Anthropic or Godot. MIT applies to original kit materials; referenced projects and assets retain their own licenses.
