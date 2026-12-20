# Tilt Maze (Labyrinthe à bascule)

A 3D tilting-maze game made with **Unity 6** and **C#**.
You do not move the ball: you tilt the board, and gravity rolls the ball through the maze.
Avoid the holes, reach the goal, and beat your best time.

**Authors:** NAME 1, NAME 2
**Course:** C# for Unity - ENSAM Casablanca, 2026-2027
**Unity version:** 6000.3 (Unity 6.3 LTS) - Built-In Render Pipeline - Input System package

---

## How to open the project

1. Install Unity Hub and Unity **6000.3.x** (the project was made with 6000.3.28f1).
2. Unity Hub > **Add** > **Add project from disk** > select the project folder (the one containing `Assets`, `Packages` and `ProjectSettings`).
3. Open the project. The first opening is slow: Unity rebuilds its `Library` folder.
4. Open `Assets/Scenes/Menu` and press **Play**.

If TextMeshPro asks for its essentials, click **Import TMP Essentials**.

## Controls

| Action              | Keyboard | Gamepad    |
|---------------------|----------|------------|
| Tilt the board      | W A S D  | Left stick |
| Pause / resume      | Esc      | Start      |
| Restart the level   | R        | -          |

Maximum tilt: **15 degrees** on each axis.
Menus are used with the mouse.

## How to play

1. Click **Jouer** in the main menu.
2. Tilt the board to roll the ball through the maze to the green **goal**.
3. Touch a **checkpoint** to save your position.
4. If the ball falls into a **hole** (or off the board), it goes back to the last checkpoint. Falls are counted.
5. Collect the **gems** if you can (optional).
6. At the goal, the timer stops and an end panel shows your time, falls, gems and best time.
7. Finish the 3 levels, then you return to the menu.

The best time of each level is saved on your computer and shown in the main menu.

## Levels

| Level  | Description |
|--------|-------------|
| Level1 | Introduction maze with 3 holes, 2 checkpoints and a spinning bar in a side room. |
| Level2 | Zigzag corridors with a moving wall and more holes. |
| Level3 | Spiral towards the centre, with a spinning bar around the goal. |

## Features

- Main menu with best times, volume slider, animated background, "reset records" button.
- 3 playable levels (Level1, Level2, Level3).
- Board tilted with keyboard **and** gamepad (Input System, action `Tilt`), limited to 15 degrees.
- Ball driven by the physics engine (Rigidbody, Physics Material, continuous collision detection).
- Holes, fall zone and checkpoints (respawn position stored in the board's local space).
- Goal with end-of-level panel; per-level timer and fall counter.
- Best time per level saved with `PlayerPrefs`; total time and falls for the whole run.
- Pause menu (Resume / Restart / Quit to menu) using `Time.timeScale`.
- Sound effects (checkpoint, fall, win, gem, button click, rolling) and background music.
- Extras: collectible gems, spinning bar, moving wall, ice and mud zones (Physics Materials).

## Project structure

```
Assets/
  Scenes/    Menu, Level1, Level2, Level3
  Scripts/   C# scripts (see below)
  Materials/ materials and physics materials
  Audio/     sound effects and music
  UI/        menu background image
Packages/
ProjectSettings/
```

## Scripts

| Script | Attached to | Role |
|--------|-------------|------|
| `BoardTilt` | Board | Reads the `Tilt` action and rotates the board (max 15 degrees) in `FixedUpdate`. |
| `BallRespawn` | Ball | Remembers the last checkpoint and puts the ball back there; counts falls; plays sounds. |
| `CheckpointTrigger` | Each checkpoint | Tells `BallRespawn` that a checkpoint was reached. |
| `HoleTrigger` | Each hole and the fall zone | Sends the ball back to the last checkpoint. |
| `GoalTrigger` | Goal | Tells the `GameManager` that the level is finished. |
| `GameManager` | GameManager (one per level) | Timer, falls, gems, best time, end panel, next level. |
| `GameData` | (static class) | Total time/falls between scenes, time formatting, record keys. |
| `PauseMenu` | PauseManager | Pause (Esc / Start), restart (R), resume, quit to menu. |
| `MainMenu` | MenuManager | Play, quit, show and reset best times. |
| `Gem` | Each gem | Spins; collected when the ball touches it. |
| `Spinner` | Spinning bar | Rotates a kinematic Rigidbody. |
| `MovingWall` | Moving wall | Moves a kinematic Rigidbody back and forth. |
| `BallRollSound` | RollSound (child of Ball) | Rolling sound volume and pitch depend on ball speed. |
| `UIButtonSounds` | Canvas | Click sound for every button. |
| `VolumeSlider` | Volume slider (Menu) | Sets and saves the global volume. |
| `MenuBoardDemo` | MenuBoard (Menu) | Animated board in the menu background. |
| `TitlePulse` | Menu title | Small pulsing animation. |

## Known bugs / limitations

> Write here what you **really** observed while testing. Example lines:

- (e.g. the ball may vibrate a little near the moving wall)
- The ball is a child of the Board, so small vibrations are possible.
- Best times are stored locally with `PlayerPrefs` (not secure, not shared).
- Menus work with the mouse only; the gamepad only handles tilt and pause.
- (add anything that failed in the test table)

## Tests

All test points (what was tested, expected result, OK / KO and an explanation when KO) are in the filled test table delivered with this project (`test_points.pdf`).

## Credits

- Game design and code: NAME 1, NAME 2 (based on the course project "Labyrinthe à bascule").
- Sound effects, music and menu background: generated for this project.
- Built with Unity 6, Input System and TextMeshPro.
