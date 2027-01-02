# Fight scenes in detail

## Write the fight before you build it
One line per exchange: **who wants what | who is in danger | what changes | what it costs**. If nothing changes between two lines, delete one. Three to five exchanges are plenty for a scene.

A good fight also shows character: the careful one waits, the angry one overreaches, the tired one breathes.

## Tempo
Measured in several film fights: half of the shots at the peak are shorter than 0.6 to 1.5 s, but the peak lasts only about 8 s. Before and after come shots of 4 s and more, and at the end often one calm shot of 5 to 20 s on a face or hand. The long ones make the short ones hurt.

Pattern: hold, small sign (hand, foot, eye), burst, one clear hit, stillness.

## Space
- Show where both stand before the first hit.
- Stay on one side of the line between them. Crossing it swaps left and right.
- Cut while something moves, and begin the next shot with the same movement.
- Side view hides the gap between fist and face least. From behind a shoulder you can hide a near miss.

## Time tricks: one owner
Let one object own time. It knows three states: normal, hit stop (two bodies), ramp (whole world). Never two at once.

| Trick | Values to start with |
|---|---|
| Hit stop | 3 frames (0.05 s), heavy up to 10 |
| Ramp in | 0.1 to 0.2 s, smooth |
| Slowest | 0.3 |
| Ramp out | 0.2 to 0.3 s, smooth |
| Pause between ramps | 10 s or more |
| Orbit | 0.8 to 1.2 s, 40 to 70 degrees, one direction |

```cpp
// Called every frame. Elapsed starts at 0. Real seconds, but it waits while the game is paused.
if (!GetWorld()->IsPaused()) Elapsed += GetWorld()->DeltaRealTimeSeconds;
const float E = Elapsed;
float Speed = 1.f;
if (E < In)                    Speed = FMath::Lerp(1.f, Slowest, FMath::SmoothStep(0.f, 1.f, E / In));
else if (E < In + Hold)        Speed = Slowest;
else if (E < In + Hold + Out)  Speed = FMath::Lerp(Slowest, 1.f, FMath::SmoothStep(0.f, 1.f, (E - In - Hold) / Out));
else                           bRamping = false;
UGameplayStatics::SetGlobalTimeDilation(this, Speed);
```

## The game stays in slow motion
There are **three separate speeds**, and they multiply:

| Speed | Set by |
|---|---|
| `TimeDilation` in the world settings | `SetGlobalTimeDilation` |
| `CinematicTimeDilation` in the world settings | the time dilation track of Sequencer |
| `CustomTimeDilation` of each actor | hit stop, your own code |

Setting only the first to 1 does not repair a cutscene that used the track. Find the guilty one first: write all three to the log, for both fighters too. Then use one reset for everything:
```cpp
void ResetTime(UWorld* World, const TArray<AActor*>& SlowedActors)
{
    UGameplayStatics::SetGlobalTimeDilation(World, 1.f);
    World->GetWorldSettings()->SetCinematicTimeDilation(1.f);
    for (AActor* A : SlowedActors) { if (IsValid(A)) A->CustomTimeDilation = 1.f; }
}
```
- First end the ramp and the sequence, then reset. Otherwise a ramp that is still running slows the world again in the next frame.
- Let the time section in Sequencer restore its state when it ends, and check that skipping really ends it.
- Call the reset at the end, on skip, death, main menu and after loading. Put sound pitch back as well.
- One test for each of these: after one real second all three speeds are 1.

What else slows down: particles, cloth and physics follow the world. Sound does not by itself; lower pitch of impacts and wind only, never voices or music. The smallest allowed value for the whole world is set in the project (0.0001 by default), so a true stop needs a pause or a held pose.

**Orbit.** Choose the centre between the two bodies at chest height. Check the whole path beforehand with a sweep; if it is blocked, take the other direction or leave it out. Give control back with the camera behind the player.

**Player windows.** Time to dodge or press counts in real seconds and stands still in the pause menu (same code as the ramp). Otherwise slow motion makes the game harder or easier by accident.

## Afterimage
Take a pose copy every 3 to 5 frames during the fast part, at most 4 to 6 copies, fade each in 0.1 to 0.2 s. `UPoseableMeshComponent` can copy a pose from the running mesh. Cheaper: a ribbon along the blade. In a realistic story leave copies out and use motion blur and dust.

## Recorded motion
1. Same rest pose on source and target, otherwise arms are turned.
2. Match leg length, not height; feet decide.
3. Keep the speed and hang time of the original. Do not stretch a jump in height only.
4. Clean the feet, then hands, then head.
5. Write down source and terms of use for every clip.

## Two people touching
Build both clips around one shared point in the world. When either clip changes, measure the grip again. Test with the smallest and the largest body that can play it.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Fight is confusing | No clear places, line crossed | Wide shot first, stay on one side |
| Slow motion looks cheap | Used for normal hits | Only for a decision or a near miss |
| Jump when slow motion begins | No ramp | 0.1 s ramp |
| World stays slow after skipping | No clean-up | One owner that resets |
| Fighters wait for each other | Attacks in turns | Overlap the next start with the last recovery |

## Measure
List of all shots with length. Curve of time over the scene. Gap at each contact. Show the grey version without sound: can somebody say who is winning?
