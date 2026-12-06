This guide takes you from an empty project to one playable course. It takes about 15 minutes.

You'll need the [VRChat Creator Companion (VCC)](https://vcc.docs.vrchat.com/). It will install the right Unity version for you.

> Want to see a finished setup first? Use **OpenPutt > Import Samples** after step 3. It adds a demo scene with several courses and a Widgets folder to `Assets/Samples/OpenPutt`.

# 1. Add the package repositories to VCC
OpenPutt needs two community repositories. Add both, in this order:

1. **VUdon** (Varneon's array helpers OpenPutt depends on): [Add VUdon to VCC](https://vpm.varneon.com/)
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/2f299885-4d2e-4718-8190-0ccc567a081f" height="200px"/>
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/6efb112f-07af-4b8a-b741-fa4b6153fb89" height="200px"/>
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/403476ab-1c6a-4c4d-889b-b4aac46a1b12"/>
2. **OpenPutt**: [Add OpenPutt to VCC](https://mikeee324.github.io/OpenPutt/)
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/45f7c744-d75f-4a5b-931e-1d29e62222d0" height="200px"/>
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/556dc6f5-778f-44f1-ba59-1122e29f0f24" height="200px"/>
   <img src="https://github.com/mikeee324/OpenPutt/assets/4761751/43683376-81e1-4957-b34f-2a0702da8595"/>

Both should now be listed under **Settings > Packages > Community Repositories**.
<img src="https://github.com/user-attachments/assets/31a0244c-89d8-4909-a111-60b4375e6902"/>

# 2. Create a world project
Skip this if you already have a VRChat world project.

Click **Create New Project**, pick **Unity 2022 World Project**, give it a name and click **Create Project**.

![VCC New Project page](images/vcc-new-project.png)

# 3. Add OpenPutt to the project
On the project's **Manage Project** page, search for OpenPutt and click **+**.

![OpenPutt in the VCC package list](images/vcc-add-openputt.png)

VCC installs OpenPutt and VUdon - Array Extensions with it.

![OpenPutt and VUdon installed](images/vcc-openputt-installed.png)

Then click **Open Project**. The first import of a new project takes a few minutes.

> If Unity asks about **Safe Mode** on this first open, click **Ignore**. The first compile can fail before every package has imported, and it fixes itself once the import finishes.

# 4. Add OpenPutt to your scene
Save the default scene somewhere in `Assets` (**File > Save As**) so it's easy to find later.

Open **OpenPutt > Open Setup Helper**.

![The OpenPutt menu](images/unity-openputt-menu.png)

Click **Add OpenPutt to the scene**.

![Setup Helper before OpenPutt is added](images/setup-helper-empty.png)

The Setup Helper now shows three tabs: **Home**, **Courses** and **Scoreboards**. Keep it open. The tabs show a warning icon when something needs fixing, and Home can check for updates and import the samples.

![Setup Helper Home tab](images/setup-helper-home.png)

If Unity asks you to import TextMeshPro, click **Import TMP Essentials**, then close that window.

![TMP Importer](images/tmp-importer.png)

# 5. Build your first course
OpenPutt calls each level a **course**. A course usually has one hole, but it can have several (for example a final course with three holes worth different scores).

We'll use the example course mesh that ships with OpenPutt, in `Packages/OpenPutt/Runtime/DemoScene`.

1. Drag **Hole1** into your scene, above the ground rather than inside it.
2. Disable the **Cylinder** child. It was only used to cut the hole and is left in as an example.
3. Drag the **CourseSurface** material from the same folder onto **Hole1Floor**.
4. Add a **Mesh Collider** to **Hole1Walls** and to **Hole1Floor** (**Add Component > Mesh Collider**).
5. Put **Hole1Walls** on the **Walkthrough** layer so players don't bump into or stand on the walls. Balls still hit them. When Unity asks, change **this object only**, so the floor stays on Default.
6. From `Packages/OpenPutt/Runtime/PhysicMaterials`, drag **FloorPhysics** into the floor's Mesh Collider **Material** slot, and **WallPhysics** into the walls'.

The walls should end up like this:

![Wall inspector](images/wall-inspector.png)

And the floor like this:

![Floor inspector](images/floor-inspector.png)

> **Don't skip step 6.** The ball only treats a collider as a wall, and bounces off it properly, if it has WallPhysics on it. FloorPhysics sets how the ball rolls. See [Physics Materials and Layers](Physics-Materials-and-Layers).

# 6. Register the course with OpenPutt
In the Setup Helper's **Courses** tab, click **+ Add New Course**.

![Courses tab with no courses](images/setup-helper-courses-empty.png)

This adds an **OpenPuttCourse** under OpenPutt > Holes, with:
- a start pad with three start positions
- a box trigger for the hole

Move the start pad to the start of Hole1, across the width of the course. Move the hole trigger into the cup, just below the floor surface.

![Course with start pad and hole in place](images/course-placed.png)

Then select the OpenPuttCourse and drag **Hole1Floor** into **Floor Colliders**. Set the **Par Score** while you're here.

![Course Manager inspector](images/course-inspector.png)

OpenPutt uses Floor Colliders to tell whether the ball is still on the course. A ball that stops anywhere else is sent back to its last valid position. Every course setting is explained in [Course Setup](Course-Setup).

# 7. Rebuild the scoreboards
Scoreboards are pre-built in the editor for performance. Whenever you add or remove a course, the **Scoreboards** tab shows a warning. Click **Rebuild Scoreboards**.

![Scoreboards tab asking for a rebuild](images/setup-helper-scoreboards-rebuild.png)

Once it's done, the warning is replaced by the number of course columns built:

![Scoreboards tab after rebuilding](images/setup-helper-scoreboards-ok.png)

To choose where scoreboards appear, click **+ Add New Scoreboard Position** and move it into place. With the move tool set to **Local**, the blue arrow shows which way the scoreboard faces. Point it towards where players will stand. More in [Scoreboards](Scoreboards).

![A scoreboard position next to the course](images/scoreboard-position.png)

# 8. Test it
Press Play in Unity.

1. Walk to the start pad and hold **B**. A line shows the nearest start position.
2. Let go of B to place the ball there. This starts the course.
3. Press **E** for the ball camera, aim with the mouse, then hold the left mouse button and drag down to set power. Release to hit.

The full list is on [Controls](Controls).

If the scoreboard updates when the ball drops in, you're done. If something isn't working, check [Troubleshooting](Troubleshooting) or [open an issue](https://github.com/mikeee324/OpenPutt/issues).

## Next steps
- Add obstacles from [Course Widgets](Course-Widgets)
- Tweak world-wide rules in [Game Settings](Game-Settings)
