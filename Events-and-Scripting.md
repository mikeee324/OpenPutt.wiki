To run your own Udon code when something happens in OpenPutt (a hole-in-one, a course start, a ball hit), make an UdonSharp script that inherits from `OpenPuttEventListener` and override the events you need.

```csharp
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;
using dev.mikeee324.OpenPutt;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class HoleInOneConfetti : OpenPuttEventListener
{
    public ParticleSystem confetti;

    public override void OnPlayerFinishCourse(VRCPlayerApi player, CourseManager course, CourseHole hole, int score, int scoreRelativeToPar, int totalHits)
    {
        if (totalHits == 1)
            confetti.Play();
    }
}
```

Put the script on any object in the scene. It's registered with OpenPutt automatically when you build. You can also set the **Open Putt** field yourself to be safe.

To add or remove a listener at runtime (for example on a spawned object), call `openPutt._RegisterEventListener(this)` and `openPutt._DeregisterEventListener(this)`.

# Events
"Local only" events fire only on the machine of the player they're about. "All players" events fire for everyone in the instance.

| Event | Fires for | When |
| --- | --- | --- |
| `OnPlayerInitialised(player, playerManager)` | Local only | OpenPutt has finished setting up the player. Also fires straight away for listeners registered after that. |
| `OnPlayerBallHit(player, speed)` | Local only | The player hits their ball. `speed` is the ball's speed after the hit. |
| `OnPlayerBallStartedMoving(player)` | Local only | The ball starts moving for any reason, not just hits. |
| `OnPlayerBallStopped(player)` | Local only | The ball comes to rest. |
| `OnPlayerStartCourse(player, course)` | All players | A player starts a course. |
| `OnPlayerStartCourseBlocked(player, course, previousState)` | Local only | A player tries to start a course they've already finished or skipped, and it isn't replayable. |
| `OnPlayerFinishCourse(player, course, hole, score, scoreRelativeToPar, totalHits)` | All players | A player finishes a course. |
| `OnPlayerHitCourseMaxScore(player, course)` | All players | A player reaches the course's Max Score. |
| `OnPlayerScoreReset(player)` | Local only | A player resets their scores. |
| `OnPlayerClubTypeChanged(player, newClubType)` | All players | A player switches club. |
| `OnPlayerHandednessChanged(player, newHand)` | All players | A player switches which hand they use. |

# Tips
- Check `player.isLocal` in "All players" events if your effect should only happen for the player involved, such as a sound in their ears or an achievement.
- Don't edit OpenPutt's scripts to add behaviour. Use a listener, so your changes survive updates.
- For a simple "call this method when clicked", use the **Interact Forwarder** utility instead of writing a script.
