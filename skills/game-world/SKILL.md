---
name: game-world
description: Use when working on terrain, hills, horizon, sky, haze, sunbeams, jungle or forest, trees, plants, ground, mud, rocks, cliffs, caves, rivers, waterfalls or flocks in Unreal Engine.
---

# World

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Sea: `game-sea`. Fire up close: `game-fire`. Rigging and gaits of animals: `game-animals`. Behaviour in detail: `game-creature-ai`. Layout and borders: `game-level-design`. Materials: `game-surface`.

## Land and plants
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| L-systems | Trees with natural branching | Make 8 to 12 trees in a modelling tool and reuse them. One unique mesh per tree costs too much memory | side by side, cost |
| Poisson disk | Plants that are neither in a grid nor in clumps | PCG with pruning by distance | smallest distance per kind |
| Hydraulic erosion | Hills with gullies and ridges | Erode the height map in a terrain tool, then import | picture before and after |
| Level of detail for terrain | Fine ground near, coarse hills far | Landscape or Nanite | walk film, no visible edge |
| Texture splatting | Sand, grass, mud and rock blend | Layers by height and slope, borders broken up with noise | close and far picture |
| Triplanar mapping | No stretched texture on cliffs | World-aligned material functions | steep faces close up |
| Parallax occlusion | Ruts and footprints with depth | Parallax material near the player only, or Nanite displacement | cost |
| Marching cubes | Smooth caves | Build once and save as a normal mesh with collision | walk in and out with the camera |

## Sky and water
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Rayleigh scattering | Far hills turn blue | Sky Atmosphere and height fog | morning and evening |
| Image-based lighting | Wet and metal things mirror the sky | Sky Light | metal close up |
| Crepuscular rays | Sunbeams through gaps | Volumetric fog and the sun's scattering strength | cost, film |
| Flow maps | Water runs around rocks | Two offset texture phases blended along a flow direction | film, no pulsing |

## Flocks
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Boids | Birds or fish move as one | Niagara for many, simple code for few | film |

## Rules
- Make procedural things once from a seed and save them, so a scene always loads the same.
- Quiet scenes stay quiet. No bird bursts during an emotional talk.
