---
name: game-world
description: Use when working on terrain, hills, horizon, sky, haze, sunbeams, jungle or forest, trees, plants, ground, mud, rocks, cliffs, caves, rivers, waterfalls, fire, embers, smoke, flocks, or a creature's senses and hunting in Unreal Engine.
---

# World and creatures

Read `game-design-guide` first. Sea: `game-sea`. Fire up close: `game-fire`. Rigging and gaits of animals: `game-animals`. Materials: `game-surface`.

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

## Sky, water and fire
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Rayleigh scattering | Far hills turn blue | Sky Atmosphere and height fog | morning and evening |
| Image-based lighting | Wet and metal things mirror the sky | Sky Light | metal close up |
| Crepuscular rays | Sunbeams through gaps | Volumetric fog and the sun's scattering strength | cost, film |
| Flow maps | Water runs around rocks | Two offset texture phases blended along a flow direction | film, no pulsing |
| Blackbody | Believable fire colours | Blackbody material node driven by temperature | no pure white patches |
| Fluid simulation | Rolling smoke | Simulate outside the game and play back as flipbook or volume | cost, lit by the fire |

## Creatures
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Matched run cycle | Feet do not skate | Play rate from ground speed, or stride warping | slip in cm |
| Spring bones | Tail and ears lag and settle | Anim Dynamics | comes to rest after a stop |
| Boids | Birds or fish move as one | Niagara for many, simple code for few | film |
| Behavior tree | An animal that hunts | Behavior Tree or State Tree with AI Perception: patrol, notice, stalk, chase, search, give up | one test per state |

## Rules
- Make procedural things once from a seed and save them, so a scene always loads the same.
- A hunter must be readable: the player hears or sees a sign before the attack and can escape.
- Quiet scenes stay quiet. No bird bursts during an emotional talk.
