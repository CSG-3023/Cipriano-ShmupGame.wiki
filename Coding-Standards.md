## 🏷️ Naming Conventions

Use consistent naming conventions to make scripts easier to identify, organize, and maintain. 

---

### Namespaces

Namespaces organize related classes and should follow the project's folder structure.

- Use `CSG` as the root namespace for shared CSG code.
- Use the project name as the next namespace level when appropriate.
- Add descriptive subnamespaces to group related functionality.
- Match namespace names to their corresponding folder structure.
- Use **PascalCase** for each namespace segment.

**Example:**

`CSG.ProjectName.Gameplay`
`CSG.ProjectName.UI`
`CSG.ProjectName.Audio`

---

### Class Naming Patterns

Class names should communicate the class's purpose and responsibility. 

Use descriptive names and established naming patterns when they accurately represent what the class does.

| Class Role | Responsibility | Example |
|---|---|---|
| Component | Provides a focused, reusable piece of functionality that can be attached to a GameObject. | `Health`, `GroundCheck` |
| Behavior | Defines a specific game behavior or decision-making process. <br> Use the `Behavior` suffix to help distinguish a specialized or reusable behavior from the game entity. | `Enemy`, `Player`, `AIBehavior`, `PatrolBehavior` |
| Controller | Coordinates input or directs the actions of a player, character, or other game entity. | `PlayerController` |
| Manager | Coordinates and manages a collection of related objects or a shared game resource. | `GameManager`, `AudioManager` |
| System | Implements a broader game system or process that coordinates related functionality. | `CombatSystem` |
| Service | Provides a reusable operation or functionality to other classes. | `AudioService`, `SaveService` |
| Factory | Creates and configures objects without requiring the calling class to manage their construction. | `EnemyFactory` |
| Pool | Reuses existing objects instead of repeatedly creating and destroying them. | `EnemyPool` |
| Data | Stores and organizes data associated with a game object, feature, or configuration. | `PlayerData`, `WeaponData` |
| State | Represents a particular state and its associated data or behavior. | `PlayerState`, `AttackState` |
| Command | Encapsulates an action or request so it can be executed, managed, or reversed independently. | `MoveCommand` |
| Interface | Defines a contract that classes must implement. Use the `I` prefix. | `IDamageable`, `IInteractable` |
| Abstract Class | Provides shared functionality or structure for classes that inherit from it. | `CharacterBase` |

**Naming Guidelines:**
- Use PascalCase for class, interface, and namespace names.
- Choose names that clearly communicate the class's purpose.
- Use established naming patterns when they accurately describe the class's responsibility.
- Do not add a suffix simply to identify a class as a C# or Unity script.
- Avoid vague names such as `Helper`, `Handler`, or `Utility` unless their purpose is clearly defined.

**Note:** These are naming patterns, not a list of required class types. Choose a name based on what the class actually does rather than forcing every script into one of these categories.

---

## 🛠️ Coding & Documentation Standards

To simulate a professional studio workflow, we will maintain consistent coding, naming, and documentation.

| Area                       | Expectations                                                                                                                            |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Code Standards**         | Adhere to the course C# coding standards.                                                                                               |
| **Code Structure**         | Each class and method should follow the Single Responsibility Principle and have one clear purpose.                                     |
| **Magic Numbers**          | Avoid magic numbers. Define numeric values as named variables, properties, or constants when they represent a value or calculation.     |
| **Script Template**        | Use the CSG script template for all new scripts.                                                                                        |
| **Documentation Comments** | Every class must include a documentation comment describing its purpose. All fields and properties should be documented as appropriate. |
| **Method Documentation**   | Every public method must include an XML documentation comment explaining its purpose and use.                                           |
| **Inline Comments**        | Add comments to clarify non-obvious logic.                                                                                              |
| **Component Design**       | Modular components should provide reusable functionality with a clear responsibility.                                                   |
| **Behavioral Design**      | Behavioral classes should define game-specific functionality and coordinate components when appropriate.                                |
| **Version Control**        | Use GitHub throughout development.                                                                                                      |
| **Branches**               | Create separate branches for major features, such as `feature/puzzle-logic` or `feature/door-behavior`.                                 |
| **Commits**                | Use meaningful commit messages.                                                                                                         |
| **Merging**                | Test completed features before merging them into the `main` branch.                                                                     |

