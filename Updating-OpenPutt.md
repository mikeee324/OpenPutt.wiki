# Checking for updates
The Setup Helper's **Check for Updates** button compares your version with the latest GitHub release. The [Releases page](https://github.com/mikeee324/OpenPutt/releases) lists what changed in each version.

# Updating
1. Back up your project, or commit it if you use version control.
2. Close Unity.
3. In VCC, open your project's **Manage Project** page and update **OpenPutt** to the new version.
4. Open the project and your scene.
5. Open the Setup Helper and fix anything it warns about. Click **Rebuild Scoreboards** even if it doesn't ask, as the scoreboard prefabs may have changed.
6. Test with **Build & Test** before uploading.

# Things to know
- Don't edit files inside `Packages/OpenPutt`. Updates overwrite them. To change a prefab, make a prefab variant in `Assets`. To add behaviour, use an [event listener](Events-and-Scripting).
- Re-import the samples (**OpenPutt > Import Samples**) after updating if you want the latest widget prefabs. Imported samples don't update on their own.
- OpenPutt is in beta, so settings are sometimes renamed or reworked between versions. Old values are carried over where possible. For example, **Floor Objects** became **Floor Colliders** and converts itself automatically. Check the release notes for anything that needs doing by hand.
