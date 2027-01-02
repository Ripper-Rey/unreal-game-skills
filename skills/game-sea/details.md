# Sea in detail

## Waves from real numbers
Deep water: speed = √(g x length / 2π), time between crests = length / speed.

| Length | Speed | Time between crests |
|---|---|---|
| 2 m | 1.8 m/s | 1.1 s |
| 10 m | 4.0 m/s | 2.5 s |
| 50 m | 8.8 m/s | 5.7 s |
| 100 m | 12.5 m/s | 8.0 s |

Long waves are faster. If all your waves move at one speed, the sea looks like a carpet being pulled. Waves break when they are higher than about 1/7 of their length.

Gerstner wave: a point moves in a circle, so crests get sharp. With k = 2π / length and height A, the sum of (steepness x k x A) over all waves must stay at 1 or below, otherwise the surface folds through itself and makes loops.

Use 4 to 8 waves within about 30 to 40 degrees of the wind, lengths that are not simple multiples of each other, plus two moving normal maps for the small ripples.

## Boat bounces like a toy, water inside: repair
1. **Natural rhythm.** A floating body swings up and down in about 2π x √(depth below water / g). 0.5 m deep: 1.4 s. 1 m deep: 2 s. Much quicker looks like a toy. Real weight and a real depth repair this, not a slower game.
2. **Damping.** For each floating point: ratio x 2 x √(k x m), with k the push per metre and m the share of the weight on that point. Ratio 0.5 to 1. Below 0.2 it bounces.
3. **Skip short waves.** Waves shorter than the hull do not lift it. Use only the longer ones for the floating height.
4. **Steps.** Use physics substeps if it shakes only at a low frame rate.
5. **Water inside.** The sea surface runs straight through the hull. Cut it out in the water material: give the material the place and turn of the boat and a simple hull shape (a box or ellipse is often enough), and hide the water where the point lies inside. Check that your water material allows masking.

**Trap:** the Water plugin's exclusion volume is about swimming. It does not hide the surface.

## Calm bay, open sea
Islands and bays block waves. Reduce height by a painted mask near the shore. In shallow water waves get slower, shorter and steeper and turn towards the beach.

## Floating
1. Read the water height at 4 points or more: bow, stern, left, right.
2. Each point below the surface pushes up in proportion to its depth, up to a limit.
3. Damp the vertical speed at each point, and sideways speed of the hull more than forward speed.
4. Put the centre of mass low.

Resting depth: push of all points = weight. Tune that first with a still sea, then switch the waves on. A point has to ask for the height at its own displaced position; for steep Gerstner waves repeat the question two or three times.

If you use the Water plugin, `TryQueryWaterInfoClosestToWorldLocation` can fail and must be checked; the older version without `Try` is marked as outdated since 5.7.

For a story scene, do not simulate: move the boat with a smooth path and the same wave formula. Physics may ruin the timing of the scene.

## Colour
Light is lost with depth: what is left = exp(-loss x depth). Red goes first, then green, blue last. Clear water: loss per metre of roughly 0.35 red, 0.07 green, 0.03 blue. Near a muddy shore all of them are higher and green survives best. Count the way down and the way back to the eye.

At a low angle water mirrors the sky, from above you look into it. If the sea looks like blue paint, the mirror part is missing.

## Shore
Foam lines that run up, stop, and leave a thin film. Wet sand darker and smooth, drying from the top. The water's edge must not be a straight cut: fade over 5 to 20 cm of depth.

## Storm
- Big slow swell first, short waves on top, foam in streaks along the wind, spray off the crests.
- Thunder 3 s per kilometre after the bolt. Near: crack. Far: rumble.
- A bolt lights the clouds from inside. One or two weak pulses after the main one within 0.3 s, then at least a second of pause. All together never more than 3 flashes in one second.

## Cloth in the wind
Wind comes in gusts: slow changes of 2 to 6 s with quick ones on top. Pin the corners that are tied. If cloth flutters like paper, raise its weight per area and its damping. If it passes through the mast, make the collision shape thicker than the mast.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Boat floats above or dips through | Two wave formulas | Share one |
| Boat shakes at low frame rate | Push too strong for the time step | Smaller steps, more damping |
| Water inside the boat | Surface drawn through the hull | Mask out the water inside |
| Loops on the crests | Steepness sum above 1 | Lower it |
| Pattern visible from above | Few waves, one texture size | More directions, second size |
| Toy sea | Waves too quick for their size | Use the table |

## Measure
Gap between hull and water in cm at the four points over a minute. Same film from beach, boat and above. Frame time with the sea filling the screen.
