---
name: game-movement
description: Use when working on how characters move in Unreal Engine - walking, running, sprint, jump, landing, vault, climbing, attacks, hits, ragdoll, IK, foot sliding, snapping or popping between animations, hair and cloth follow-through.
---

# Character movement

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Heavy blows: `game-impact`. Staged fights and slow motion: `game-fight-scenes`. Animals: `game-animals`.

| Technique | What it fixes | Where to start in Unreal | Check |
|---|---|---|---|
| Gait | Walk looks like gliding | Clips with heel strike, toe-off and arms opposite the legs | film from side and front |
| Foot locking | Feet slide | Foot Placement or Leg IK node, with foot contact curves | foot slip in cm while planted |
| Counter-rotation | Stiff upper body | Shoulders turn against the hips, head stays steady | head movement |
| Follow-through | Hair and clothes stop dead | Anim Dynamics, Chaos Cloth or physics on extra bones | film a sudden stop |
| Additive lean | Turns look weightless | Additive lean poses driven by turn rate and speed | film |
| Stride warping | Feet do not match the speed | Stride Warping node (Animation Warping plugin) | slip at top speed |
| Anticipation | Jump starts from nothing | Short crouch before take-off, without making the button feel late | delay in ms, film |
| Hang time | Jump feels like a falling stone | Lower gravity scale near the top | height and time |
| Landing recovery | Landing snaps | Landing clip chosen by fall speed, knees and hips absorb | largest bone jump per frame |
| Motion warping | Hands miss the ledge | Motion Warping plugin with a warp target on the obstacle | gap in cm |
| Surface normal | Feet hover on slopes | Trace under each foot, align to the surface | gap and angle |
| Hand IK | Palms float | Two Bone IK or Full Body IK with a sensible elbow direction | gap in cm |
| Inertialization | Pop between moves | Inertialization node, blends that request it | largest bone jump per frame |
| Kinetic chain | Punch comes only from the arm | Peak speed runs foot, hip, shoulder, hand | order of the peaks |
| Active ragdoll | Body goes limp when hit | Physical Animation component, simulate below a bone, blend back | time until control |

## Rules
- Fix foot sliding before adding anything on top. Every later layer inherits it.
- If a character is hurt or tired, keep that visible under the new movement.
- Work by bone name and skeleton, not per mesh, so bodies can be replaced later.
- Turn free-play moves off in scripted scenes.
- Add and test one small group at a time. Two new layers at once hide which one broke.
