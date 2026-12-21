Every colour on the scoreboards, the desktop/mobile HUD, the VR palm menu and the notification popups comes from one **palette**. Change the palette to re-theme all of them at once.

# Finding the palette
The palette is on the **Palette** object inside the OpenPutt prefab. Select it to see the palette inspector.

# Using a preset
1. Pick a theme from the **Preset** dropdown and click **Load**. This only fills in the colours.
2. Click **Apply Palette To Scene** to see them.

The presets are Nord (the default), Dracula, Gruvbox Dark, Solarized Light, Arctic, Candy, Green, Chalkboard, Ocean, Cyber, Synthwave, Terminal, Halloween and Christmas. Load one as a starting point, then tweak any colour you like.

**Colour changes aren't applied straight away.** Press **Apply Palette To Scene** after editing to see them. The palette is also applied automatically when you build or upload the world, so the uploaded world always matches.

# What each colour is for
The names follow Material Design: a colour and an **On** colour, which is the text or icons drawn on top of it. Keep each pair readable against each other.

| Colour | Used for |
| --- | --- |
| Surface | Scoreboard backgrounds, the putter box on the HUD |
| Surface Container Low | The top row of the scoreboard (hole numbers) |
| Surface Container | The par row |
| Surface Container High | Unselected tabs and the tab bar |
| Surface Container Highest / Surface Bright | Player rows, alternating |
| On Surface | Text and icons on all of the above |
| Surface Variant / On Surface Variant | HUD and palm menu buttons and info boxes, notification popups |
| Primary / On Primary | The current hole column and the selected tab |
| Secondary | Slider fills |
| Tertiary | Header text |
| Success / On Success | Under par scores, the Cancel button on reset |
| Success Container / On Success Container | On par scores |
| Error / On Error | Over par scores, the Confirm button on reset |
| Warning / On Warning | Warnings, like the update notice and Reset Game |
| Inverse Surface / Inverse On Surface | Text input boxes |

# Frames, borders and shape
| Setting | What it does |
| --- | --- |
| Frame | Colour of the 3D frame around the scoreboards and portable menu. |
| Frame Glow | How much the frame glows in the dark. 0 = none, 1 = glows at its full colour. |
| Outline | Border colour on the scoreboard UI. |
| Outline Variant | Border colour on the HUD, palm menu and notifications. |
| Corner Radius Scale | Makes rounded corners rounder or squarer. 0 = square, 1 = normal. |
| Border Width Scale | Makes borders thicker or thinner. 0 = no borders, 1 = normal. |

Frames and borders live on materials. The palette doesn't edit OpenPutt's own materials; it makes themed copies in `Assets/OpenPuttPalette/<scene name>/` and points your scene at them. Commit that folder with your world. If your palette matches the defaults, no copies are made.

# Theming your own UI
Add an **OpenPutt Palette Role** component to any UI Image or Text and pick a colour. It'll follow the palette whenever it's applied. **Opacity** lets you use a see-through version of the colour.

The Role component is editor-only and is removed from builds, so it costs nothing in-game.
