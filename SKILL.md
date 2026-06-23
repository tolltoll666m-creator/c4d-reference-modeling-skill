---
name: c4d-reference-modeling
description: Create or revise Cinema 4D (.c4d) scenes from reference or example images with strict visual matching. Use when the user asks Codex to generate, model, fix, or compare a C4D/Cinema 4D file, especially from an image, render, product mockup, icon, abstract scene, object reference, or screenshot. Enforce image-first analysis, C4D-native modeling workflows, preview rendering, and visual comparison; avoid defaulting to Node.js/Python file generators for C4D modeling unless the user explicitly requests automation.
---

# C4D Reference Modeling

## Core Rule

Inspect the reference image before creating or editing any C4D scene. Do not infer the design from the prompt alone.

Default to Cinema 4D-native modeling and scene-authoring workflows. Do not create Node.js, Python, or other external generator files as the primary solution unless the user explicitly asks for code generation or there is no practical C4D-native path. If automation is necessary, keep it minimal, explain why, and use it only to drive Cinema 4D operations, not to replace visual matching.

## Workflow

1. Gather inputs
   - Locate every reference image, existing `.c4d` file, texture, material, or render the user supplied.
   - If no reference image is available but the request depends on one, ask for it before modeling.
   - If the user supplied an existing scene, inspect it before changing it.

2. Analyze the reference image
   - Use visual inspection tools for local images.
   - Identify composition, camera angle, focal length impression, object count, silhouette, proportions, topology cues, material types, colors, lighting, shadows, background, and render style.
   - Write a short modeling target list before building anything.

3. Build with C4D-native intent
   - Prefer C4D objects, generators, splines, deformers, MoGraph, volumes, fields, materials, lights, cameras, and render settings.
   - Match the reference from large forms to small details: silhouette first, proportions second, materials/lighting third, decorative details last.
   - Use procedural objects only when they help preserve editability and visual fidelity.
   - Avoid producing standalone `.js` or `.py` scripts as the deliverable. Temporary helper scripts are acceptable only when required to operate C4D or batch repetitive C4D-native steps.

4. Render and compare
   - Create a preview render or viewport capture from the intended camera.
   - Compare the preview against the reference image, not against memory.
   - Check at least silhouette, camera angle, object placement, scale relationships, material color/roughness/metalness/transparency, lighting direction, shadow softness, and background.
   - Iterate until major visual differences are corrected or explicitly documented.

5. Deliver
   - Provide the `.c4d` file and any required texture assets.
   - Include the preview render when possible.
   - State remaining mismatches honestly if exact matching is limited by missing assets, unavailable plugins, renderer differences, or ambiguous reference details.

## Anti-Patterns

- Do not skip image inspection because the prompt describes the scene.
- Do not generate arbitrary geometry that only loosely follows the reference.
- Do not treat a C4D request as a generic programming task.
- Do not create a Node.js/Python project whose main purpose is to synthesize a `.c4d` file unless explicitly requested.
- Do not declare success without rendering or visually checking the result when a reference image exists.

## Quality Gate

Before final response, verify:

- The reference image was actually inspected.
- The scene has an intentional camera matching the reference view.
- The preview render/capture resembles the reference in composition and proportions.
- Materials and lighting were adjusted after comparison.
- The final deliverable is a C4D scene, not merely source code for generating one.

For stricter review, read `references/visual-match-checklist.md`.
