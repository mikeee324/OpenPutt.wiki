How to model and set up course meshes so the ball rolls smoothly and OpenPutt can track it. For what each physics material does, see [Physics Materials and Layers](Physics-Materials-and-Layers).

# Split each course into a few meshes
Export each course as a small set of separate objects. Don't use one object for everything:

| Object | Collider | Material | Layer |
| --- | --- | --- | --- |
| Floor | Mesh Collider | FloorPhysics (or FloorSandPhysics) | Default |
| Walls and solid obstacles | Mesh Collider | WallPhysics | Walkthrough |
| Hole cup | Mesh Collider, plus a CourseHole trigger just below the floor | FloorPhysics | Default |
| Decoration (rocks, plants, signs) | None, or a simple collider the ball can't reach | | |

Floors and walls need different materials, and a collider can only have one. So they must be separate objects. Here the walls are selected (orange) and the floor is highlighted in blue:

![A course with separate wall and floor meshes](images/info/CourseMesh.png)

# Floors
- **One collider per continuous floor.** Every seam between two colliders is a place the ball can catch and hop. Merge floor pieces into one mesh before export.
- **No overlapping floor colliders.** Two colliders on the same surface fight each other and kick the ball up.
- **For sand or rough**, keep it in the same floor mesh and use a [Drag Change Area](Course-Widgets#drag-change-area) rather than a separate collider. If you must split a floor, make the edges meet exactly with no step, gap or overlap.
- **Add every floor collider to the course's Floor Colliders list,** including ramps, bridges and platforms the ball can stop on. Anything else the ball stops on counts as off the course.
- **Keep floors reasonably low-poly but smooth.** Lots of tiny triangles are fine. Sharp creases where there should be a smooth curve make the ball bounce.
- **Slopes, banked turns and loops work** as normal meshes. Keep transitions gradual. A sudden change in angle acts like a small ramp.

# Walls
- **Start walls just above the floor,** or make sure their bottom edge doesn't sit exactly on the floor surface. A wall edge at floor height can throw the ball upward.
- **Give walls some thickness.** Very thin walls and small colliders can be missed when the ball is moving fast.
- **Top faces count as landings, not bounces.** A ball that lands on top of a wall rolls along it. If that's a problem, round off or slope the tops.
- **One material per wall object.** For walls with different bounce, split them into separate objects with different `WallPhysics...` materials.

# Holes
- Cut the cup into the floor mesh (the demo course uses a boolean with a cylinder), and give the cup its own collider.
- Put the **CourseHole** trigger inside the cup, below the floor surface, so the ball has to drop in to score.
- Make the cup a little bigger than the ball and give it a small bevel at the rim so balls don't jump over it.

# Scale and export
- **Model at real scale** (1 unit = 1 metre). Physics tuning assumes real-world sizes.
- **Apply scale and rotation before export** (in Blender: Ctrl+A > All Transforms). Non-uniform scale on a Mesh Collider can give odd contacts.
- **Normals must face outward.** Flipped faces become holes the ball falls through.
- **Avoid non-manifold edges and stray vertices** near the playing surface.

# Obstacles that move
- Use the [Spinny Thing](Course-Widgets#spinny-thing) and [Steppy Thing](Course-Widgets#steppy-thing) widgets rather than animating colliders yourself. They're synced between players and set up to push the ball along the floor rather than launching it.
- Add the floor and walls an obstacle is set into to its **Colliders To Ignore**.

# Triggers on the course
Force zones, drag areas and other triggers that cover the floor can make a stopped ball count as off the course. Keep them away from places where the ball comes to rest.

# Checklist
- [ ] Floor, walls and cup are separate objects with Mesh Colliders
- [ ] Floor has FloorPhysics, walls have WallPhysics
- [ ] Walls are on the Walkthrough layer
- [ ] Every floor collider is in the course's Floor Colliders list
- [ ] No overlapping or stepped floor seams
- [ ] CourseHole trigger sits below the floor inside the cup
- [ ] Scale applied, normals facing out
- [ ] Rebuilt scoreboards after adding the course
