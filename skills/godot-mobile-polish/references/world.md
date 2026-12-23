# World polish playbook

## Terrain looks flat, stretched or empty
Check map scale relative to the camera, character and traversal experience. Inspect ground slope, texture stretching, water transitions and repeated contours. Maintain the approved geographic layout; change terrain only in a candidate area first. Use appropriate terrain meshes or heightfields; Terrain3D and native chunked meshes are alternatives. Verify renderer, platform and memory before changing approach.

Compose recognizable areas with varied terrain, small landmarks, buildings and natural gaps. Measure actual travel time and avoid large empty stretches without purpose. Preserve existing roads and routes; add connective access based on terrain rather than arbitrary placement. Validate collision continuity and real pedestrian/vehicle traversal. Test the map from several regions and altitudes.

## Models look like cardboard
Determine whether the primary issue is faceted silhouette, UV stretch, flat albedo, missing roughness/normal detail, repeated textures, overly saturated lighting or missing shadows. Fix one issue at a time. Keep reasonable texel density and test steep slopes for stretch. Use coherent materials; distinguish wood, stone, plaster, glass and metal with controlled roughness, and preserve original style. Avoid default blocks being mistaken for finished geometry.

Build reusable modular wall, roof and trim components. Ensure door and window openings are actual usable openings when intended; check clearance against the existing player and furniture, and never place vegetation inside structures. Validate stairs and routes.

## Trees look like cones or cardboard
Choose a handful of original or licensed foliage meshes; vary height, rotation and species naturally. Use clumps, edges and clearings rather than uniform scatter. Keep vegetation off roads and inside-free structures. Test near/far silhouettes and LOD transitions. Use spatial instancing groups and distant representations where appropriate, measuring visibility and memory.

## Lighting and composition
Use coherent light direction, shadows, exposure, a restrained palette and sky that fits the level. Test materials under comparable light before replacing them. Expensive real-time GI, high resolution shadows or reflections may hurt mobile performance; choose based on measurements. Compare the same camera and resolution.

## Animation, UI and gameplay
Evaluate appearance separately from functionality. Keep character identity, anatomy and gameplay input unchanged during asset experiments. Check locomotion, animation transitions, camera clipping and UI safe areas. Never replace working systems with untested artistic prototypes.

## Example stage
A gray house and basic trees are a valid blockout. Preserve their footprint and usable collision; prototype textured walls, naturally shaped vegetation, terrain transitions and consistent light. Compare matched captures, walk the routes, check navigation and measure the target phone. Reject regressions. Generated concept art is not completion evidence.
