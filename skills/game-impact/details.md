# Heavy blows in detail

## A blow on a time line (60 frames per second)
| Frames | What happens |
|---|---|
| -30 to -10 | Threat: weight goes back, breath, sound rises. The player can react here |
| -10 to -1 | Strike: fast, few poses, wide motion blur |
| 0 | Contact: weapon touches, sound, sparks or dust by material |
| 0 to 3 (up to 10) | Both bodies almost still, tiny shake of the one who is hit |
| after | Body gives way in the direction of the blow, camera shakes once and settles in 0.2 to 0.4 s |
| +10 to +40 | Follow-through and recovery, in which the attacker can be hit |

The pause comes after contact, never before.

## Strength as one number
Give every blow a strength from 0 to 1 and take everything from it: frames of hit stop, shake, sound, dust, push. Then a light hit can never shake more than a heavy one by accident.
```
hit stop = strength < 0.4 ? 0 : round(lerp(2, 10, strength²)) frames
shake    = strength²
push     = lerp(50, 600, strength) cm/s
```
Squaring keeps small hits small. Start values only.

## Hit stop in code
Slow only the two bodies, and count in real time. Timers and delays follow the speed of the world, and the frame time in the Tick of a slowed actor follows its own, so either can last far too long. Simulated physics and effects on the body may run on; look at them.
```cpp
// In one component that owns hit stop for the whole fight.
void UHitStop::Begin(AActor* A, AActor* B, float Seconds)
{
    End();                                   // never stack two
    First = A; Second = B;
    if (First.IsValid())  First->CustomTimeDilation = 0.05f;
    if (Second.IsValid()) Second->CustomTimeDilation = 0.05f;
    EndsAt = GetWorld()->GetRealTimeSeconds() + Seconds;
}
// In Tick: if (GetWorld()->GetRealTimeSeconds() >= EndsAt) End();  End() sets both back to 1.
```
Put this component on something that outlives the fight, such as the player controller. If its owner is deleted in the pause, nobody sets the speed back. `First` and `Second` are weak pointers, because an enemy can die in the pause. Put both back to 1 also on death, skip, pause menu and level change. Do not change what something else set: if the world is already in slow motion, leave hit stop out.

## Contact
- Measure the gap between the two surfaces at the contact frame. Aim for 0 to 2 cm inside the cloth.
- Move the one who is hit by a few cm into place during the strike; the eye follows the weapon.
- Trace along the whole path of the weapon since the last frame, not only at its present place. Fast weapons jump past people otherwise.
- One hit per target and swing.

## What the material answers
| Hit | See | Hear |
|---|---|---|
| Metal on metal or stone | Few bright sparks | Ring, short scrape |
| On wood | Splinters, dust | Dull crack |
| On earth | Dirt, leaves, a mark | Thud |
| On a body | Dust from cloth, body folds round the blow | Low thud and breath |

## Breaking
Break beforehand, swap at contact, hide the swap behind dust. Long pieces for wood, wedges for stone, bent sheets for metal. Large pieces stay, small ones sleep and disappear out of view after some seconds. No piece may block the way: give debris no collision with the player.

## Characters from drawings
- Draw all views at the same height with lines through eyes, chin, shoulder, hip, knee.
- Arms about 30 to 45 degrees down from level: shoulders deform better than in a T pose.
- Loops of edges around eyes, mouth, shoulder, elbow, hip and knee.
- Test poses before any detail: arms up, squat, sit, head turned.
- Keep the face a person already accepted. Changing it later loses trust.

## Faults
| You feel | Cause | Repair |
|---|---|---|
| Hit has no weight | No threat, or sound comes late | Longer threat, sound on the contact frame |
| Game feels laggy | Hit stop on every small hit | Only from medium strength on |
| Hit stop never ends | Counted in slowed time | Real time |
| Shake makes ill | Turning shake, too long | Short, mostly position, setting to reduce it |
| Hit looks like a miss | Contact is between two frames | Trace along the path, adjust the clip |

## Measure
Frame of contact, first frame of sound, gap in cm, length of the pause in real seconds. Film at quarter speed with and without effects: it has to read without them.
