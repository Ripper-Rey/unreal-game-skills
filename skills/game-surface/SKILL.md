---
name: game-surface
description: Use when something in an Unreal Engine scene looks like plastic, flat, repeated, floating above the ground or cut out, or when working on materials, noise, normal maps, roughness, contact shadows, soft shadows, light through leaves or skin, rim light, reflections, caustics, fog, glow, exposure or tone mapping.
---

# Surfaces and the light on them

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Wet ground and rain: `game-rain`. Fire and hot metal: `game-fire`.

| Technique | What it fixes | Where to start in Unreal | Check |
|---|---|---|---|
| Procedural noise | Flat or repeating colour | Several sizes of noise in colour and roughness | near and far picture |
| Normal mapping | No cracks, seams or grain | Detail normal on top of the main one | light from the side |
| Roughness map | Everything shines the same | Wet against dry, polished against worn | move a light across it |
| Ambient occlusion | Objects seem to float | Lumen has its own short-range occlusion; without Lumen use screen-space occlusion. Contact shadows in both cases | close-up at the ground |
| Soft shadows | Hard edges everywhere | Virtual Shadow Maps and the sun's source angle | sharp at the foot, soft far away |
| Subsurface scattering | Skin and leaves look solid | Subsurface or Two Sided Foliage shading models | against the light |
| Fresnel rim light | Person melts into the background | A real light behind the person before any material trick | dark background |
| Reflections | Water looks dull | Lumen reflections. A planar reflection draws the scene again and needs a project setting | low camera over water |
| Water caustics | Dead river bed | Moving pattern as light function or decal, only where sun reaches the water | film by day |
| Volumetric fog | No depth | Height fog with volumetric fog | far things lose contrast, faces stay clear |
| Emissive bloom | Glow looks fake | Only real light sources glow | bright cloth must not glow |
| Filmic tone mapping | Burnt highlights | Unreal's own film curve. Do not add a second one | night readable, no pure white patches |

## Rules
- When something looks like plastic, work in this order: roughness, normal map, colour noise, contact shadow.
- Keep exposure steady while walking. It should not pump between sun and shade.
- Glow, fog and film look belong together. Change one, then check the other two in the same picture.
- Detail far away costs time and shows nothing. Fade it out.
- One scene at a time, before and after from the player's camera.
