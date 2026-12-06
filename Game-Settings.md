World-wide settings live on the **OpenPutt** object in your scene. Per-course settings are in [Course Setup](Course-Setup).

# Game Settings
| Setting | Default | What it does |
| --- | --- | --- |
| Practice Mode | Off | Lets players replay courses they've already finished or skipped. The instance master can also toggle it in-game. |
| Courses Can Be Played In Any Order | Off | Skipped courses aren't shown in red on the scoreboards. Turn this on for worlds without a set route. |
| Allow Any Club Off Course | Off | Players can switch to any club while not on a course. Courses still decide which clubs are allowed on them. |
| Wait For Ball To Stop On Max Score | On | When a player reaches a course's Max Score, the course ends only after the ball stops. The last shot still counts if it goes in. Turn off to end the course straight away. |
| Score Max Persistant Time In Seconds | 900 | How long an unfinished game is remembered after a player leaves (VRChat persistence). Rejoin within this time to carry on. Finished games always start fresh. -1 keeps it forever. |
| Enable Dev Mode For All | Off | Gives everyone in the instance the dev mode tab. Testing only. |

# Other Settings
| Setting | What it does |
| --- | --- |
| Ball Render Queue Base | Advanced. Changes the balls' render queue, for example to draw balls through walls. You may also need to lower the render queue of your world's materials. |
| Debug Mode | Turns on OpenPutt logging for everyone in the instance. Useful when chasing a bug, but leave it off in published worlds. |

# Portable menu
The portable menu has its own settings on the PortableMenu object. The most useful are **Hide Distance** and **Hide On Start**.

![Portable menu inspector](images/info/PortableMenu.png)

# Internal References
Everything under **Internal References** and **Local Player Objects** is set up by the prefab. Only change it if you know why.
