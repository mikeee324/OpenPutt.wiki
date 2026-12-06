OpenPutt's physics materials are in `Packages/OpenPutt/Runtime/PhysicMaterials`. They do more than set friction and bounce. The ball looks at them to decide how to treat what it touched.

# Which material goes where
| Material | Use it on | Notes |
| --- | --- | --- |
| **FloorPhysics** | Course floors | Low friction, small bounce. The normal putting surface. |
| **FloorSandPhysics** | Sand traps and rough | Much more friction, almost no bounce. |
| **WallPhysics** | Walls and solid obstacles | **Required on walls.** The ball only bounces off colliders it recognises as walls. |
| **BouncyThing** | Bumpers and trampolines | Full bounce, no friction. |
| **NonCourseGround** | Ground outside the courses | Behaves like a floor, so stray balls roll to a stop normally. |
| **ZeroPhysics** | Things that shouldn't affect the ball's speed | No friction, no bounce. |
| BallPhysics | The golf ball | Already set up on the ball prefab. |
| PortableMenuPhysics | The portable menu | Already set up. |

# How walls are detected
![A wall with WallPhysics on the Walkthrough layer](images/wall-inspector.png)

Obstacles are walls too. Give them a collider with WallPhysics and put them on Walkthrough:

![An obstacle with WallPhysics on the Walkthrough layer](images/info/Walls.png)

A collider counts as a wall if its material is **WallPhysics**, or any material whose name **starts with** `WallPhysics`.

So to make a softer or bouncier wall, duplicate WallPhysics and rename it something like `WallPhysics Soft`. Then change its **Bounciness**. Each wall uses its own material's bounce, as long as the ball's per-wall bounce setting is on (it is by default).

> A wall material with Bounciness at 0 is a dead wall, and the ball stops against it.

A collider without a wall material is treated as ground. The ball rolls over or up it instead of bouncing off.

If a wall contact faces mostly upwards (the ball landing on top of a wall), it's treated as a landing, not a bounce.

# Floors
![Physics materials on course floors](images/info/PhysicsMaterials.png)

- OpenPutt reads the floor material's **Dynamic Friction** to decide how much to slow the ball each frame it touches it. FloorPhysics uses the recommended 0.05.
- The course's **Floor Colliders** list decides whether the ball is on the course. The material doesn't. See [Course Setup](Course-Setup).
- The floor's material sets how quickly the ball slows down. A floor with friction slows the ball more.
- To change how the ball rolls over an area without a separate mesh, use a [Drag Change Area](Course-Widgets#drag-change-area).

# Layers
- Put walls and obstacles on the **Walkthrough** layer. Players walk through them, but golf balls still hit them.
- Keep floors on **Default** (or another layer players collide with) so players can stand on the course.
- If you use your own layers, check the collision matrix (**Edit > Project Settings > Physics**) still lets the ball's layer hit them.
- Golf balls and clubs are on the pickup layers. Make your world's other pickups exclude the Pickup layers on their Rigidbodies, so they don't knock balls around.

# Ball bouncing up for no reason
The physics engine treats every collider separately. Where two colliders meet, the ball can hit the edge of the next one, even when the surfaces look perfectly level. That gives the ball a small upward kick.

**Seams between floor colliders**
![A sand pit as a separate mesh: the ball pops up at the seam](images/info/PhysicsMaterialPotentialIssue.png)

Here the sand is a separate mesh from the green, and the ball pops up as it rolls over the seam. Use one Mesh Collider for each continuous floor. Avoid tiling floors from lots of pieces or Box Colliders. For a sand or rough area, keep it part of the same floor mesh and put a [Drag Change Area](Course-Widgets#drag-change-area) over it instead of giving it its own collider and material.

Perfectly lined-up boxes still cause it. The demo's "Walkway of pain" shows this. The ball has code that holds it to the ground where it can, but it can't catch every case.

![Walkway of pain: lined-up boxes that make the ball bounce](images/info/WalkwayInfo.png)

**Overlapping floor colliders**
Don't stack two colliders on the same surface, for example a Mesh Collider and a Box Collider on the same floor, or two floor meshes at the same height. Keep only one collider per surface.

**Wall bases**
If a wall's bottom edge sits at floor height or pokes into the floor, the ball can catch that edge and get thrown upward. Either start walls just above the floor, or model the floor and walls as one mesh and give the wall faces their own collider.

**Moving obstacles**
Spinners and moving steps can lift the ball off the floor. The ball cancels most of that lift by default. To tune it, change **Moving Obstacle Ground Hold** on the golf ball (0 = raw bounce, 1 = fully flattened onto the floor).

**Hard landings**
A ball dropping from a height bounces a few times before it settles. That's normal. Use FloorSandPhysics or a lower-bounce floor material where the ball lands to soften it.

# Smooth geometry
- The ball follows slopes, banked turns and loops, so you can build these as normal meshes.
- Thin walls are fine, but very small or very thin colliders can be missed at high ball speeds.
