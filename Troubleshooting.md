Start with the **Setup Helper** (**OpenPutt > Open Setup Helper**). It catches the most common problems. If you're still stuck, turn on **Debug Mode** on the OpenPutt object, check the Unity console, and [open an issue](https://github.com/mikeee324/OpenPutt/issues) with the log.

# Installing
**OpenPutt isn't listed in VCC, or it fails to install**
Add both community repositories: VUdon first, then OpenPutt. See [Getting Started](Getting-Started#1-add-the-package-repositories-to-vcc).

**Text is missing or shows as pink boxes**
Import the TextMeshPro essentials: **Window > TextMeshPro > Import TMP Essential Resources**.

**Unity asks about Safe Mode the first time a new project opens**
Click **Ignore**. The first compile can run before every package has finished importing. It recompiles cleanly once the import is done. If errors are still in the console after that, check them.

**There's no OpenPutt menu in Unity**
Check the console for compile errors from other packages. Unity doesn't add menus until every script compiles.

# Courses
**The ball keeps resetting to its last position**
OpenPutt thinks the ball stopped off the course. Check that:
- every floor piece's collider is in the course's **Floor Colliders**
- obstacles the ball can rest on (ramps, bridges) are in Floor Colliders too
- no trigger (force zone, drag area) covers the floor where the ball stops

Turn on the floor wireframe gizmo on the course to see which colliders are counted.

**The ball doesn't bounce off walls, or rolls up them**
The wall collider needs **WallPhysics**, or a material whose name starts with `WallPhysics`. See [Physics Materials and Layers](Physics-Materials-and-Layers).

**The ball stops dead against a wall**
The wall's material has Bounciness 0.

**The ball goes in the hole but the course doesn't finish**
- The hole needs a **trigger** collider with a **CourseHole** script whose **Course Manager** is set.
- The hole must be in the course's **Holes** list.
- The ball has to be moving when it enters. A ball that's carried or dropped into the hole doesn't count.

**The ball hops, jitters or bounces up for no reason**
Usually caused by seams between floor colliders, overlapping colliders, or the bottom edges of walls. See [Ball bouncing up for no reason](Physics-Materials-and-Layers#ball-bouncing-up-for-no-reason).

**Players bump into or stand on walls**
Put walls on the **Walkthrough** layer.

**Players can't restart a course they've finished**
That's intended. Turn on **Practice Mode** on OpenPutt, or **Course Is Always Replayable** on that course. See [Game Settings](Game-Settings).

# Scoreboards
**Scoreboards are blank, wrong, or throw errors**
Click **Rebuild Scoreboards** in the Setup Helper. Do this every time you add or remove a course.

**A scoreboard never appears**
Check its positioner's **Scoreboard Visibility**. **Nearby And Course Finished** only shows once the player finishes the **Attached To Course** course.

**Players can click a scoreboard from across the map**
Set **Interaction Max Radius** on its positioner.

# In VRChat
**Low FPS or timeouts in big instances**
OpenPutt is tested up to about **32 players**. Larger instances may struggle.

**It works in Unity but not after uploading**
Test with **Build & Test** with two clients. Some sync problems only show up with more than one player. Include the VRChat output log when reporting an issue.
