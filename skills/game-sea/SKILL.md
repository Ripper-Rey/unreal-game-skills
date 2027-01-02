---
name: game-sea
description: Use when working on the sea, waves, foam, shore, water colour, boats and floating, cloth or sails in the wind, storm clouds, rain at sea, spray, lightning, thunder, breaking wood, or tentacles and vines that reach and grip in Unreal Engine.
---

# Sea, boats and storms

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Rivers and waterfalls: `game-world`. Rain on land: `game-rain`. Collisions and weight: `game-physics`.

| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Gerstner waves | Sharp crests and wide troughs | Water plugin or a material with several summed waves | film from shore and boat |
| Buoyancy | Boat climbs and rolls with the swell | Sample the wave height at bow, stern and both sides | gap between hull and water in cm |
| Jacobian foam | Foam where crests fold | Foam mask from how much the waves squeeze the surface, plus foam at rocks and hull | film |
| Depth absorption | Clear shallows, dark deep water | Single Layer Water shading model | morning and evening |
| Wet and dry wood | A boat that looks used | Darker and smoother near the waterline | close-up |
| Cloth simulation | Sails, flags and tarps in the wind | Chaos Cloth, or a wind material for small far pieces | cost, comes to rest |
| Volumetric clouds | Dark towers lit from inside | Volumetric Cloud, with a flat far version if too slow | cost |
| GPU particles | Rain and spray | Niagara on the GPU, driven by one wind direction | cost |
| Fractal lightning | Branching bolts | Split a line again and again, add side branches, light the scene for a few frames, thunder later | film |
| Voronoi fracture | Wood breaks into chunks | Chaos geometry collection, long splinters for wood | cost of the heaviest moment |
| Inverse kinematics | A tentacle or vine that grips | FABRIK, CCDIK or Control Rig on a bone chain | gap to the target |

## Rules
- Use one wave formula for what is seen and for what floats. Two formulas drift apart.
- Lightning: no more than 3 flashes in one second, and never full white on the whole screen. Flashing can cause seizures.
- Match the sea to the mood of the scene. Rough water behind a calm talk pulls attention away.
