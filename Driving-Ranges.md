A driving range is a course with **Course Type** set to one of the driving range types. Set it up like any other course (start positions, Floor Colliders), but it usually needs no hole.

On a driving range:
- every club is allowed, whatever **Allowed Clubs** is set to
- the ball respawns at the start once it stops, so players can keep hitting
- turn off **Clamp Club Speed** so players can see how far they can really hit

# Driving Range Distance
Scores the player's longest drive in metres.

![Distance driving range course settings](images/info/DrivingRange.png)

- **Par Score** is the target distance in metres, shown as "Par 150m" on the player's UI.
- The player's best distance is kept. A shorter drive doesn't lower it.
- Each drive is finished and restarted automatically when the ball stops.
- The ball is reset quickly once it starts rolling along the ground, so make the landing area a floor collider of this course.

# Driving Range With Targets
Players score points by hitting targets.

1. Import the samples and drag in **DrivingRangeTargets**, or add a **Driving Range Target** script to your own mesh with a collider.
2. Set each target's **Course Manager** to the driving range course.
3. Set **Score To Add** for each target. Further or smaller targets can be worth more.

A target needs a collider. Adding a Rigidbody to it helps make sure the ball's hits are always caught.

If the target range is its own course, it still needs at least its ball spawns assigned and positioned.

![Driving range targets in the scene](images/info/DrivingRangeTarget2.png)

![Driving Range Target inspector](images/info/DrivingRangeTarget.png)

After a hit, the target plays its hit animation, disappears for **Time To Respawn**, then comes back. The colours, timings, particles and sound are all under the target's Visual, Timing and Hit Effects settings.

If several targets share one particle system or audio source, turn on **Move Particle System To Target** / **Move Audio Source To Target** so effects play at the target that was hit. Set the particle system's Simulation Space to **World** for this.
