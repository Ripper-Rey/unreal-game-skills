---
name: game-rain
description: Use when working on rain, overcast light, wet ground, puddles, ripples, splashes, dripping roofs, fogged windows, water drops on glass, wet clothes, or warm light against cold weather in Unreal Engine.
---

# Rain and wet surfaces

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Storms at sea and lightning: `game-sea`. Dry materials: `game-surface`.

Start with one value for how hard it rains, from 0 to 1. Light, wetness, ripples, drips and sound all read it. Some may lag behind, for example the ground dries slowly, but none may contradict it.

| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Overcast light | Grey sky without hard shadows | Turn the sun far down, let the Sky Light carry the scene | no hard shadow edge |
| Wet darkening | Ground that looks soaked | Lower base colour and roughness on materials that soak up water: stone, soil, wood, cloth. Metal and glass get smoother, not darker | same view wet and dry |
| Puddles | Water where it would really collect | Mask from height and slope, flat normal, very low roughness, soft edge | none on slopes |
| Stretched reflections | Lamps smear towards the camera | Low but not zero roughness on wet ground, seen from a low angle. Lumen reflections do the stretching | low camera at night |
| Ripples | Puddles that react to drops | Rings in the normal map with random places and start times | no visible repeat |
| Splash crowns | Drops that hit something | Small Niagara sprites or meshes near the camera, shown for 3 to 5 frames | cost |
| Backlit rain | Rain seen where light is behind it | Streaks lit by the scene, faint in front of dark things | film past a lamp |
| Drips | Life after the rain, a quiet rhythm | Spawn points along edges, roughly one drop per second at each, slightly irregular, with sound | film with sound |
| Condensation | Warm room, cold outside | Fog mask on the glass, thicker at the edges, wiped where hands have been | from both sides |
| Droplet trails | Drops that clear a line | Moving drops write a trail into the fog mask, which slowly fills again | film |
| Wet cloth | Heavy, clinging fabric | Darker and smoother material, less movement in the wind, more damping, drips from the lowest points | no clipping |
| Warm light inside | A place you want to enter | Lamps at about 2400 K against the cold outside, light falling on the wet ground | picture of both together |

## Rules
- No rain under a roof. Test it from the player's eyes, also while walking in and out.
- An effect shorter than one frame may never be seen. At 60 frames per second one frame is 16.6 ms.
- More mass alone does not make simulated cloth look heavy, because heavy and light things fall equally fast. Change damping, stiffness and wind as well.
- When the rain stops, stop the drops first, then the ripples, then the drips. The ground dries last.
- Rain must not hide what the player looks for.
- Sound carries much of the rain. Change it under a roof and on different materials.
