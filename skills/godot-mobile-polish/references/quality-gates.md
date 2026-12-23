# Quality gates

| Gate | Evidence | Reject if |
|---|---|---|
| Preservation | Baseline commit or backup, scope, engine and renderer | Existing approved work would be lost |
| Functional | Import/run validation, collision, traversal, camera, transitions, UI | Errors, new obstruction, clipping or broken interaction |
| Visual | Same-camera near/far, overhead, interior and exterior captures | Unacceptable drift, texture stretch, artifacts or misleading captures |
| Performance | Same scene, renderer, resolution, path, build, warm-up and device | Regression beyond agreed budget without clear tradeoff |
| Handoff | Source URL/license, changed files, tests, remaining defects, rollback | Missing provenance or unsupported pass claims |

Record average FPS derived from frame durations, p95/p99, slow-frame fraction, load time, memory and draw calls when available. A 60 FPS budget is about 16.67 ms. Distinguish CPU/GPU timing, headless runtime and real device performance. Compare multiple runs under similar temperature and background load; consider Android thermal adaptation and frame pacing. Never report synthetic or offscreen FPS as on-device results.

Use [Mobile FrameCheck](https://github.com/lucascleber7/mobile-framecheck) to collect and analyze callback intervals. Group instances spatially, avoid huge all-visible MultiMeshes, validate visibility ranges and texture compression, and stage asynchronous loading where useful. Do not make optimization claims without measurements. If testing is unavailable, report the blocker.

Report tested / untested / failed separately. Do not approve all models or maps because one passed. Maintain a rollback route.
