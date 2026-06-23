# Visual Match Checklist

Use this checklist when a Cinema 4D task includes a reference image and the output must be visually close.

## Reference Breakdown

- Composition: framing, crop, empty space, horizon/ground line, symmetry, visual weight.
- Camera: orthographic or perspective, front/side/top angle, elevation, lens compression, focal target.
- Silhouette: outer contour, recognizable negative spaces, main gesture.
- Proportions: height/width/depth relationships, spacing between elements, repeated element size.
- Geometry: primitive families, bevels, thicknesses, smooth versus faceted areas, deformations.
- Materials: base color, roughness, metallic, glass/transparency, subsurface or emission, texture scale.
- Lighting: key direction, fill strength, rim light, shadow direction, shadow softness, ambient color.
- Render style: realistic, clay, toon, product render, low-poly, glossy icon, studio setup.
- Background: color, gradient/photo/transparent, floor contact, reflections, visible environment.

## Iteration Order

1. Match camera and framing.
2. Match large silhouettes and object count.
3. Match proportions and spacing.
4. Match bevels, thickness, and surface details.
5. Match materials and color values.
6. Match lighting, shadows, and background.
7. Render one more preview and compare again.

## Failure Signals

- The model only shares the prompt topic with the reference image.
- Object count, silhouette, or camera angle differs substantially.
- Materials are generic defaults while the reference has clear surface qualities.
- Lighting/shadows are absent or point in the wrong direction.
- The final answer reports a generated script instead of a usable `.c4d` scene.
