# 📝 Puzzle Game - Game Brief

> [!Note]
> This Game Brief is an extension of the **[Concept Document](Concept-Document)**. Review the Concept Document and **[Player Persona(s)](Player-Persona)** before beginning development.

## Game Level Requirements

The prototype consists of **one playable level** designed to demonstrate the core puzzle mechanic and provide approximately **30 seconds of playable puzzle gameplay**.

The level will:

* Introduce the central puzzle mechanic through gameplay.
* Provide opportunities for **experimentation and discovery**.
* Require the player to apply what they learn to solve the puzzle.
* Include interactive objects or environmental elements that respond meaningfully to player actions.
* Provide clear feedback about the results of player actions.
* Provide a clear completion state when the puzzle is solved.
* Allow unsuccessful attempts to be retried without unnecessary punishment.
* Establish a clear beginning and end to the gameplay experience.

The puzzle should reward **understanding and application of the game's systems** rather than guessing a predetermined sequence of actions.

## Game Objects

The level will contain interactive objects and systems that support the central puzzle mechanic.

| Object Type           | Purpose                                                                                   |
|-----------------------|-------------------------------------------------------------------------------------------|
| Player                | Provides movement and interaction with the game environment.                              |
| Interactive Objects   | Respond to player actions or interactions.                                                |
| Physics Objects       | Use Rigidbody interactions, collisions, or forces as part of puzzle solutions.            |
| Environmental Objects | Provide obstacles, boundaries, triggers, or other puzzle interactions.                    |
| Puzzle Elements       | Contribute to puzzle progression and provide the conditions required to solve the puzzle. |
| Puzzle Manager        | Monitors puzzle conditions and determines when the puzzle has been completed.             |

Specific objects, behaviors, and visual presentation remain **TBD** and will be determined during development.

## Game Controls

The game will use the provided **player controller** and **Unity New Input System**.

| Action              | Input                           |
| ------------------- | ------------------------------- |
| Move                | **WASD**                        |
| Camera              | **Mouse**                       |
| Physics Interaction | **Player movement / collision** |

Controls should remain simple and consistent, with interactions clearly communicated to the player.

## Game Flow

### Scene Flow

The game will consist of three scenes:

| Scene         | Purpose                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Main Menu** | Provides access to Level 01. The Main Menu will be provided as a package and must be included in the project.           |
| **Level 01**  | Contains the playable physics-based puzzle experience.                                                                  |
| **End Scene** | Communicates successful completion of the puzzle and provides an option to return to the Main Menu or restart Level 01. |

> [!Note]
> The **Main Menu** will be provided as a package. Its design and functionality are outside the scope of this Game Design Challenge.

### Gameplay Flow

1. **Explore:** The player enters Level 01 and explores the environment to understand the available objects and space.
2. **Experiment:** The player interacts with physics-based objects and experiments with different actions.
3. **Observe:** The player observes how objects and systems respond to their actions.
4. **Discover:** The player identifies relationships between objects and begins to understand the puzzle's underlying system.
5. **Solve:** The player applies what they have learned to satisfy the puzzle conditions.
6. **Complete:** The Puzzle Manager detects that the required conditions have been met and transitions the game to the End Scene.


## Technical Requirements

The prototype will demonstrate the following technical systems:

| System              | Requirement                                                                          |
| ------------------- | ------------------------------------------------------------------------------------ |
| Player Controller   | Provided player controller using the Unity New Input System.                         |
| Puzzle Mechanic     | A central mechanic that supports experimentation and problem-solving.                |
| Physics             | Rigidbody interactions, collisions, or triggers used meaningfully within the puzzle. |
| Interactive Objects | Objects that respond to player actions or interactions with other objects.           |
| Modular Components  | At least **two original reusable modular components** with specific functionality.   |
| Behavioral Classes  | At least **two behavioral classes** defining functionality for specific gam          |