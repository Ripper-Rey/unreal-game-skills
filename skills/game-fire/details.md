# Fire in detail

## Size decides the rhythm
Real fires pulse at about 1.5 / √(width in metres) times a second:

| Fire | Width | Pulses per second |
|---|---|---|
| Torch | 0.05 m | about 7 |
| Camp fire | 0.5 m | about 2 |
| Burning wreck part | 3 m | about 0.9 |

So fast flicker around 8 a second belongs to small flames. A big fire breathes slowly with small quick changes on top. A big fire that flickers fast looks like a small one seen close.

## Colour of hot things
| Look | Temperature |
|---|---|
| First dark red, only visible in the dark | about 500 to 550 °C |
| Cherry red | about 750 to 800 °C |
| Orange | about 900 to 950 °C |
| Yellow | about 1,050 to 1,100 °C |
| White | about 1,300 °C and more |

Material nodes want Kelvin: °C + 273. The slider of a light's `Temperature` starts at 1,700 K, so for redder firelight tint the light as well.

## Recipes
**One fire, six parts.** Coals, low blue or orange base, main flames, loose tongues that tear off, sparks, smoke. Plus one light and one sound. Each has its own rhythm, all follow one strength value from 0 to 1.

**Flames.** Two or three flipbooks, different start frames, sizes and mirrored copies. Speed them up towards the tip, make them thinner, let them fade by being eaten away from the edge rather than becoming see-through as a whole.

**Light.** Height of the lamp: middle of the flame, not the ground. Strength = base x (1 + small noise). Start with 5 to 15 % change. Move it by 1 to 3 cm. Warm people from below and remember that distance counts strongly: twice as far is a quarter of the light.

**Wind.** Flames lean and get shorter, coals get brighter, sparks fly further, smoke goes flat. All at once, or it looks broken. A common mistake is to let the coals dim together with the flame.

**Sparks.** Few. They start fast, slow down in the air, rise with the heat, swirl, go out after 0.5 to 2 s. Colour goes from yellow to red as they cool. Add a burst when a log falls.

**Smoke.** Starts almost clear above the flame, gets denser, grows and slows while rising. Lit from below near the fire and by the sky higher up. In a room it collects under the roof and sinks slowly.

**Heat haze.** Shift by a few pixels at most. It bends what is behind it, so check faces and text.

**Cooling metal.** For a plate that cools from both sides, the time to cool grows about with its thickness: twice as thick, about twice as long. Use temperature = room + (start - room) x exp(-time / (k x thickness)).

## Balloons and a dark room: repair
**Light first, then exposure, then flames.**
1. Fix the exposure, so the picture does not correct itself while you work.
2. One point light at the middle of the flame, with a source radius of about half the flame's width. Warm colour.
3. Put a person 2 m away. Raise the light until the face can be read, then look at 5 m. Reach of the light: torch 5 to 8 m, camp fire 10 to 15 m, large fire 20 m or more.
4. Only this light casts shadows. If the room is still black beyond it, add a little sky or indirect light, not a second lamp.
5. Now lower the flame's own glow until you see orange and yellow shapes in it, not white.

**Flame material:** unlit, additive for clear flames, premultiplied alpha if soot must darken. Picture from a flipbook of a real or simulated fire. Opacity = `smoothstep(t, t + 0.1, picture)`, where t grows from 0 to 1 over the particle's life. This eats the flame from the edge and makes torn tips. Colour from the same picture: bright parts yellow, thin parts dark orange. Make each sprite taller than wide, 2 to 1 or more, and let it lean with the wind.

## Fire in play
- Show what burns and what hurts before it hurts: light, sound, then damage.
- The flame on screen and the area that hurts must have the same size.
- A fire the player protects needs a readable state from far away: height of the flame, colour of the coals, sound.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Orange balloons | Round soft sprites | Real flame pictures, torn edges |
| Fire shines but room is dark | Only glow, no light | Add the light |
| Shadows jump like a disco | Light moves too far or too fast | 1 to 3 cm, smooth noise |
| Pure white centre | Too bright for the exposure | Lower emission, keep the colour |
| Same movement again and again | One flipbook | Different starts, lengths, mirrored |
| Frame time jumps close to the fire | Large layers fill the screen | Fewer when near, smaller smoke |

## Measure
Film a wall lit only by the fire for ten seconds: you should not be able to tell where the loop begins. Frame time with the camera in the smoke. Brightest value of the core under the chosen exposure.
