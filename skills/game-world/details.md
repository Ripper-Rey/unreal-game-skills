# World in detail

## Building order for an outdoor place
Large shape, way through it, light, ground, big rocks and trees, middle plants, small plants, loose things, animals, sound. Look from the player's height after every step. Small plants cannot rescue a dull large shape.

## Ground and plants
**Three sizes.** Every natural view needs something large, something middle and something small. Most weak scenes lack the middle: bushes, roots, knee-high stones.

**Plants in groups.** Distance rules alone give an even carpet. Combine:
1. a slow noise that says where a kind grows at all,
2. the smallest distance per kind,
3. rules for slope, height and distance to water,
4. young and dead ones near old ones.

**Nothing floats.** On a slope, a trunk needs to go into the ground by at least its radius x the slope (rise / run). Check every root and stone with a downward trace at several points around the base and list the gaps.

**Erosion.** Water makes hills believable: gullies join downhill, ridges are sharper than valleys, loose stuff collects at the foot of a cliff. If gullies cross or run uphill, it reads as noise.

**Layers.** Rock where it is steep, loose stones just below, grass where it is flat, sand or mud near water. Mix at the border by comparing the heights of both textures, so grass fills the cracks first.

**Triplanar** costs three times the texture reads. Use it on cliffs only, and switch to normal mapping where the slope is gentle.

**Parallax** breaks at the outline of an object. Keep it on flat ground near the player and fade it out with distance.

## Wind
One direction and one strength for plants, smoke, rain, cloth and sound. Trunk moves slowly and little, branches faster, leaves fastest. Plants moved by world position offset redraw their shadows: fade the wind out with distance, and for small plants try the shadow cache setting `Rigid`, which skips the redraw for material movement.

## Water in a river
Flow map: red and green hold the direction. Sample the texture twice, half a cycle apart, and blend so that each one is invisible when it jumps back. One cycle of 1 to 3 s. Faster water gets narrower shapes and more foam. Water speeds up where the bed is narrow and slows in pools and on the inside of bends, and is fastest along the outside.

## Sky and air
- Sun colour comes from its height, so move the sun instead of painting the light orange.
- Far hills should be lighter and bluer than near ones. If they are darker, add air before adding detail.
- Sunbeams need something dark behind and something that blocks part of the light. On an empty field nobody sees them.
- Volumetric fog cost depends on its grid. `r.VolumetricFog.GridPixelSize` larger means cheaper and blurrier.

## Flocks
For each bird: keep apart from close ones, fly in the same direction as neighbours, stay near the middle of them, avoid obstacles, and have a place to go. Limit the turning speed, or they look like insects. Six to eight neighbours are enough. Birds that burst up do not start together: spread the start over 0.2 to 0.6 s, nearest to the noise first.

## Faults
| You see | Usual cause | Repair |
|---|---|---|
| World looks like a model railway | No air, wrong size of details | Haze, compare with a person for size |
| Texture repeats | One tile size | Second, much larger colour change; turn and mirror pieces |
| Jungle looks like a garden | Even spacing, all plants upright | Groups, leaning trees, dead wood |
| Jungle is flat and bright | Light reaches the floor everywhere | Close the roof, leave a few openings |
| Trees pop | Too few steps, all switch at one distance | More steps, dithered change |
| Waterfall looks like a curtain | One layer at one speed | Several layers that speed up as they fall, mist at the foot |

## Measure
Frame time at the worst view, not the first one. Height of every root over the ground. Smallest distance per plant kind. A picture from the same spot in the morning, at noon and in the evening.
