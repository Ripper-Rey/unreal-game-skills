# Planes in detail

## Turning in the air
Keep one `FQuat` as the truth. Add small turns in the plane's own space:
```cpp
// Roll, pitch and yaw rates in degrees per second, around the plane's own axes.
// Positive roll and pitch turn around -X and -Y in Unreal.
const FVector Turn = FMath::DegreesToRadians(FVector(-RollRate, -PitchRate, YawRate)) * Dt;
Attitude = (Attitude * FQuat::MakeFromRotationVector(Turn)).GetNormalized();
SetActorRotation(Attitude);
```
Blend two attitudes with `FQuat::Slerp`. Never read pitch, roll and yaw back, change one and write them again: near straight up or down they jump.

## Springs for camera and sway
A hand-written spring (speed += stiffness x distance x time) explodes in long frames, for example while loading or in fast-forward. Use one that stays calm in long frames: `FMath::SpringDamper` or `FMath::CriticallyDampedSmoothing`. They are exact only while the frame is shorter than half the smoothing time, so split long frames into steps if results must be equal. Test it with frames of 0.2 s and 0.5 s: the angle must stay inside a fixed limit.

## How a plane behaves
| Moment | What passengers feel and see |
|---|---|
| Start of takeoff | Pushed into the seat, rumble, rattling bins |
| Nose lifts | Floor tilts, rumble goes on for some seconds and stops when the main wheels leave the ground |
| Turn | Horizon tilts up to about 25 to 30 degrees, drink stays level in the glass |
| Light turbulence | Small quick knocks, hanging things swing |
| Strong turbulence | Sudden drops, people rise against the belt, things fly |
| Descent | Nose slightly down, engines quieter, ears |

Loose things tell the story of the movement: cups, belts, curtains, masks. Move them from the same value as the cabin, each with a little delay.

## Cabin scene without a flying plane
Leave the cabin still and move the world outside, the light and the camera. It is simpler for physics, people and navigation. Turn the sun direction, clouds and ground around the cabin. Shake in three layers: slow sway, medium knocks, quick fine shaking. Keep each layer separate so you can take one out.

Light through the windows must sweep through the cabin when the plane turns. That sells the turn more than the window view.

## Outside effects
- **Wingtip ribbons:** opacity = damp air x load. Start thin at the tip, widen, twist, fade after 1 to 3 s.
- **Mist over the wing:** appears for a fraction of a second when the plane pulls up in damp air.
- **Failing engine:** change of sound, uneven light, sparks, dark smoke, then flame. Show it in this order.
- **Clouds from inside:** the view turns white, then shapes rush by. Passing small pieces near the window give the speed.

## Towns from above
Build once from tiles, save, and never run the generator in play. Order: water and hills, main roads, blocks, side streets, houses. Lights at night: warm streets, white cars in one direction and red in the other, dark parks. Regular spacing along roads, irregular in houses.

**Interior mapping:** find where the line of sight meets the walls of an imaginary box behind the glass, take the room picture from there. Vary room, blinds and light per window with a random number. About a third of the windows lit at night.

## Faults
| You see | Cause | Repair |
|---|---|---|
| View spins wildly once | Spring exploded, or angles read back | Stable spring, quaternions |
| Flight feels like standing still | Nothing passes by | Near clouds, rain on glass, moving light |
| Shake makes people ill | Slow large roll of the camera | Move the cabin more and the camera less, offer a setting |
| People slide in their seats | They are not attached to the moving part | Attach or move the outside instead |

## Measure
Largest turn per frame over the whole scene. The same scene at 20, 60 and 120 frames per second must end in the same attitude. View from every window seat the player can reach.
