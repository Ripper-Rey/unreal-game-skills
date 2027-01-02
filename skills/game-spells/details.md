# Spells in detail

## The four beats
| Beat | Length to start with | What it must say |
|---|---|---|
| Gather | 0.2 to 0.6 s | who casts, what kind, where it will go |
| Release | 1 to 3 frames | now |
| Flight | depends on distance | where it is, how fast, can I dodge |
| Impact | 0.1 s burst, 0.5 to 2 s afterwards | hit or missed, how strong, where |

Draw the brightness over time: low, rising, short peak at release, lower in flight, highest at impact, quick fall. If it is equally bright all the time, nothing feels strong.

## Three layers
Every effect needs a **core** (the clear shape), a **middle** (movement: curls, arcs, shards) and **small things** (sparks, dust). Build the core first and judge it alone. Small things without a core are only noise.

## Telling elements apart
| | Fire | Lightning | Ice |
|---|---|---|---|
| Shape | Round, torn, rising | Broken lines, sudden | Straight edges, points |
| Movement | Rolls, slows | Jumps, no in-between | Shoots out, stops dead |
| Time | Lingers | Gone in 0.1 to 0.2 s | Stays, cracks later |
| Light | Warm, flickers | Hard, cold, very short | Soft, steady, bluish |
| Sound | Roar | Crack | Ring, then creak |
| Mark left | Soot | Thin burnt lines | White frost that melts |

## Recipes
**Pull inwards.** Particles start on a sphere and speed up towards the middle; they shrink as they arrive. Then 2 to 4 frames of nothing. The stillness makes the release feel strong.

**Projectile.** Sweep from the last place to the new one. Start the trail at the bow or hand, not at the first frame in the air. Let the trail live on after the hit, so detach it instead of deleting it.

**Lightning path.** Start with a line. Put the middle point aside by a random distance at a right angle, about 10 to 20 % of the length; repeat with both halves, halving the distance. Four to six rounds are enough. Forks: 2 to 5, a third to half as long, half as thick. Show a path for 1 to 3 frames, then a new one.

**Frost.** Mask = saturate((radius - distance from the hit + noise of a crystal texture) / edge width). Radius grows fast, then slows. Also raise brightness and roughness, and change the normal. Melting plays it back, slower, with wet darkening.

**Burn mark.** The decal box must be deep enough for uneven ground but not reach the other side of a wall. `SetFadeOut` fades it; your material has to use the decal lifetime value for that, otherwise it disappears at once. Glow and soot need separate fades.

**Shockwave.** One ring, fast at the start, thinner as it grows, 0.15 to 0.3 s. Let it act on something: dust, grass, hair, water. A ring that touches nothing looks like an overlay.

**Shake by distance.** Strength and comfort: `game-impact`. `PlayWorldCameraShake` has an inner radius with full strength and an outer one where it ends.

## Particle systems in Unreal
- Fixed bounds on anything that runs on the GPU. Without them it vanishes at the edge of the screen.
- One-shots must end: loop count 1 and systems that finish when empty. Otherwise they pile up unseen.
- Change colour, size and strength through User parameters, not copies of the system.
- Use pooling for everything that is fired often.

## Fair in play
- The threat is visible before it can hurt, also for people who do not see colours well.
- The area that hurts is as large as the picture says, or slightly smaller.
- With many effects at once, lower the player's own ones before the enemy's.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Coloured fog | Only soft sprites | Give it a core shape |
| Hit feels late | Effect waits for the animation | Start at the contact |
| Effect gone at screen edge | Bounds | Fixed bounds |
| Arrow flies through people | Checks only its present place | Sweep |
| Slow when several burst | Large see-through layers | Fewer, shorter, smaller |

## Measure
Black and white picture: which element is it? Number of live systems after a minute of firing. Frame time with the biggest impact right in front of the camera.
