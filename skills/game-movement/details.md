# Character movement in detail

## Order of work
1. Get the speed of the clip and the speed of the capsule to match.
2. Plant the feet.
3. Fix broken joints.
4. Blend between moves.
5. Add lean, follow-through and look-at.
6. Put hands and feet on the world (warping, IK).
7. Physics on top.

Going back to an earlier step means checking every later one again.

## Numbers to start from
| What | Value | How it is worked out |
|---|---|---|
| Jump height | v x v / (2 x g) | 420 cm/s with 980 cm/s² gives 90 cm |
| Time in the air | 2 x v / g | same jump: 0.86 s |
| Playback rate | capsule speed / clip speed | keep between 0.85 and 1.15, beyond that change the stride or make a new clip |
| Foot slip | movement of a planted foot in the world | under 2 cm is hard to see, over 5 cm is obvious |
| Blend between moves | 0.1 to 0.25 s | shorter for attacks, longer for idle |
| Anticipation the player waits for | under about 0.1 s | the jump must leave the ground soon after the press |

To get a chosen height h and time to the top t: gravity = 2h / t², start speed = 2h / t. Set `GravityScale` and `JumpZVelocity` from that instead of guessing.

## Recipes
**Stride warping** (`AnimationWarping` plugin). In the 5.9 source the node has a manual and a graph mode. Graph mode works out the stride scale from speed / root motion speed, and by default switches itself off when the clip has no root motion. So: clips with root motion, or manual mode with your own scale. It needs the pelvis, the IK foot root, and for each leg the IK foot, foot and thigh bones. If one is missing it does nothing. Clamp the scale, for example 0.7 to 1.4.

**Foot placement.** The Foot Placement node locks the foot with the help of a speed curve per foot. If a foot never locks, look at that curve first. It also lowers the pelvis; its default limit is 50 cm.

**Two layers on the feet.** If both an animation node and your own code set the feet on the ground, both lower the hips and the person crouches on every stone. Let one layer own the hips, or subtract what the other has already done.

**Motion warping.** The montage needs root motion and a Motion Warping notify state over the part that may stretch. Name the target there, then:
```cpp
// Before playing the montage. The name must match the notify state.
MotionWarping->AddOrUpdateWarpTargetFromLocationAndRotation(TEXT("Ledge"), HandPoint, FacingWall);
```
Stretch only the part in the air or the reach, never a planted foot. Keep the longest move per frame in a test, so a far target cannot fling the body.

**Hang time.** Lower `GravityScale` while the vertical speed is near zero, and set it back as soon as the person falls faster or lands. `bNotifyApex` is cleared after each jump, so set it again when falling starts.

**Active ragdoll.** Put `UPhysicalAnimationComponent` on the character, apply the settings below the spine, simulate below the spine, then bring the blend weight back to 0 over 0.3 to 0.8 s. The function for overall strength is really spelled `SetStrengthMultiplyer`. Keep the pelvis and legs on the animation unless the person is meant to fall.

**No snap.** Inertialization needs its node after the blend that asks for it. Without the node the request does nothing useful. Dead Blending is the other node for the same job and copes better with very different poses.

## Feet slide and the body squats: repair
1. **Clip speed.** With root motion: distance of the root / length of the clip. Without: how fast the planted foot moves backwards under the hips. Write it beside each clip.
2. **Set the blend space** to those speeds.
3. **Small differences:** change the stride first (0.8 to 1.2), then let the playback rate (0.85 to 1.15) take what is left. Both multiply: real speed = clip speed x stride x rate. Anything beyond that needs another clip.
4. **Find a second foot layer.** Log the height of the hips on flat ground and on a stone. Switch each foot node and each of your own foot functions off, one at a time. If one of them alone already keeps the feet on the ground, the other is the second layer.
5. **Limit the hips.** For walking on stones 15 to 25 cm down is enough. Lower them in 0.1 to 0.2 s, not at once.
6. **Ignore small stones.** Give them no answer to the foot trace, or use a wider sweep (radius 5 to 10 cm), so the foot rests on the top.
7. Measure slip and hip height again, on flat ground, on a slope and on stones.

## Joints
Measure like a doctor: bend, turn and spread of each joint. The engine's three angles hide the fault. Usual ranges of a healthy adult, in degrees:

| Joint | Range |
|---|---|
| Elbow | bends 0 to about 145, does not fold backwards |
| Knee | bends 0 to about 135, does not fold backwards |
| Hip | forward about 120, back about 20 to 30 |
| Forearm turn | about 80 each way |
| Wrist | about 70 to 80 each way, sideways far less |
| Ankle | toes up about 20, toes down about 50 |
| Head turn | about 80 each side, shared by several neck bones |

- Repair from the hips outward: hips, chest, where the elbow points, forearm, hand. The hand's place moves last and only a little.
- An arm aimed by code needs its hinge turned as well. Pointing the upper arm at the elbow is not enough; the upper arm must turn until the forearm folds the right way. This is the usual cause of a broken elbow.
- A joint limit takes reach away. Give it back with hips and back, then test climbing and grips again.
- If you change the feet in a clip, change the IK helper bones (`ik_foot_l`, `ik_foot_r`) too. Otherwise the clip looks right alone and wrong in play.
- Clean clips can still break in play, because later layers turn the joints. Measure both.
- Do not forget thumbs and fingers in the check.

## Faults
| You see | Usual cause | Repair |
|---|---|---|
| Feet slide at all speeds | Clip speed is wrong | Measure the clip speed, set the blend space from it |
| Feet slide only while turning | Body turns faster than the feet step | Orientation warping, slower turn or turn clips |
| Body sinks or crouches on stones | Two foot layers | One owner for the hips |
| Pop at the start of a move | No blend, or Inertialization node missing | Add the node, check blend time |
| Knees lock straight | Stride or IK longer than the leg | Lower the hips or shorten the step |
| Hand misses by the same amount each time | Wrong offset between wrist and palm | Measure to the palm, not the wrist bone |
| Limp disappears in the run | Upper layer covers it | Put the limp on top or make a limping run |

## Measure
- Slip: world position of the planted foot, first to last frame of contact.
- Snap: largest move of any bone from one frame to the next, at 60 per second.
- Order of a blow: time of top speed for foot, hip, shoulder, hand.
- Test at 30, 60 and 120 frames per second. Springs and blends often fail only at one of them.
