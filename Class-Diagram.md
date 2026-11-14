# 🔫 Cornered - Class Diagram

The class diagram provides a visual representation of the game's code structure, including the primary classes and their relationships.

## Code Structure

![Cornered Class Diagram](Cornered_ClassDiagram.png)

### Reusable Components
Focused pieces of functionality shared by different game objects.

| Class | Used By | Responsibility |
|---|---|---|
| `Health` | Player, Enemies | Tracks health and raises `HealthChanged` and `Died` events. |
| `Shooter` | Player Gun, Enemy Gun | Fires pooled projectiles with a cooldown; optionally spends `Ammo`. |
| `Ammo` | Player Gun | Magazines, reloading, and the `AmmoChanged` event. |
| `CharacterBody` | Player | Moves and turns a Rigidbody on the floor. |
| `ChaseMovement` | Enemies | Moves an enemy toward a target with a NavMeshAgent. |
| `PickupDropper` | Enemies | Has a chance to drop a pickup when the object dies. |

### Behavioral Classes
Classes that define game entities and coordinate components.

| Class | Responsibility |
|---|---|
| `PlayerBrain` | Reads input and directs the body, shooter, and ammo. |
| `EnemyBrain` | Picks a random enemy type and firing behavior, chases, aims in 45° steps, and fires. |
| `Projectile` | Travels forward, damages any `Health` it hits, and returns to its pool. |
| `FiringBehavior` → `ContinuousFire` | Abstract firing pattern, so new attack types can be added without changing `EnemyBrain`. |
| `Pickup` → `HealthPickup`, `AmmoPickup` | Abstract pickup that only disappears when its effect is used. |

### Managers & UI

| Class | Responsibility |
|---|---|
| `GameManager` | Runs the 2-minute timer, score, and PlayerPrefs high score; ends the round in Victory or Defeat. |
| `EnemySpawner` | Spawns enemies from an object pool along the top or bottom wall. |
| `HUD` | Listens to `GameManager`, `Health`, and `Ammo` events to update the on-screen text. |
| `EndScreen` | Shows the result, score, and high score; Play Again and Main Menu buttons. |
| `Pause` | Toggles `Time.timeScale` and player control with Esc / P. |

### Key Relationships
* **Events:** `GameManager` → `HUD` (time, score, high score) and `Health` / `Ammo` → `HUD`, so the UI never polls game systems.
* **Object Pools:** `Shooter` pools `Projectile`s, and `EnemySpawner` pools `EnemyBrain`s.
* **Inheritance:** `ContinuousFire` extends `FiringBehavior`; `HealthPickup` and `AmmoPickup` extend `Pickup`.
