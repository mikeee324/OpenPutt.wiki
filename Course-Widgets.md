Widgets are ready-made obstacles and helpers for your courses. Run **OpenPutt > Import Samples**, then drag prefabs from `Assets/Samples/OpenPutt/.../Widgets` into your scene. The demo scene in the same folder uses most of them.

| Prefab | Script | What it is |
| --- | --- | --- |
| CentrePull | Force Zone (Center Pull) | Pulls the ball towards a point |
| CentrePullTeleport | Force Zone + Teleporter | Pulls the ball into a point, then teleports it |
| CapsuleGravity | Force Zone (Collider Gravity) | Pulls the ball onto a shape, so it can roll around it |
| ZeroGravityZone | Force Zone (Gravity) | Turns gravity off inside the area |
| Teleporter | Teleporter | Moves the ball somewhere else, optionally launching it |
| KillBox | Kill Box | Sends the ball back to its last position |
| SpinnyThing | Spinny Thing | A spinning obstacle |
| SteppyThing | Steppy Thing | Moving steps that carry the ball up |
| DrivingRangeTargets | Driving Range Target | Targets for a target driving range |
| ClubPedestal | Pedestal Buttons | Buttons that bring the player's club or ball back to them |
| BallAndColourTable | Player Colour Setter | Lets players pick a ball colour |

Most widgets are triggers. Remember that a trigger over the floor can make a stopped ball count as off the course. See [Course Setup](Course-Setup).

# Force Zone
Applies a force to the ball while it's inside the zone's trigger collider. Pick the behaviour with **Force Type**:

![Force Zone inspector](images/info/ForceZone.png)

| Force Type | What it does |
| --- | --- |
| Normal | Pushes the ball along the zone's forward (blue) axis. |
| Gravity | Changes the ball's gravity to point along the zone's forward axis while inside. Set **Force Magnitude** to 0 for zero gravity. |
| Center Pull | Pulls the ball towards the zone's position. |
| Center Push | Pushes the ball away from the zone's position. |
| Collider Gravity | Pulls the ball towards the nearest point on the zone's **Floor Collider** (box, sphere, capsule or convex mesh). Use it to make the ball stick to and roll around a shape. |
| Set Gravity | Sets the ball's gravity once as it passes through, and leaves it that way. It doesn't need to cover the whole area, so a thin plane across an entrance works. |

- **Force Magnitude**: how strong the force is.

**Center Pull**: the yellow arrows show the ball being pulled into the middle of the sphere.

![Center Pull force zone](images/info/CenterPull.png)

**Collider Gravity**: the ball is pulled onto the capsule and can roll around it.

![Collider Gravity on a capsule](images/info/CapsuleGravity.png)

**Gravity with Force Magnitude 0**: the ball floats, and its normal drag slows it to a stop.

![Zero gravity zone settings](images/info/ZeroGravity.png)

![Zero gravity zone in the scene](images/info/NoGravityScreenshot.png)

**Gravity zones** can turn the ball upside down or onto walls:

![Gravity zones in the editor](images/info/GravityZones.png)

**Combining widgets**: CentrePullTeleport pulls the ball into a sphere, where a teleporter holds it for 3 seconds and then launches it out.

![Center Pull combined with a Teleporter](images/info/CenterPullTeleport.png)

> Gravity zones are still a bit experimental and can cause odd collisions.
- The gizmo arrows show the direction of the force. Their spacing and size are under **Gizmo Settings**.
- Gravity zones can overlap, but keep overlaps simple. If the ball behaves oddly where two zones meet, try a Set Gravity plane at the boundary instead.

# Teleporter
Teleports the ball when it enters the trigger.

![Teleporter in the scene](images/info/Teleporter.png)

- **Ball Teleports To** (yellow sphere gizmo): where the ball reappears.
- **Ball Rolls Towards** (grey sphere gizmo): the direction the ball heads in afterwards.
- **Teleport Delay**: seconds to wait before teleporting. **Hide Ball During Delay** chooses between hiding the ball during the delay or freezing it at the destination.
- **Update Speed After Teleport** / **Speed After Teleport**: launch the ball at a set speed (m/s). Leave it off to keep the speed the ball had going in.
- Optional enter and exit sounds, which can be played for everyone nearby with **Network Audio**.

