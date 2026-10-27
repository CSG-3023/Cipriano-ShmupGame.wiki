## Overview

This document defines the technical requirements for the SHMUP game. The goal is to create a **playable, fast-paced arcade shooter** in which players move, shoot projectiles, avoid enemy attacks, and use environmental cover to survive and earn points.

The game should include these connected gameplay systems:

- **Player:** Move and shoot using responsive controls.
- **Enemies:** Move, attack, and challenge the player.
- **Environmental Cover:** Block incoming projectiles and provide protection.
- **Game Systems:** Track health, time, score, and high score, with clear HUD feedback.

---

## Game Engine & Development Tools

The following toolchain prioritizes accessibility while supporting modular gameplay development and optimized WebGL deployment. All systems should use the specified Unity frameworks to ensure consistency, maintainability, and compatibility across the project.

- **Unity 6.3.22f1** game engine
- **Universal Render Pipeline (URP)** for optimized rendering
- **Unity UI Toolkit** for all UI implementation
- **Unity New Input System** for all player input handling
- **C# scripting** for gameplay systems and reusable components
- **Git-based version control** to support collaborative development
- **Visual Studio or Rider** for scripting and debugging
- **Blender** for optional custom 3D asset creation

---

## Player Controls

The game is designed primarily for **PC browsers using Unity WebGL**. Controls should support keyboard and mouse input, with optional gamepad support where implemented.

### Input Philosophy

Input is designed around **immediate, responsive arcade controls**. Players must be able to move, aim or direct their shots, and react to incoming attacks without unnecessary input complexity.

Movement should remain within the playable screen boundaries. Shooting should provide clear, consistent feedback, allowing players to understand when projectiles are fired and how they interact with enemies and environmental cover.

### Input Controls

- **Keyboard & Mouse (Primary)**
  - WASD / Arrow Keys: Move
  - Spacebar / Left Mouse Click: Fire projectile
  - Escape / P: Pause or open menu

- **Controller Support (Optional)**
  - Left stick: Move
  - South face button: Fire projectile
  - Menu button: Pause or open menu

Controls must be tested in the published WebGL build to ensure consistent behavior in the browser.

---

## Resolution

The game targets a **16:9 aspect ratio** for consistent gameplay presentation across desktop browser windows.

**Supported Resolutions:**

- **1280 × 720** (minimum target)
- **1920 × 1080** (standard target)

The game should adapt to different browser window sizes without stretching gameplay elements, hiding essential HUD information, or making the playable area difficult to navigate.

### UI Framework & Scaling

The user interface may be implemented using **Unity UI (Canvas)** or **Unity UI Toolkit**. Regardless of the framework, the UI must be readable and provide clear feedback during gameplay.

**Required HUD Information:**

- Current score
- Saved high score
- Remaining round time
- Player health
- Ammunition Count
- Clear feedback for hits, damage, pickups, and game outcomes

**Scaling Considerations:**

- HUD information must remain readable at **720p**.
- Important information must not overlap or become clipped.
- Health, score, and timer should be easy to recognize during fast-paced gameplay.
- Victory and defeat states must be clearly communicated.

---

## Performance Targets

The game should run smoothly during fast-paced gameplay, even when multiple enemies and projectiles are active.

- **Target Frame Rate:** 60 FPS on a typical mid-range PC.
- **Platform:** Unity WebGL, playable directly in a desktop browser.

**Performance Requirements:**
- **Object Pooling:** Reuse frequently spawned objects, such as projectiles and enemies, instead of repeatedly creating and destroying them.
- **Physics Layer Matrix:** Configure Unity's Layer Collision Matrix to prevent unnecessary collisions between layers that do not need to interact.
- **Efficient Collisions:** Use appropriate colliders and collision or trigger detection for projectiles, enemies, pickups, and environmental cover.
- **Controlled Spawning:** Limit the number of active enemies and projectiles to help maintain a stable frame rate.

Gameplay should remain responsive, with reliable collisions and clearly readable projectile patterns.

---

## Required Software / Hardware Dependencies

### Development Requirements

- Unity Hub + Unity Editor (**Unity 6.3.6f1**)
- Git client (GitHub Desktop recommended)
- IDE: Visual Studio or JetBrains Rider
- Modern desktop web browser for testing the WebGL build

**Unity Package Dependencies** (must be installed or included as specified for the project to function correctly):

- **Unity UI Toolkit** – for all UI implementation
- **Unity New Input System** – for player input handling
- **Player Controller framework** – the provided controller using the Unity New Input System
- **[Simple Hierarchy Folders](https://github.com/ProfessorAkram/SimpleUnityHierarchyFolder)** – for consistent organization of assets, prefabs, and scripts

These packages and templates provide standardized systems that support collaboration, maintainability, and rapid prototyping.

---

### Minimum Player Hardware

- **CPU:** Intel i5 / AMD Ryzen 5 equivalent
- **RAM:** 8 GB
- **GPU:** Integrated graphics or equivalent
- **Storage:** Depends on the browser cache and WebGL build size

The game should remain accessible on typical student and home computers without requiring high-end hardware.

---

## Technical Gameplay Requirements

The prototype must demonstrate the following technical systems:

- **Player Controller:** Responsive movement using the provided controller and Unity New Input System.
- **Projectile System:** Projectiles spawn from an object pool, travel in the firing direction, and interact with targets through collision or trigger detection.
- **Enemy Behaviors:** Enemies move and attack using defined behavioral logic.
- **Environmental Cover:** Physical objects block, absorb, or deflect incoming projectiles as appropriate to the game's design.
- **Pickups:** Health or ammunition pickups provide functional benefits when collected, as applicable to the implementation.
- **Object Pooling:** At least one reusable pooling system manages frequently spawned objects.
- **Score & High Score:** The game tracks the current score and saves the high score across play sessions.
- **Round Timer & Game States:** A two-minute round timer determines victory when time expires, while player health reaching zero triggers defeat.
- **Modular Components:** At least two original reusable components provide functionality that can be attached to different game objects.
- **Behavioral Classes:** Gameplay entities such as the player, enemies, and projectiles define their own relevant properties and behaviors.
- **Event-Driven Architecture:** The Game Manager and UI communicate through C# delegates or events to reduce unnecessary dependencies.

The primary grading emphasis is on **functional gameplay mechanics, modular programming, and a playable WebGL prototype**, rather than final visual polish or narrative complexity.