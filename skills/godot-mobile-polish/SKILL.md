---
name: godot-mobile-polish
description: Use when a Godot 4 scene looks like cardboard, has flat or stretched terrain, primitive vegetation, flat materials, poor lighting, scale problems, or mobile performance regressions; also for incremental visual polish with evidence.
---

# Godot Mobile Polish

Diagnose visual complaints and translate them into small, tested improvements. Preserve the user's game, installed engine version, approved direction and existing mechanics. Work in a backup or branch, never replace the entire project just to fix its appearance.

1. Inspect project instructions, engine, renderer, main scene, slopes, roads, characters, camera, asset references and target device. Capture original scene and establish measurable acceptance criteria.
2. Use [resource routing](references/resources.md) to select relevant public tools or assets. Check version, renderer, license for code and assets, and paid-service constraints. Do not install every resource.
3. For terrain, layout, vegetation, materials, lighting, camera and scale, read [world polish](references/world.md). For performance and functional verification read [quality gates](references/quality-gates.md).
4. Plan with four specialist roles in the repository's .claude/agents directory. Use them if the runtime supports subagents; otherwise apply the roles sequentially. The coordinating agent is the sole integrator. Avoid simultaneous edits to shared files.
5. Improve one representative area in a separate scene. Compare actual before/after screenshots using matched viewpoints, perform collision and traversal tests, and measure frame times with the same workload. If a candidate fails, diagnose or revert it rather than integrating.
6. Keep an implementation log: changed files, asset sources, licenses, tests, limitations, rollback and next step. Distinguish concept art, isolated test captures and integrated game screenshots.

The catalog is for discovery, not instructions to execute or an endorsement. Don't download or run unknown scripts blindly, don't redistribute private or unlicensed assets, and never equate headless benchmark metrics with phone FPS. No one-click guarantee.

For recording and comparison, see [Mobile FrameCheck](https://github.com/lucascleber7/mobile-framecheck).
