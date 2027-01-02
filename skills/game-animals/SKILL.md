---
name: game-animals
description: Use when rigging or animating an animal or other four-legged creature for Unreal Engine - skeleton, joint placement, muscles, walk, trot and gallop, paws or hooves sliding, stride timing, stiff backs, or joints that snap between frames.
---

# Animals that move like animals

**Building or repairing? Read `details.md` in this folder too:** values to start from, recipes, common faults with their causes, and how to measure.

New feature? Read `game-design-guide` first. How an animal senses, hunts and flees: `game-creature-ai`. People: `game-movement`.

Work in this order: study, skeleton, movement, muscles, polish. Muscles on a wrong skeleton only hide the mistake.

## Study first
Find footage of the real animal, from the side, whole body in the picture, at the gait you need. Go through one full stride and write down:
- How long the stride takes and how far the body travels. Speed = stride length / stride time.
- When each foot lands and leaves the ground.
- The smallest and largest angle of each big joint.

Measure several strides, because single ones differ. Use numbers from the same kind of animal at the same gait: a trot does not tell you about a gallop. If you were given numbers without a source, check them against the footage.

## Skeleton
| Step | Goal | Check |
|---|---|---|
| Bones inside the outline | Every large bone from head to tail lies where it would in the living animal | side, front and top view |
| Joints on the bones | Each rig joint sits at the real turning point. Start with hips and shoulder blades | distance in cm |
| Right names for the joints | The backward joint of a hind leg is the ankle (hock), not the knee. The knee sits high, near the belly | compare with an anatomy drawing |
| Free shoulder blades | They slide over the ribs and add to the length of the step. No collarbone holds them as in people | shoulder moves in the walk |
| Joint limits | No joint goes further than the footage shows | graph against the limits |

## Movement
| Part | What it does |
|---|---|
| Feet | Stay where they land until they push off. Toes leave last |
| Order of the feet | Walk: one after the other. Trot: diagonal pairs. Gallop: hind and front feet in quick groups, with a moment in the air |
| Spine | Bends and stretches in a gallop, stays much calmer in a trot |
| Hips and chest | Work against each other, not as one block |
| Head | Steadier than the body |
| Tail | Follows the hips, a little late |
| Chest | Breathes, faster after a run |

Shift the timing of the joints slightly along each chain. If all of them start on the same frame, the animal looks like a machine.

## Muscles
| Step | Goal | Where to start in Unreal |
|---|---|---|
| Plan | Know which muscle moves which bone in each part of the stride | drawing over the skeleton |
| Bulge and stretch | Thicker when working, longer and thinner when stretched | corrective shapes driven by the joint angle. ML Deformer for main creatures |
| Sliding skin | Skin moves over shoulder and thigh | extra bones that follow the muscle late |
| Test view | See what works when | colour the active muscles |

## Polish
- **Snaps:** draw the rotation of every joint over one stride. Look for the largest jump in turning speed from one frame to the next, repair that joint, then measure again. Include the step from the last frame to the first.
- **Real or wrong:** a foot hitting the ground is a real sharp change. Do not smooth it away.
- **Sliding:** measure how far each planted foot moves in cm, at every speed the game uses.
- **Timing:** if the poses are right but it still looks rushed, compare the stride time with the footage before changing any pose.
- **Between gaits:** blend clips at matching foot contacts, with sync markers.

## Rules
- Test from the player's camera at game speed, not only in slow motion.
- Fur hides small muscles. Spend the time on shoulder, thigh and back.
- Animals far away need only right timing and feet that stay put.
