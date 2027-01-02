---
name: game-impact
description: Use when building characters and props for an Unreal Engine game, making reference sheets or videos, getting motion from video, or staging a heavy blow - contact, charge-up, hit stop, camera shake, shockwave, breaking objects and final light.
---

# Characters and heavy blows

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. How people move in general: `game-movement`. Magic and projectiles: `game-spells`. Weapons, slow motion and fight cameras: `game-fight-scenes`.

## Building the character
| Step | Goal | Check |
|---|---|---|
| Front, side and back sheet | Same proportions and clothes in every view, neutral pose | overlay the heights |
| Body from the sheet | Clean closed mesh in a neutral pose, ready for a skeleton | bend knees, elbows and shoulders |
| Folds and seams | Detail in normal maps, outline unchanged | light from the side |
| Face | Eyes, brows and mouth that can show anger, effort and pain | each expression alone, then mixed |
| Filmed reference | Side view, whole body in the picture, slow enough to read | every pose is visible |
| Motion from the video | Keep timing, foot contacts and hip turn when moving it to your skeleton | foot slip in cm |

## Staging the blow
| Step | Goal | Starting value |
|---|---|---|
| Charge-up | The player sees it coming | 0.3 to 0.7 s: crouch, tension, camera moves in a little |
| Contact | Fist, foot or weapon really touches at the impact frame | gap close to 0 cm, small give in cloth and skin |
| Hit stop | The blow has weight | 2 to 4 frames at 60 per second, up to 10 for the heaviest |
| Camera shake | Force reaches the viewer | short, fades quickly, can be turned off |
| Shockwave | Air and ground react | dust and leaves burst outward |
| Throw | Body reacts to the direction | active ragdoll, then control returns |
| Breaking things | The world reacts | prepared pieces, tidied up afterwards |
| Final light | One clear mood | one low sun, long shadows, mild colour grade |

## Rules
- Save the full set for the few blows that matter. If every hit has it, none feels heavy.
- Raw, personal violence is often stronger without hit stop or shockwave.
- Hit stop pauses the bodies, not music, voices or controls.
- White flash: one soft frame at most.
- Broken pieces must not block the way.
- Outside AI tools: read the licence and check where the files go. Never upload a person's face or private work without their yes.
