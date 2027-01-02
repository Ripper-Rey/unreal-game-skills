# Rain in detail

## One value, several speeds
```
rain     0..1   how much falls now
wetness  0..1   rises in 20 to 60 s, falls in several minutes
puddles  0..1   rises more slowly than wetness, dries last
drips    0..1   follows wetness, not rain
```
Keep them in one material parameter collection, written by one place in the game. Materials, particles and sound only read.

## Numbers
| What | Value |
|---|---|
| Drop of 2 mm | falls at about 6.5 m/s |
| Drop of 5 mm | falls at about 9 m/s |
| Streak in 1/60 s | 10 to 15 cm |
| Lean | atan(wind / fall speed): 3 m/s wind gives about 25 degrees with small drops |
| Thunder | 3 s later per kilometre |

If your streaks are a metre long, rain looks like falling needles.

## Recipes
**Rain near and far.** Near: a few thousand GPU particles in a box that moves with the camera, born above and in the direction the player moves. Middle: larger sheets with many streaks. Far: fog and less contrast. The particles must stay in the world while the box moves, otherwise the rain sticks to the screen.

**No rain under a roof.** Options from cheap to exact: a box that switches rain off; a height picture taken from above that every drop compares itself with; collision per particle. The same height picture also tells the ground where it stays dry.

**Wet surfaces.** For things that soak up water: base colour x 0.5 to 0.8, roughness x 0.3 to 0.6. Very soaked ground is darker still. Upward faces get wet first, undersides stay dry: multiply by the upward part of the world normal.

**Puddle mask.** Low places in the height map, only where the normal points up by more than about 0.95, edge softened with the ground texture's height. Inside: roughness 0.02 to 0.1, normal flat, then ripples.

**Ripple.** For each cell of a grid: random place, random start. Ring at radius = speed x age, strength falls with age. Two grids of different sizes hide the pattern. Number of active cells follows `rain`.

**Streaks on glass.** Drops stand still, join, then run suddenly and stop again. A steady slide looks like oil. On a moving vehicle they run backwards and the run gets straighter with speed.

**Wet hair and cloth.** Darker, smoother, clumped, less volume. Shirt clings where it touches the body. Change the material first; change the movement only if somebody will see it.

**Sound.** Separate layers: far hiss, near drops, drops on the thing above you, drips. Under a roof the hiss gets quieter and duller and the roof gets loud.

## Rain falls through the roof: repair
| Your case | Use |
|---|---|
| One or a few fixed cabins | Box around the inside that deletes drops (a Niagara kill volume) |
| Many roofs, trees, ruins | Height picture from above |
| Moving cabin, boat, car | Box fixed to the cabin; give its place and turn to Niagara every frame |

**Box:** a little smaller than the outer walls and as high as the roof. Drops outside must still be seen through the window, so do not switch the whole rain off.

**Height picture:** an orthographic scene capture that looks straight down, about as wide as the near rain (30 to 50 m), 512 x 512, storing depth. In the particle: turn its x and y into a place in the picture, read the roof height, delete the drop when it is lower. Draw the picture again only when the player has moved some metres or something large has changed, not every frame. Keep the camera's steps in whole pixels, or the edge crawls.

**Trap:** collision with the depth of the screen knows only what the camera sees. A roof above the picture does not exist for it, so rain comes in as soon as you look down.

Splashes, drips and wet ground need the same mask. Test with the camera inside looking out, outside looking in, and while walking through the door.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Rain glued to the camera | Particles simulated in local space | World space |
| Rain visible through the roof | No mask | Height picture |
| Ground looks varnished | All of it equally smooth | Only low spots are mirrors |
| Wet look without rain feels wrong | Everything wet, also under trees | Dry places under cover |
| Snow instead of rain | Streaks too bright, too slow | Darker, faster, lit only from behind |
| Costly downpour | Large see-through sheets | Fewer, larger only far away |

## Measure
Same view dry, in full rain, and five minutes after. Frame time in full rain with the camera tilted up, which is usually the worst case. Stand in every covered place and look for drops.
