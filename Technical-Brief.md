# SHMUP Game - Technical Brief

## Overview

This document defines the technical requirements for the SHMUP game. The goal is to create a **playable, fast-paced arcade shooter** in which players move, shoot projectiles, avoid enemy attacks, and use environmental cover to survive and earn points.

The game should include these connected gameplay systems:

- **Player:** Move and shoot using responsive controls.
- **Enemies:** Move, attack, and challenge the player.
- **Environmental Cover:** Block incoming projectiles and provide protection.
- **Game Systems:** Track health, time, score, and high score, with clear HUD feedback.

---

## Game Engine & Development Tools

Use the following tools to develop, test, and manage the project.

- **Unity 6.3.6f1:** Game engine
- **Universal Render Pipeline (URP):** Rendering pipeline
- **C#:** Gameplay programming and reusable components
- **Git:** Version control and project collaboration
- **Visual Studio or JetBrains Rider:** Scripting and debugging
- **Blender (Optional):** Custom 3D asset creation

---

## Required Software & Dependencies

Install or use the following software, packages, and provided resources.

### Development Requirements

- Unity Hub and the required Unity Editor version
- Git client (GitHub Desktop recommended)
- Visual Studio or JetBrains Rider
- Modern desktop web browser for testing the WebGL build

### Unity Packages & Provided Resources

- **Unity New Input System:** Required for player input.
- **Unity UI or UI Toolkit:** Use either framework to implement the user interface.
- **Provided Player Controller:** Use the supplied controller, which is built with the Unity New Input System and includes movement boundaries.
- **[Simple Hierarchy Folders](https://github.com/ProfessorAkram/SimpleUnityHierarchyFolder):** Use to organize assets, prefabs, and scripts in the Unity Hierarchy.

---

## Player Controls

The game targets **PC browsers using Unity WebGL**. Keyboard and mouse controls are required. Gamepad support is optional.

### Input Controls

**Keyboard & Mouse (Required)**

- **WASD / Arrow Keys:** Move
- **Spacebar / Left Mouse Click:** Fire projectile
- **Escape / P:** Pause or open menu

**Controller Support (Optional)**

- **Left Stick:** Move
- **South Face Button:** Fire projectile
- **Menu Button:** Pause or open menu

### Movement & Input Requirements

- Player movement must remain within the playable screen boundaries.
- Controls must respond consistently during gameplay.
- Test the controls in the published WebGL build to confirm they work in the browser.

---

## Resolution & User Interface

The game targets a **16:9 aspect ratio** and should remain playable across common desktop browser window sizes.

### Target Resolutions

- **1280 × 720:** Minimum target
- **1920 × 1080:** Standard target

The game should adapt to different browser window sizes without stretching gameplay elements or making the playable area difficult to navigate.

### UI Framework & Scaling

The user interface may be implemented using **Unity UI (Canvas)** or **Unity UI Toolkit**. Regardless of the framework, all interface elements must be readable and provide clear feedback during gameplay.

**Required HUD Information**

- Current score
- Saved high score
- Remaining round time
- Player health
- Ammunition count
- Clear feedback for hits, damage, pickups, and game outcomes

**Readability Requirements**

- HUD information must remain readable at **720p**.
- Important information must not overlap or become clipped.
- Health, score, and timer must be easy to recognize during fast-paced gameplay.
- Victory and defeat states must be clearly communicated.

---

## Performance Targets

The game should maintain responsive gameplay when multiple enemies and projectiles are active.

- **Target Frame Rate:** 60 FPS on a typical mid-range PC.
- **Platform:** Unity WebGL, playable directly in a desktop browser.

### Performance Requirements

- **Object Pooling:** Reuse frequently spawned objects, such as projectiles and enemies, instead of repeatedly creating and destroying them.
- **Physics Layer Matrix:** Configure Unity's Layer Collision Matrix to prevent unnecessary collision checks between layers that do not need to interact.
- **Efficient Collisions:** Use appropriate colliders and collision or trigger detection for gameplay interactions.
- **Controlled Spawning:** Limit active enemies and projectiles to help maintain a stable frame rate.

Gameplay should remain responsive, with reliable collisions and clearly readable projectile patterns.

---

## Technical Requirements

The prototype must demonstrate the following gameplay systems and programming techniques.

| System | Requirement |
|---|---|
| **Player Controller** | Use the provided player controller with the Unity New Input System and constrained movement boundaries. |
| **Object Pooling** | Implement at least one reusable object pool to spawn and reuse projectiles or enemies. |
| **Physics & Cover** | Use Rigidbody collisions and/or triggers to handle projectile impacts, environmental cover, and pickups as appropriate. |
| **Collision Layers** | Configure the Layer Collision Matrix to prevent unnecessary interactions between game objects. |
| **High Score Persistence** | Save and load the high score across game sessions. For example, use `PlayerPrefs.GetInt("HighScore")` and the corresponding save functionality. |
| **Reusable Components** | Create at least **two original, reusable components** that provide specific functionality and can be attached to different game objects. Examples include `HealthComponent`, `MoveTowardsTarget`, and `TrackTarget`. |
| **Behavioral Classes** | Create at least **two classes** that define gameplay entities and their behaviors, such as `Enemy`, `Projectile`, or `PlayerCharacter`. |
| **Event-Driven Architecture** | Use C# delegates or events to communicate between the Game Manager and UI, reducing direct dependencies between systems. |

The required systems should work together to support the playable prototype. Focus on functional gameplay, clear organization, and reusable code rather than unnecessary complexity.

---

## WebGL Testing

Before submitting the prototype:

- Test the published WebGL build in a desktop browser.
- Verify that movement, shooting, collisions, pickups, and game outcomes work correctly.
- Confirm that the HUD is readable at the target resolution.
- Check that the game maintains responsive performance during enemy waves.
- Verify that the high score persists between game sessions.