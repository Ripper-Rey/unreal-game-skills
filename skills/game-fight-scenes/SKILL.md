---
name: game-fight-scenes
description: Use when staging a fight or stunt in Unreal Engine - motion capture, sword or other weapon contact, sparks, afterimages, moonlit silhouettes, slow motion, speed ramps, freezing a moment, a camera that circles a frozen pose, or a game that stays in slow motion after a skip, death or menu.
---

# Fight scenes: motion, contact, time and camera

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Foot sliding, warping and ragdoll: `game-movement`. Charge-up, shockwave and breaking things: `game-impact`. Sparks from fire: `game-fire`. Shots and faces: `game-directing`.

Work in this order: movement, contact, time, camera, look. Use plain grey figures until the movement is right. If a fight is dull in grey, effects will not save it.

## Movement
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Motion capture | Real weight and timing | Recorded clip moved to your skeleton with the IK Retargeter. Read the terms of the library first | compare speed and height with the original |
| Foot planting | Fighters stand on the ground | Fix the retargeted feet first, then foot IK | slip in cm |
| Follow-through | A cut with the whole body behind it | Hips, chest, arm and blade reach top speed one after the other | order of the peaks |
| Loose parts | Clothes, hair and armour react | Chaos Cloth for cloth, Anim Dynamics for plates and straps. Plates swing little, sashes a lot | nothing passes through the body |

## Contact
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Exact touch | Blades really meet | Adjust both clips so the weapons cross at the impact frame | gap in cm |
| Contact sparks | Steel on steel | Niagara burst at the touching point, thrown along the direction of the cut, with a small short light | only where metal meets metal |

## Time
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Hit stop | The cut has force | Slow both fighters almost to zero for about 3 frames with Custom Time Dilation | music and controls go on |
| Speed ramp | Danger you can read, then speed | Curve on the time dilation: slow for the near miss, fast through the cut, soft changes between | no visible jump in speed |
| Orbit around a frozen moment | The pose from a new side | World almost stopped, camera moves in real time. In a cutscene, Sequencer holds the pose while the camera runs on | sparks, cloth and hair stop too |

## Look
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Moon behind the fighters | A clear outline | Cool directional light from behind, weak blue fill in front | pose readable as a black shape |
| Afterimage | The path of a fast move | A few copies of the pose, or a ribbon behind the blade, gone within a few frames | only during fast moves |

## Rules
- Count time tricks in real seconds, not in slowed game time. Otherwise a pause of 3 frames can last for minutes.
- In normal play use only hit stop and very short ramps. Long slow motion and orbits belong in cutscenes or a final blow, because the player loses control.
- One big time trick per fight. The second one is weaker.
- Do not cut or shake the camera at the moment of contact so much that the hit is lost.
- A camera that circles needs free space. Check for walls, trees and the ground on its whole path.
- Impact flash: one small, soft frame at the contact point, never the full screen again and again. More than 3 strong flashes in one second can cause seizures.
