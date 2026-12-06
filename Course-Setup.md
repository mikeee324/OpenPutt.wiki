A course is made of three parts:

- **CourseManager**: the course itself, with its rules and references
- **CourseStartPosition**: where players place their ball to start
- **CourseHole**: a trigger that finishes the course when the ball falls in

**+ Add New Course** in the Setup Helper creates all three and adds the course to OpenPutt's **Courses** list. Hole numbers follow the order of that list and are set automatically when you build.

# CourseManager
![Course Manager inspector](images/course-inspector.png)

## Course Settings
| Setting | What it does |
| --- | --- |
| Par Score | Par for this course. Scores and scoreboard colours are relative to it. On a distance driving range it's the target distance in metres. |
| Max Score | The player is stopped after this many hits. Also the score given if they skip the course. Default 12. |
| Par Time | Par time in seconds. |
| Max Time | Most time in seconds a player can spend on this course. Default 300 (5 minutes). |
| Course Type | **Standard**, **Driving Range Distance** or **Driving Range With Targets**. See [Driving Ranges](Driving-Ranges). |
| Clamp Club Speed | Caps the ball's speed after a hit to the club's usual max. Usually turned off on driving ranges so players can see how far they can hit. |
| Course Is Always Replayable | Lets players replay this course after finishing it, even when [Practice Mode](Game-Settings) is off. |
| Scoreboard Short Name | Replaces the hole number in the scoreboard column header. Leave blank to show the number. |
| Scoreboard Long Name | The name shown on [Course Markers](Course-Widgets#course-marker). |
| Allowed Clubs | Which clubs can be used on this course. Leave as **Nothing** for putter only. Driving ranges always allow every club. |

## Object References
| Setting | What it does |
| --- | --- |
| Ball Spawns | The start positions for this course. |
| Holes | The CourseHole objects for this course. A course can have more than one. |
| Floor Colliders | Every collider that counts as the floor of this course. A ball that stops on anything else is sent back to where it last stopped on this course. |

> Older versions called this list **Floor Objects** and took GameObjects. It's converted to Floor Colliders automatically the first time you open the scene.

OpenPutt checks this by looking straight down from the ball, so the first collider below the ball has to be in this list. That includes:
- obstacles the ball can come to rest on (ramps, bridges, platforms)
- trigger colliders, which also count as "below the ball"

If a force zone or other trigger covers part of the floor, a ball that stops inside it can be treated as off the course.

Give floor colliders a floor physics material too, so the ball rolls properly. See [Physics Materials and Layers](Physics-Materials-and-Layers).

## Gizmo Settings
Controls the scene-view helpers: start positions, hole triggers, and a wireframe over the floor colliders. Turn on the floor wireframe to check you haven't missed a piece of floor. Set **Ball Size** to match your ball's collider so the gizmos are drawn at the right size.

# CourseStartPosition
A spot where a player can place their ball to start the course. When a player holds their ball near the course, a line shows the nearest start position. Letting go snaps the ball there and starts the course.

The default course prefab has three start positions on one pad so a group can start side by side. Add or remove them as you like, but keep each one in the course's **Ball Spawns** list.

# CourseHole
A trigger collider. When the local player's moving ball enters it, the course is finished and the score is locked in.

- Make the trigger sit just below the floor so the ball has to drop into the cup.
- **Hole Score Addition** is added to the player's score when they use this hole. Use it on a course with more than one hole to make one hole cost more (positive) or less (negative) than another.

# Tips
- Get a course playing with just a floor and walls before adding obstacles.
- Every time you add or remove a course, click **Rebuild Scoreboards** in the Setup Helper.
- The ball respawns if it stops off the course, but it can still roll across non-course meshes while moving. Use a [Kill Box](Course-Widgets#kill-box) for places the ball must never reach.
