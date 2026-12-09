# Soldier Slingshot Game (Slingshot Combat)

A 2D physics-based slingshot game for Android, built in Unity as a prototype while studying at the University of Sunderland.

## What it is

A small mobile game prototype (product name in Unity: "Slingshot Combat") in which the player uses a slingshot to launch projectiles at an enemy soldier made of separate body parts. It was built in Unity for Android and integrates Google Play Games Services for sign-in, achievements and leaderboards.

## What it does / features

- **Slingshot mechanic**: drag the projectile away from its anchor (limited to a maximum drag distance) and release it; a `SpringJoint2D` launches it using 2D physics. After a shot, the next projectile becomes active.
- **Destructible enemy**: the enemy is made of several body parts. A part is destroyed when it is hit hard enough (collision velocity above a threshold), spawning a death effect and vibrating the device.
- **Scoring and win condition**: the score is the number of destroyed body parts. Destroying every part shows a win panel; running out of projectiles restarts the level.
- **Two levels**: a summer level and a winter level, chosen from a level-selection panel in the main menu.
- **Menu and pause UI**: main menu with play, sign-in/sign-out, achievements and leaderboard buttons; in-game pause, resume, return to menu and quit.
- **Google Play Games Services**: automatic sign-in on first launch, achievements (e.g. "First Spark" for the first destroyed body part, "Full Body" for destroying the whole enemy), leaderboard score posting, and the built-in achievements/leaderboard UIs.

## Tech stack

- Unity 2020.1.4f1 (C#)
- Unity 2D physics (`Rigidbody2D`, `SpringJoint2D`), uGUI and TextMesh Pro
- Google Play Games plugin for Unity, with the External Dependency Manager
- Target platform: Android (a signed Android App Bundle, `com.emanuelg.slingshotcombatAAB.aab`, is committed at the repo root)
- Third-party assets in `Assets/` include Unity particle effect examples and a "Game GUI" UI pack

## Project structure

- `Assets/Scripts/`: gameplay scripts (`Ball.cs`, `Enemy.cs`, `EnemyManager.cs`, `UIManager.cs`, `Scenemanagement.cs`) and Google Play Games integration (`GooglePlayGamesServices.cs`, `GooglePlayServices/`)
- `Assets/Scenes/`: `MenuScene`, `Gameplay_SummerScene` and `Gameplay_WinterScene`, the scenes in the build, in that order
- `Assets/SlingshotSoldier/GPGSIds.cs`: generated Google Play Games resource IDs

## Getting started

1. Install [Git LFS](https://git-lfs.com/) before cloning. Image assets are stored with LFS.
2. Clone the repository and open the folder in Unity Hub using Unity **2020.1.4f1** (newer versions may need the project upgraded).
3. Open `Assets/Scenes/MenuScene.unity` and press Play to run in the editor. Google Play Games sign-in, achievements and leaderboards only work in an Android build that is set up with a matching Play Console configuration.
4. To build for Android, switch the platform to Android in **File > Build Settings** and build.

## Project timeline

- Started: 2021-02-15
- Last updated: 2021-05-31
