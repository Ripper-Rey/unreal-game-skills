---
name: game-spells
description: Use when working on spells, magic, elemental arrows or other projectiles, casting and release, magic fire, lightning or ice, scorch or frost marks and shockwave rings in Unreal Engine.
---

# Spells and elemental projectiles

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. If the game has no magic, take only what fits, such as impact marks and camera shake. Flames and embers in detail: `game-fire`. Heavy blows: `game-impact`. Natural lightning: `game-sea`.

Every spell has the same four beats: gather, release, flight, impact. Build them in plain grey first and get the timing right. Add the element afterwards.

## Cast and release
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Anticipation | The player feels power building | Niagara particles attracted to a point at the hand or arrow, a short still moment, then release | the button still feels quick |
| Shockwave | The air reacts | One thin refraction ring for a few frames, dust on the ground, grass bent through its wind material | grass moves with the ring |

## Fire
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Flipbook simulation | Flames with real curls | Smoke or fire simulated outside the game, played as SubUV sprites. Motion vectors keep it smooth with few pictures | no visible loop or stepping |
| Travelling light | The arrow lights the room as it passes | Point light attached to the projectile, short range, gentle flicker | cost with several arrows in the air |
| Burn marks | The hit leaves a trace | Decal with scorch, glowing cracks and soot. The glow fades first, the soot later | not stretched around corners |

## Lightning
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Branching bolts | A strike that looks alive | Niagara ribbons: one main line, shorter and thinner forks, white core and coloured glow. New path at each strike | no two strikes alike |
| Curl noise | Sparks that swirl | Curl Noise Force, weaker with age, so sparks settle | film |

## Ice
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Refraction | Clear, hard crystal | Translucent material with refraction and flat, sharp faces, a few cracks and a faint glow inside | reads as ice against bright and dark |
| Frost spread | Cold that crawls over the surface | Mask that grows from the hit point, its edge broken up by a crystal texture, with a few small crystal meshes | grows fast, then slows down |

## Feel
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Camera shake | Weight | Camera Shake asset, small at release, larger at impact, weaker with distance, over in less than half a second | a setting to turn it down or off |

## Rules
- Each element needs its own shape, movement and sound, not only its own colour. The test: is it still clear in black and white?
- The effect must not hide the target or the enemy's next move.
- Repeated lightning: no more than 3 strong flashes in one second. More can cause seizures.
- See-through layers on top of each other are expensive. Measure with the effect filling the screen.
- Limit marks: a fixed number of decals, the oldest goes first. Reuse projectiles and particles.
- The hit counts when the arrow touches, not when the effect is finished.
