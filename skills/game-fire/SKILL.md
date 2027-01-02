---
name: game-fire
description: Use when working on fire, flames, firelight, flicker, heat haze, embers, sparks, smoke in a room, glowing or cooling hot metal, forging, quench steam, or dark scenes lit only by fire in Unreal Engine.
---

# Fire, sparks and hot metal

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. Glow, fog and film look: `game-surface`. Cost of particles and lights: `game-performance`. Fire as a spell or arrow: `game-spells`.

## Flames and their light
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Blackbody colour | Believable fire colours | BlackBody material node, about 900 K at the edge to 1500 K in the core. It gets dark very quickly below 2500 K, so multiply the result by a strength set by eye | core is orange to yellow, not a pure white patch |
| Turbulence | Flames that curl and tear apart | Curl Noise Force in Niagara, or a baked fluid flipbook | film, no flag-like waving |
| Flicker | Room that lives with the fire | Smooth noise on light strength. The speed depends on size: a torch about 7 times a second, a camp fire about 2, a large fire about 1, with small quick changes on top. Move the light a little so shadows move too | film of the wall |
| Heat haze | Air that bends | Refraction material on a few soft particles above the flame | strongest close to the fire, gone higher up |

## Embers and sparks
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Embers | Coals that breathe | Dark crust mask over an emissive layer, brightness from slow noise or the wind | neighbouring coals out of step |
| Spark trails | Fast sparks drawn as lines | Niagara sprites aligned to and stretched by velocity, as long as the way flown in about 1/30 s | slow sparks are short |
| Bouncing sparks | Sparks that belong to the room | Niagara collision, keep about 40 % of the speed per bounce, end after a few | none fall through the floor |

## Hot metal
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Glowing metal | Hot piece lights hands and face | Emissive material plus a real light that follows it. Small emissive shapes alone give noisy light | light and glow have the same colour |
| Cooling by thickness | Thin edge goes dark first | Temperature per point, falling faster where a thickness mask is thin, then the blackbody colour | edge dark while the spine still glows |
| Quench steam | A violent moment | Burst of steam, bubbles and spray, then slow mist. Glow falls at the same time, sound leads | film with sound |

## Smoke and exposure
| Technique | What it gives | Where to start in Unreal | Check |
|---|---|---|---|
| Smoke by density | Thick smoke hides, thin smoke veils | Opacity = 1 - exp(-density x distance). Local fog volume, or few large lit particles under the roof | roof fades, faces stay clear |
| Low exposure | Only the fire speaks | Fixed exposure, about 1.3 stops down (a factor of 0.4) as a start. Only after the fire has a real light | player still sees the way |

## Rules
- One temperature drives colour, glow and light. If they are set apart, they drift apart.
- Flicker gently. Strong flashing of the whole picture, more than 3 times in one second, can cause seizures.
- A flickering light that casts shadows redraws them all the time. Let one light per fire cast shadows, with a short range.
- Many small fires: full version near the player, a simple flipbook further away.
- Low exposure needs contrast, not blackness. Test it on a normal screen in a bright room.
- After the fire: embers last longest, with a little smoke and a quiet crackle.
