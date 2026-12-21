OpenPutt keeps a small pool of scoreboards and moves them to the **scoreboard positions** a player can currently see. You can place as many positions as you like, and only 2 or 3 scoreboards are ever being updated.

![Scoreboard positions in the demo scene](images/info/ScoreboardPositioner.png)

# Rebuilding
Scoreboards are pre-built in the editor, with one column per course, so they don't have to be built in-game.

**Click Rebuild Scoreboards in the Setup Helper whenever you add or remove a course.** If you don't, the scoreboards won't match your courses and can crash. The Setup Helper warns you when a rebuild is needed and shows how many course columns are built.

You can also rebuild at any time, for example after editing the scoreboard prefabs.

![Scoreboards tab asking for a rebuild](images/setup-helper-scoreboards-rebuild.png)

# Adding a scoreboard position
1. Click **+ Add New Scoreboard Position** in the Setup Helper.
2. Move and rotate the blank board into place. Set the move tool to **Local**: the blue arrow shows which way the scoreboard faces. Point it towards where players will stand.

![A scoreboard position next to a course](images/scoreboard-position.png)

# Scoreboard Positioner settings
![Scoreboard Positioner inspector](images/info/ScoreboardPositionerComponent.png)

| Setting | What it does |
| --- | --- |
| Scoreboard Visibility | **Always Visible**, **Nearby Only**, **Nearby And Course Finished** or **Hidden**. |
| Nearby Max Radius | How close the player must be for the "Nearby" options. Default 10m. |
| Interaction Max Radius | How close the player must be to click the board. It stays visible further away. 0 means no limit. |
| Attached To Course | For **Nearby And Course Finished**: the course number (counting from 0, in the order of OpenPutt's Courses list) the player must finish before the board shows. Put one at the end of each course to show scores as players finish. -1 for none. |
| Close Range Full Visibility Radius | Within this distance the board counts as visible whichever way the player is facing. |

A position only gets a scoreboard while the player is looking towards it, so don't place too many where they'll all be in view at once.

# Scoreboard Manager settings
On the ScoreboardManager inside the OpenPutt prefab:

| Setting | Default | What it does |
| --- | --- | --- |
| Number Of Players To Display | 12 | Rows per scoreboard. Higher numbers make builds slower and cost more in-game. Rebuild after changing it. |
| Hide Inactive Players | On | Leave on. Only turn it off when debugging the scoreboard player lists. |
| Max Refresh Interval | 0.25s | Minimum time between scoreboard refreshes. |
| Scoreboard Position Update Interval | 1s | How often scoreboards are moved to the visible positions. |
| Extra Credits Text | | Added to the end of the credits on every scoreboard. Put your own world credits here. |

# Course names on scoreboards
Columns show the hole number by default. Set **Scoreboard Short Name** on a course to show a name instead. Keep it short, as columns are narrow.

# Colours
Scoreboard colours come from the palette. See [Colour Themes](Colour-Themes).
