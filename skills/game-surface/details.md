# Surfaces and light in detail

## Look for the fault in this order
1. **Exposure:** is the picture simply too bright or too dark? Fix it to a set value while you work.
2. **Light:** one main direction? Turn all other lights off and add them back one by one.
3. **Contact:** does the object touch the ground with a dark line?
4. **Roughness:** view that channel alone. If it is one grey, the surface is dead.
5. **Colour:** view base colour alone, without light. There must be no painted shadows in it.
6. **Normal map:** only now.

## Values to start from
| Surface | Base colour (0 to 1, linear) | Roughness | Metallic |
|---|---|---|---|
| Charcoal, wet soil | 0.02 to 0.05 | 0.6 to 0.9, wet 0.2 to 0.4 | 0 |
| Bark, dry wood | 0.1 to 0.3 | 0.7 to 0.9 | 0 |
| Green leaf | 0.05 to 0.15 | 0.4 to 0.6 | 0 |
| Dry sand | 0.3 to 0.45 | 0.8 to 1 | 0 |
| Bare steel | 0.5 to 0.6 | 0.2 to 0.5 | 1 |
| Rust | 0.1 to 0.25, orange-brown | 0.8 to 1 | 0 |
| Skin | depends on the person | 0.35 to 0.6, lower on nose and forehead | 0 |

Base colour below 0.02 or above 0.9 is hardly ever right. Metallic is 0 or 1; values between belong only to borders such as dust on metal. Leave Specular at 0.5 unless you know why.

Textures for roughness, normal and masks must not be saved as sRGB colour. This one tick box explains many "plastic" materials.

## Recipes
**Break up repetition.** Multiply colour by a noise 10 to 30 times larger than the tile, by plus or minus 10 to 20 %. Do the same to roughness with another noise. Eyes notice repeating bright spots first, so take strong single marks out of the tile.

**Edges and dirt.** Worn edges where hands and feet touch, dirt where rain does not wash. If every edge is equally worn, it looks made by a machine.

**Soft shadows.** The sun's `LightSourceAngle` is about 0.54 degrees in reality. 1 to 2 gives a softer, hazier day. Cloudy weather is the sky light, not a huge sun.

**Rim light.** A lamp behind and to the side of the person, 2 to 4 times as bright as the front, seen in the story as moon, window or fire. Keep it off eyelids and lips: a white line there looks like a fault.

**Leaves.** Two Sided Foliage shading. The colour of the light that comes through is more yellow and more saturated than the leaf itself. Without light from behind you see no difference.

**Caustics.** Two copies of one pattern moving in different directions, keep the darker of the two at each point. Fade with depth and with the angle of the sun. Off at night and in the shade.

**Fog.** Set the far distance first, then the height, then the colour. Fog the same brightness as the sky hides where the world ends. If faces turn grey, start the fog further away.

**Exposure.** Compensation is counted in stops: +1 is twice as bright, -1 is half. To convert a factor: stops = log2(factor), so 0.4 is about -1.3. For a scene with a fixed look use manual exposure. For walking between sun and shade allow a narrow range, and slow the change down.

**Planar reflections** need the project setting `r.AllowGlobalClipPlane`, which makes everything a little slower even where no mirror is in view, and draw the scene again.

## What people say, and what they may mean
| They say | Look at |
|---|---|
| "It sparkles when I move" as a complaint | Too fine normal detail and bright edges smaller than a pixel |
| "Make it sparkle" | Glints that depend on the view, or a few floating specks. Decide if it belongs to the thing or to the air |
| "The sign should light the street" | A real light beside the glowing letters. Test: glow off, is the ground still coloured? |
| "Everything smears when I turn" | Motion blur, or the picture smoothing over time. Switch each off once |
| "It should look expensive" | One clear light, calm background, few bright places. Not more effects |
| "Make it huge" | A person for size, something near that passes by, haze far away, slow movement |

**Reflections that vanish when you look away** come from the picture on the screen only. Turn slowly until the source leaves the view. If it matters there, use Lumen with ray tracing, a probe or a planar mirror.

**If everything shines, nothing does.** Before you add light to the important thing, take it away from the rest.

## Small material maths that often goes wrong
- **Dissolving with a glowing edge:** cut = amount x (1 + width) - width. Hide where noise is at or below cut; glow between cut and cut + width. With the plain amount, edges glow although nothing dissolves yet.
- **SmoothStep** needs the smaller value first. Turn the result round with "one minus", not by swapping.
- **Directions** passed from the corners of a triangle get shorter on the way. Normalise them in the pixel part before comparing.
- Keep all directions of one calculation in the same space, world or view.
- **Time** grows all the time and gets coarse after hours. Let it wrap round at a full cycle.
- Look up textures as rarely as possible. That is usually the expensive part.

## Faults
| You see | Usual cause | Repair |
|---|---|---|
| Everything looks like plastic | Roughness around 0.5 everywhere | Wider range, check sRGB tick |
| Object floats | No contact shadow | Contact shadow on the main light, sink it a little |
| Sparkling dots | Strong normal detail far away | Fade detail, raise roughness with distance |
| Grey, milky picture | Fog or sky light too strong | Halve the sky light, look again |
| White cloth glows | Glow threshold too low or light too bright | Lower the light first |
| Dark scene has blotches | Indirect light from tiny bright shapes | Add a real light |
| Skin looks like wax | Too much light under the skin, no fine roughness | Less scatter, pores in roughness |

## Measure
Take the same picture three times: normal, grey (light only) and unlit (colour only). A person must be readable in all three. Use one grey and one mirror ball in the scene to see where the light really comes from.
