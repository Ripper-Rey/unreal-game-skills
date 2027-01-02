---
name: game-physics
description: Use when things fall, roll, stack, swing, get thrown or break in Unreal Engine and it goes wrong - objects pass through walls or the floor, shake, explode, never come to rest, behave differently at another frame rate, feel too light, or ignore collisions and overlaps.
---

# Physics that behaves

New feature? Read `game-design-guide` first. Ragdoll: `game-movement`. Boats: `game-sea`. Blows and breaking: `game-impact`.

## First question: does it need physics?
Physics is for things whose path nobody has to know in advance. If the story needs the trunk to land exactly there, animate it, and let physics move only the small pieces around it.

## How time runs
- By default one physics step per frame, at most 1/30 s long. Below 30 frames per second simulated things therefore run in slow motion.
- **Substepping** (project settings, physics) splits long frames. Defaults in 5.9: steps of 1/60 s, at most 6, switched off. That covers 0.1 s, so below 10 frames per second it still runs slow. Try it first when something is stable on a fast computer only.
- Apply a lasting force every frame as a **force**, a single push once as an **impulse**. An impulse in every frame depends on the frame rate.
- Your own movement code: multiply by the frame time, and split long frames into steps of at most 1/60 s if you use springs.

## Passing through things
An object is checked only where it is at each step. The way per step is speed x step time: 3,000 cm/s at 60 steps per second is 50 cm. Any wall thinner than that can be jumped over.

| Way out | When |
|---|---|
| Thicker collision, invisible behind the wall | Walls and floors. Cheapest, do it always |
| `bUseCCD` on the body | A few small, fast bodies |
| Sweep from old to new place | Arrows, bullets, blades: no simulated body needed |
| Limit the speed | Debris |

A thin one-sided floor is the classic case. Give floors at least 20 to 50 cm.

## Weight
- Heavy things do **not** fall faster. Weight shows in how slowly they start, how little they turn, how others move when hit, and in sound and dust.
- Set real masses, then look. Mass follows size: twice as large in every direction is really eight times as heavy. The mass Unreal works out grows less, about 4.8 times (`RaiseMassToPower` 0.75 in the physical material). Enter the mass yourself where it matters.
- Between touching or connected bodies keep the masses within about 1 to 10. A heavy thing on a light one shakes.
- Air drag through damping: 0.01 to 0.1 for stones, 1 and more for leaves.
- Things look small when they fall too quickly for their size. A fall of h metres takes √(2h / 9.81) s: 5 m takes 1 s. Check that the picture matches.
- Centre of mass low for everything that should stay upright.

## Who touches whom
Write a table: every kind of object against every other, with block, overlap or ignore. Then set it up once as named profiles, and use only those.

- Both sides must agree. The weaker answer of the two wins.
- Hit events from simulated bodies need "Simulation Generates Hit Events" on the side that listens. Overlap events need "Generate Overlap Events" on **both**.
- Give sight, camera and feet their own trace channels, so a bush can hide, and still let the camera and the foot through.
- Small debris ignores the player and other debris.

## Collision shapes
Few simple shapes: boxes, balls, capsules, some convex pieces. "Use complex as simple" is fine for still scenery but cannot be simulated. Show them with `show Collision`. A shape larger than the picture causes floating, a smaller one causes sinking.

## Calm down
- Let bodies fall asleep. Something that never sleeps costs time and trembles. Usual causes: overlapping at the start, a force that never ends, joints that fight.
- Stacks: place them without overlap and asleep, and wake them only when touched.
- Trembling joints: closer masses, more solver steps for that body (switch on the override of the iteration counts on the body, otherwise `SetPositionSolverIterationCount` does nothing), softer limits.
- After moving a body by hand, use a teleport and set its speed to zero. Otherwise it reads the jump as speed and flies away.

## Faults
| You see | Usual cause | Repair |
|---|---|---|
| Explodes at the start | Shapes overlap | Show collision, move apart |
| Falls through the floor | Thin floor, high speed, floor not loaded yet | Thicker floor; hold the object until the ground is there |
| Shakes on the ground | Mass differences, never sleeps | See Calm down |
| No event on touch | Event switch or answer on one side | Table; overlap: both sides, hit: the side that listens |
| Moon gravity | Objects too large, damping, slow motion | Real size, check fall time |
| Different on another computer | Frame rate | Substeps, force instead of impulse |
| Player gets kicked by debris | Debris blocks the player | Ignore |
| Object does not move at all | Shape missing, set to static, or complex collision | Simple shape, movable |

## Check
- The fastest thing against the thinnest wall, 100 times, at 20 and 60 frames per second. None gets through.
- Same throw at 30, 60 and 120: landing places differ by less than you would notice.
- Two minutes after the last touch: how many bodies are awake? It should be none.
- Heaviest moment: `stat physics` and frame time.
- Physics never repeats exactly. Do not test for an exact place, test for a region.
