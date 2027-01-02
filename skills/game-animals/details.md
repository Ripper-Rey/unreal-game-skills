# Animals in detail

## Speed, stride and size
- Speed = stride length x strides per second. Large animals take fewer, longer strides.
- For mammals from mouse to horse, strides per second at the change from trot to gallop follow about 4.2 x mass^-0.15, mass in kg (Heglund and Taylor 1988). 50 kg: about 2.3 per second. 500 kg: about 1.7. Outside the measured weights it is only a guess.
- Compare animals of different size with speed² / (9.81 x hip height), speed in m/s and height in m. Around 0.5 a walk turns into a trot; around 2 to 3 a trot turns into a gallop.

If a huge animal patters, it looks small. Make the steps longer before you slow the clip down, and change the speed in the game only if the design allows it.

## Feet on the ground
| Gait | Order | Share of the stride each foot is down |
|---|---|---|
| Walk | left hind, left front, right hind, right front | about 60 to 70 % |
| Trot | left hind with right front, then the other pair | about 40 to 50 % |
| Gallop | two hind feet, two front feet, close together | about 20 to 30 % |

Write one row per foot and one column per frame, and fill in where it is down. Build the clip from this chart. Most wrong gaits are wrong here already.

## Heavy or light
| Heavy | Light |
|---|---|
| Little time in the air | Long time in the air |
| Body sinks after each front foot | Body floats |
| Head moves against the front legs | Head quiet |
| Needs several steps to stop or turn | Stops in one |
| Skin and belly follow late | Hardly visible |

## Joints
- The front leg begins at the shoulder blade, which slides and turns over the ribs. If it is fixed, steps are short and stiff.
- Seen from the side, a hind leg is a Z: knee forwards near the belly, ankle backwards.
- Animals on toes (dogs, cats) and on hooves (pigs, horses) stand on different bones. Look this up for your animal.
- No leg goes fully straight while it carries weight.
- Moving a joint later breaks skin weights, clips, collision and everything tuned on top. Move it early, as a new skeleton beside the old one, and compare the outlines.

## Muscles without extra plugins
1. Pick 6 to 8 places: neck, shoulder, upper arm, chest, buttock, thigh, calf, belly.
2. Make a shape for short and one for stretched at each.
3. Drive it with the joint angle, a few frames early for the working muscle, late for loose skin.
4. Switch it off beyond about 10 m.
Keep the volume: thicker means shorter.

## Loops of everyday life
An animal that only runs is a machine. Give it: looking up, sniffing, ear turning, scratching, shaking, lying down. Short ones on top of idle, at random times, never two the same in a row.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Hooves slide | Clip speed unlike game speed | Measure clip speed, playback 0.85 to 1.15, otherwise new clip |
| Rocking horse | Front and back move as one board | Shift hips and chest in time, bend the spine |
| Snap once per stride | First and last frame differ | Match pose and turning speed at the loop |
| Snap at a change of gait | Blend at the wrong foot | Sync markers |
| Legs cross | Hip or shoulder too narrow | Joint places, then clip |
| Looks like a person in a costume | Hind leg bends at the wrong joint | Knee and ankle as above |

## Measure
Table for each joint: smallest and largest angle in the footage and in the clip. Worst change of turning speed per joint, before and after. Slip of each foot. Film beside the real animal at the same size and stride.
