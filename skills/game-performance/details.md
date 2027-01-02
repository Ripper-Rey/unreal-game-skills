# Speed in detail

## First: which part is slow
| `stat unit` | Meaning | Look at |
|---|---|---|
| Frame is close to Game | Game thread | `stat game`, Tick functions, animation, physics, spawning |
| Frame is close to Draw | Render thread | number of draw calls and components, `stat scenerendering` |
| Frame is close to GPU | Graphics card | `stat gpu`, `ProfileGPU`, screen size test |
| None is close, and Frame sticks at 16.6 or 33.3 | Frame limit | `r.VSync 0`, `t.MaxFPS 0` |

Screen size test: set `r.ScreenPercentage 50`. If the card's time falls a lot, the cost is in pixels: materials, lights, fog, see-through layers. If it hardly changes, it is in geometry, shadows or hair.

## Measure so the number can be trusted
1. Same place, same camera path, same moment of the day, packaged or standalone game rather than the editor window.
2. Warm up once. The first run includes compiling and loading.
3. At least three runs before and three after. Switch off the frame limit for measuring, since 4 ms and 15 ms both show 60, and check once more with it. If two identical runs differ by 0.5 ms, a gain of 0.3 ms is not proven.
4. Write down the middle value, the slowest 5 %, and how many frames missed the limit. An average hides stutter.
5. Note the power mode, temperature, driver and overclock. Only compare runs with the same ones.
6. Close programs that hold graphics memory. A scene that is suddenly slower everywhere by the same amount is often the computer, not the game.
7. Switch one thing off, measure, switch it on again, measure. Only that proves a cause.

## Where the time usually goes
**Shadows.** Virtual shadow maps keep finished pages while nothing moves. Expensive: a sun that turns every frame, plants moved by material, many lights with overlapping range. Per component there is `ShadowCacheInvalidationBehavior`: `Auto`, `Always`, `Rigid` (ignore material movement) and `Static` (also ignore transform changes). `Static` on something that does move gives wrong shadows. `r.Shadow.Virtual.SMRT.RayCountDirectional` (set by the shadow quality level, more rays in higher levels) trades softness for time.

**See-through layers.** Cost = screen area x layers. Ten large smoke pictures are worse than a thousand small sparks.

**Hair made of strands.** Drawing and movement are separate costs; measure them apart with `r.HairStrands.Simulation 0`. Fewer guide hairs are safer than fewer points per guide hair, because fewer points also change stiffness and resting shape. Do not toggle strand hair with `SetHiddenInGame`: it was measured to be rebuilt and to cost more afterwards. For hair in front of the lens use the player controller's `HiddenPrimitiveComponents`. Strand hair filling the screen is the worst case of all, so keep the camera away from heads.

**Characters.** Let far ones update less often (`bEnableUpdateRateOptimizations`) and pick a `VisibilityBasedAnimTickOption` that skips bones of unseen ones. Check that nobody needed for the story freezes off screen.

**Textures.** Memory over the pool gives blurry surfaces and stutter. Find the largest first. Common waste: 4K for small parts, skin hidden under clothes, masks saved as colour.

**Stutter.** First use of an effect or material: let pipeline states prepare early (PSO precaching) and show the effect once behind a loading screen. Loading on the game thread: load ahead and asynchronously. Regular small stutter: clean-up of many deleted objects, so reuse them.

## Reuse instead of create
- Particles: spawn with pooling (`ENCPoolMethod::AutoRelease` for one-shots).
- Projectiles, debris, decals: fixed number, oldest goes first.
- When something goes back into the pool, reset speed, timers, damage state, attachments and sound.

## Forest or jungle too slow: try in this order
Measure after each step and keep only what helps. Where a console setting is named, type it while the game runs.

1. **Resolution.** `r.ScreenPercentage 67` with TSR (`r.AntiAliasingMethod 4`). Often the largest gain on a laptop. Check thin leaves and hair in motion.
2. **Wind.** Plants that move by material redraw shadows. Set `WorldPositionOffsetDisableDistance` on the foliage type, for example 3000 cm, and try `Rigid` for its shadow cache.
3. **Distance.** `CullDistance` per plant: small grass 30 to 50 m, bushes 80 to 150 m. Test quickly with `foliage.CullDistanceScale 0.5` and `grass.CullDistanceScale 0.5`.
4. **Amount.** `foliage.DensityScale` and `grass.densityScale`, for example 0.6. They act when plants are created, so reload the level. Fill with a better ground texture.
5. **Leaf cards.** Large see-through cards with little leaf on them draw the same pixel many times. Cut them closer to the leaf.
6. **Shadow detail.** `r.Shadow.Virtual.ResolutionLodBiasDirectional` a little higher means coarser sun shadows.
7. **Fog.** `r.VolumetricFog 0` shows what it costs. If much: shorter distance or coarser grid.
8. **Indirect light and reflections.** Compare quality levels with `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality`.

**Laptop first checks:** plugged in, highest power mode, the strong graphics card is really the one in use (the log names it at start), no frame limit, and the speed after ten minutes, not in the first one.

Example for an outdoor view, 16.6 ms in all: geometry 3.5, shadows 3, light and reflections 4, materials 2, fog and sky 1, effects 0.5, picture finish and upscaling 1.5, spare 1.

## Less work beats faster work
- Not every frame: senses, hints and far people a few times a second, spread over the frames.
- Only near ones: ask a grid or a trigger instead of everybody.
- Remember results until something changes.
- Spread loading and building over many frames.

**Find the reason before the repair.** Example particles: same number, half the size. Faster? Then it is the covered area. If not, half the number at the same area.

**Pools cost memory.** First prove that creating and deleting is the cause.

**Long measurements:** `stat hitches` reports single long frames, and the CSV profiler writes every frame to a file you can compare. Play 15 minutes and compare the first minute with the last: heat and piled-up objects show only then.

## Budget
Share 16.6 ms before building. Example for one story scene: shadows 3, base geometry 3, light and reflections 4, hair and skin 2, effects 1.5, film look 1, spare 2. Leave the spare. A scene without it fails the day something is added.

## Faults
| You see | Usual cause |
|---|---|
| Fast in the editor, slow in the game | Different resolution or quality level |
| Slow only when looking one way | Objects without distance limit, huge bounds |
| Slow after some minutes | Objects pile up; count actors and particles |
| One long frame at each hit | First use, or spawning without a pool |
| The same test gives other times at another hour of your day | Heat, power or another program |

## Size of the game
Look at the cook log and the Size Map. Assets loaded only by a name in code may be left out of the packaged game: give them a real reference or list their folder under the folders that are always cooked, then test the packaged game itself.
