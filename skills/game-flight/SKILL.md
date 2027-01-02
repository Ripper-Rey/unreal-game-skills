---
name: game-flight
description: Use when working on planes, jets, cabins, plane windows, takeoff, flight rotation, contrails, engine effects, or cities and towns seen from the air in Unreal Engine.
---

# Planes and flying

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Storm clouds, rain and lightning: `game-sea`. Sky: `game-world`.

First decide what flies. An airliner and a fighter jet need different effects.

| Technique | What it gives | Fits | Where to start in Unreal | Check |
|---|---|---|---|---|
| Wingtip vortices | White ribbons from the wingtips | Jets in hard turns, airliners in damp air | Niagara ribbon, strength from load and humidity | film |
| Shock diamonds | Bright pattern in the exhaust | Rockets and fighter jets, mostly with afterburner. Never airliners | Layered glow and heat distortion | no pure white |
| Vapor cone | Cloud snapping around the plane | Only near the speed of sound | Short-lived mesh or particles by speed | film |
| Wave function collapse | A town that looks planned | Views from above | Build once from tiles and save. At night, lights and flat shapes can be enough | cost |
| Interior mapping | Rooms behind windows without geometry | Any building or parked plane | Material that traces a box behind the glass | walk or fly past |
| Quaternion rotation | Rolls without flips | Everything that turns freely | Keep the orientation as `FQuat` and do not go through pitch, roll and yaw on the way | largest turn per frame |

## Rules
- Do not mix quaternions and plain angles in one rotation path. That is where sudden flips come from.
- For a cabin scene, moving light, sound and small shakes sell the flight more than the outside view.
- Camera roll can make people sick. Keep it gentle or give a setting for it.