# Kill Box
Any ball that touches it is sent back to its last valid position, with an error sound. Works with solid colliders and triggers. Put the collider on the same object as the script. It has no settings.

![Kill Box inspector](images/info/GolfBallKillBox.png)

Use it under a course to catch balls that fall off, or around areas the ball must never reach.

# Drag Change Area
A trigger that changes how quickly the ball slows down while inside, for rough or sand without a separate floor mesh. Higher **Drag In Area** slows the ball more.

This is the way to get sand or rough without the bounce at a seam between two floor meshes: keep the floor as one mesh and put a Drag Change Area over the sand.

![Drag Change Area over a sand patch](images/info/GolfBallDragChangeArea.png)

# Spinny Thing
A spinning obstacle that knocks the ball around.

![Spinny Thing inspector](images/info/SpinnyThing.png)

- **Spin Axis** / **Reverse Direction**: which of the object's own axes it spins around, and in which direction. Select it to see the axis in the scene view.
- **Spin Speed Rpm**: full turns per minute.
- **Start Angle**: starting angle in degrees. Give neighbouring spinners different values so they don't line up.
- **Sync To Server Time**: keeps the spinner in the same position for every player. Turn this off and each player's copy starts spinning when it loads.
- **Colliders To Ignore**: colliders it should pass through, such as the floor or walls it's set into. Golf clubs are ignored automatically.
- In the demo, the spinner's Rigidbody **Include Layers** are limited to the pickup layers, so only things like golf balls collide with it.

![Spinny Thing rigidbody layers](images/info/SpinnyThingLayers.png)

# Steppy Thing
Moving steps that cycle up and down like an escalator and carry the ball with them.

Each step has a ball holder on its front edge. It's solid while it touches the next step, holding the ball in place. Once the next step drops below, it becomes a trigger and the ball rolls on. The last holder checks the exit floor.

![A Steppy Thing step and its ball holder](images/info/SteppyThingStep.png)

![Steppy Thing inspector](images/info/SteppyThing.png)

- **Step Cycle Time**: seconds for a full up-and-down cycle.
- **Step Stop Time**: seconds the steps wait at the top and bottom.
- **Cycle Offset** (0 to 1) / **Sync To Server Time** / **Colliders To Ignore**: same idea as Spinny Thing.

Start from the prefab rather than building one yourself. The step and holder references have to match up.

# Driving Range Target
See [Driving Ranges](Driving-Ranges).

# Course Marker
A sign that shows a course's hole number, name (**Scoreboard Long Name**) and par. Point its **Course Manager** at the course it belongs to.

# Pedestal Buttons
Interact buttons that teleport the local player's **ball** or **club** to a set position. They're a backup for players who struggle to grab the shoulder pickups, so you don't need them everywhere.

- If the player is part way through a course, the ball button asks them to interact again to confirm skipping it.
- Desktop players using the club button are pointed to the ball camera instead.
- They only use Interact. To trigger them another way (for example a PhysBone), call `FetchItem()` on the script.

![Pedestal Ball Button inspector](images/info/PedestalBallButton.png)

![Pedestal Club Button inspector](images/info/PedestalClubButton.png)

# Player Colour Setter
Sets the local player's ball colour. It can run on start, when interacted with, or when the player's ball or club touches it. **Meshes To Colour** get the same colour, for example a preview on the table.

Players can also pick a colour from any scoreboard. To call it from your own scripts, use `SetColour()` for the colour set on the script, or `SetColourTo(Color)` for any colour.

![Player Colour Setter inspector](images/info/ColourSetter.png)

# Utilities
These aren't in the Widgets folder but are part of the package:

- **Info UI**: shows a live value as text, such as ball speed or current score.
- **Area Auto Toggle**: hides the shoulder pickups and portable menu while the player is outside an area (for example a lobby or another game in the same world).
- **Auto Object Toggler**: enables objects and scripts only while the local player is inside a collider. Good for performance in big worlds.
- **Interact Forwarder**: calls a public method on another script when interacted with.
