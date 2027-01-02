---
name: game-camera
description: Use when building or repairing a camera in Unreal Engine - third person follow, shoulder view, lock-on, cabin or vehicle camera, cutscene camera, blends, focus, field of view, jitter, spinning, clipping through walls or heads, motion sickness.
---

# Cameras that work

New feature? Read `game-design-guide` first. What to show and for how long: `game-directing`. Shake by strength: `game-impact`.

## One owner per frame
Most camera faults come from two systems writing at once. Keep one place that decides: play camera, cutscene or menu. Others hand in wishes. Build the picture in this order every frame:

1. Where is the target (smoothed)?
2. Where does the camera want to be?
3. What is in the way?
4. Look direction and field of view
5. Small additions: sway, shake. They are added last and never saved back into the position.

## Third person: values to start from
| Setting | Value |
|---|---|
| Distance | 250 to 400 cm, closer indoors |
| Height | shoulder to head |
| Sideways | 30 to 60 cm |
| Field of view | 70 to 90 degrees across, story scenes 35 to 60 |
| Look up and down | about -70 to +60 degrees |
| Look ahead | 50 to 150 cm in the direction of movement, eased in over 0.2 to 0.4 s, or it whips at each turn |
| Quiet zone | the person may move a little in the picture before the camera follows |
| Follow smoothing | 0.05 to 0.15 s sideways, slower up and down |
| Blend to a cutscene | 0.5 to 1.5 s, or a clean cut |

`USpringArmComponent` gives distance, collision (`bDoCollisionTest`, `ProbeSize`) and lag. Leave `bUseCameraLagSubstepping` on (it is by default), so changing frame rates do not change the follow. Limit the distance with `CameraLagMaxDistance`.

## Smoothing that is the same at every frame rate
```cpp
// Wrong: moves faster at 120 frames per second than at 30.
Pos = FMath::Lerp(Pos, Target, 0.1f);

// Right: Speed is about 5 to 15. Larger is stiffer.
Pos = FMath::Lerp(Pos, Target, 1.f - FMath::Exp(-Speed * Dt));
```
For a soft start and stop use `FMath::CriticallyDampedSmoothing` with a saved velocity. It stays calm in long frames but is exact only while the frame is shorter than half the smoothing time. Do not build springs by hand: they explode in long frames.

Turning:
```cpp
// One angle: always the short way round, so 359 to 1 is 2 degrees and not 358.
Yaw += FMath::FindDeltaAngleDegrees(Yaw, TargetYaw) * (1.f - FMath::Exp(-Speed * Dt));

// A whole direction:
Rot = FQuat::Slerp(Rot, TargetRot, 1.f - FMath::Exp(-Speed * Dt));
```
## The view spins when the game hitches
1. Make it happen: console `CauseHitches 1` stops the game for 200 ms every second; `CauseHitchesHitchMS 500` makes it longer.
2. Mouse movement is already a distance. Do **not** multiply it by the frame time. A stick is a speed, so multiply that one.
3. Replace hand-made springs and single-angle blends with the code above.
4. Limit the time step of the camera only, for example `FMath::Min(Dt, 0.05f)`.
5. Limit looking up and down to less than 90 degrees.
6. Log the largest turn in one frame, before and after.

## Walls and people
- Sweep from the head to the wished camera place. Come closer at once, go back slowly (0.3 to 0.6 s), otherwise it pumps behind every post. The spring arm of the engine jumps both ways; the slow way back needs your own version:
```cpp
// Subclass of USpringArmComponent. Length is a float member that starts at -1.
FVector UMyArm::BlendLocations(const FVector& Desired, const FVector& Hit, bool bHit, float Dt)
{
    const FVector Origin = GetComponentLocation() + TargetOffset;
    const float Wanted = FVector::Dist(Origin, bHit ? Hit : Desired);
    Length = (Length < 0.f || Wanted < Length) ? Wanted : FMath::FInterpTo(Length, Wanted, Dt, 5.f);
    return Origin + (Desired - Origin).GetSafeNormal() * Length;
}
```
- Ignore thin things such as leaves and ropes; fade them instead.
- Keep away from heads, above all from hair made of strands: 90 cm is a safe start. Hide the player's head when the camera is nearer.
- Check both ends and the middle of a blend. A straight blend can go through a wall or a person.

## Cuts
- On a cut, tell the engine: `SetGameCameraCutThisFrame()` on the camera manager. Otherwise motion blur and frame history smear the old picture over the new one.
- Reset every smoothing value on a cut, or the camera flies in. The same after a teleport, a respawn and loading.
- Load what the new view needs before you cut.

## Focus
Focus on the near eye, not on the middle of the body. Measure the distance every frame. In play keep background blur weak. In a close shot start with a field of view of 25 to 40 and only as much blur as the ears need to go soft.

## Comfort
- Setting for less camera movement: no shake, no push-in, no roll, no head bob.
- Setting for field of view and for inverted look.
- Never turn the view for the player while they hold the stick.
- Roll is the quickest way to make people ill. Keep it under about 3 degrees in play.
- Move the world around the camera (light, hanging things) before you move the camera itself.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Person trembles while the world is smooth | Camera and person update at different moments | Update the camera after movement; same smoothing for both |
| World trembles | Target is a bone with animation | Follow the capsule plus a fixed height |
| Camera spins | Spring exploded or angles passed 90 degrees up | See "The view spins" above |
| Pumping near walls | In and out at the same speed | In fast, out slow |
| Smear after a cut | Engine does not know about the cut | See Cuts |
| Camera falls behind in fast-forward | Lag without limit | Limit distance and time step |
| View jumps at the end of a scene | Play camera kept its old direction | Set its direction before blending back |

## Check
- Run the scene at 20, 60 and 120 frames per second and compare the path.
- Log distance to the nearest wall and head; smallest value over the scene.
- Largest turn in one frame, except on cuts.
- Play with a controller and a mouse. They show different faults.
