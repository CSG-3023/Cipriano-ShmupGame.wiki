# 📝 SHMUP Game - Game Brief

> [!Note]
> This Game Brief is an extension of the **[Concept Document](Concept-Document)**. Review the Concept Document and **[Player Persona(s)](Player-Persona)** before beginning development.

## Game Level Requirements

The prototype consists of **one playable level** designed around a timed survival run that provides approximately **1–2 minutes of fast-paced arcade gameplay**.

The level will:

* Introduce responsive player movement, directional shooting, and tactical cover positioning.
* Feature a **2-Minute Round Timer** that counts down to victory during active play.
* Present waves of enemies with distinct attack and movement patterns.
* Provide interactive pickups (health, ammo) to reward positioning and resource management.
* Feature physical environmental cover that blocks or absorbs incoming projectiles.
* Display high-contrast HUD feedback for score, high score, remaining time, player health, and ammo levels.
* Track and persist the **High Score** across playthroughs.
* Establish clear completion states: **Victory** (surviving until the timer reaches 0:00) or **Defeat** (player health reaches zero before time expires).
* Transition to an End Scene displaying final score performance alongside the saved High Score.

## Game Objects

The level will contain interactive objects and systems that support the core action gameplay loop.

| Object Type | Purpose |
|---|---|
| Player | Provides responsive movement, shooting capabilities, health tracking, and collision detection. |
| Projectiles | Spawn from an object pool and move in the firing direction. Player and enemy projectiles interact with other objects through collision or trigger detection. |
| Enemies | Spawn periodically, move along defined trajectories, fire projectiles, and award points when destroyed. |
| Pickups / Interactables | Restore player health or replenish ammunition when collected by the player. |
| Environmental Cover | Uses physics and collisions to block, absorb, or deflect incoming player and enemy fire. |
| Game Manager | Manages the round timer, calculates score, updates and persists the High Score, tracks player state, and triggers scene transitions. |
| UI / HUD Manager | Communicates with game systems to display live score, high score, countdown timer, health bar, ammo count, and hit feedback. |

Specific objects, behaviors, and visual presentation may be adapted to support the game's premise, theme, and intended player experience, provided all required mechanics and technical systems are implemented.

## Game Controls

The game will utilize the provided **Player Controller** framework using the **Unity New Input System**.

| Action | Input |
|---|---|
| Move | **WASD** / **Arrow Keys** / **Left Stick** |
| Fire Projectile | **Spacebar** / **Left Mouse Click** / **South Gamepad Button** |
| Pause / Menu | **Escape** / **P** |

Controls must feel immediate and responsive, with player movement constrained within the screen boundaries.

## Game Flow

### Scene Flow

The project consists of three distinct scenes:

| Scene | Purpose |
|---|---|
| **Main Menu** | Provides game start options, control instructions, and displays the current overall High Score. The Main Menu is provided as a package and must be included in the project. |
| **Level 01** | Contains the 2-minute timed playable SHMUP action run. |
| **End Scene** | Displays the final round score, saved High Score, whether a new High Score was set, the game outcome (Victory / Defeat), and options to restart or return to the Main Menu. |

> [!Note]
> The **Main Menu** will be provided as a package. Its design and functionality are outside the scope of this Game Design Challenge.

### Gameplay Flow

1. **Deploy:** The player enters Level 01 with full health, initial ammunition, and a running 2-minute round timer.
2. **Engage & Dodge:** Enemies spawn through the Object Pooler. The player navigates the play area, dodges attacks, and fires back to build their score.
3. **Take Cover:** The player uses environmental physics obstacles to block incoming projectile attacks.
4. **Resupply:** The player collects health and ammunition pickups spawned by destroyed enemies or periodic timers.
5. **Score & Survive:** The player defeats enemy waves to build their score while managing health before time expires.
6. **Resolve:** The Game Manager detects the timer reaching zero (Victory) or player health reaching zero (Defeat), updates the High Score record, and transitions to the End Scene.

## Technical Requirements

The prototype will demonstrate the following technical systems:

| System | Requirement |
|---|---|
| Player Controller | Provided player controller using the Unity New Input System with constrained movement boundaries. |
| Object Pooling System | At least one reusable Object Pooler for efficiently spawning and reusing projectiles and enemies. |
| Physics & Cover | Rigidbody collisions and triggers used to handle projectile impacts, cover interactions, and pickup triggers. |
| High Score Persistence | Save and load system (e.g., `PlayerPrefs.GetInt("HighScore")`) to track and compare top performance across game sessions. |
| Modular Components | At least **two original reusable modular components** that provide specific functionality and can be attached to different game objects (e.g., `HealthComponent`, `MoveTowardsTarget`, `TrackTarget`). |
| Behavioral Classes | At least **two behavioral classes** defining unique entities (e.g., `Enemy`, `Projectile`, `PlayerCharacter`). |
| Event-Driven Architecture | Game Manager and UI communicate via C# delegates or events to maintain decoupled code. |