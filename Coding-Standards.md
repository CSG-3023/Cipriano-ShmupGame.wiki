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
Maintain consistent coding, naming, and documentation practices throughout development. 
Keep all code readable, maintainable, and organized around clearly defined responsibilities.

| Area | Expectations |
|---|---|
| **Code Standards** | Adhere to the course C# coding standards. |
| **Code Structure** | Follow the Single Responsibility Principle (SRP). Each class and method should have one clear purpose and responsibility. |
| **Code Readability** | Write clear, readable code using meaningful names, consistent formatting, and straightforward logic. Avoid unnecessarily complex solutions. |
| **Class Size** | Keep classes at a manageable size. As a general guideline, aim for approximately 300–500 lines per class. If a class exceeds this range, consider refactoring it into multiple classes with clearly defined responsibilities. This is a guideline, not a strict limit. |
| **Method Size** | Keep methods focused and manageable. If a method becomes excessively long or difficult to follow, consider breaking it into smaller methods, each with a clear purpose. |
| **Magic Numbers** | Avoid magic numbers. Define numeric values as named variables, properties, or constants when they represent a value or calculation. |
| **Script Template** | Use the CSG script template for all new scripts. |
| **Documentation Comments** | Every class must include a documentation comment describing its purpose. Fields and properties should be documented as appropriate. |
| **Method Documentation** | Every public method must include an XML documentation comment explaining its purpose and use. |
| **Inline Comments** | Add comments to clarify non-obvious logic. Comments should explain why something is done when the code itself does not make it clear. |
| **Component Design** | Modular components should provide focused, reusable functionality with a clearly defined responsibility. |
| **Behavioral Design** | Behavioral classes should define game-specific functionality and coordinate components when appropriate. |
| **Version Control** | Use GitHub throughout development to track and manage project changes. |
| **Branches** | Use separate working branches to organize development work. Follow the project branch naming conventions. |
| **Commits** | Use meaningful commit messages that describe the changes made. Follow the project commit message conventions. |
| **Testing** | Test functionality throughout development, including normal use cases and edge cases. Resolve known issues before merging completed work. |
| **Merging** | Submit completed work through a Pull Request. Test and review changes before merging them into the `main` branch. |

--- 

## 🧩 SOLID Design Principles

SOLID is a set of five object-oriented design principles that help create maintainable, reusable, and flexible code. Apply these principles when designing classes, components, and systems.

| Principle | Description | Implementation |
|---|---|---|
| **`S`ingle Responsibility Principle (SRP)** | A class should have one clear responsibility. | Separate unrelated functionality into different classes. For example, a `Health` component should manage health, while a `HealthBar` component handles its visual representation. |
| **`O`pen/Closed Principle (OCP)** | Classes should be open for extension but closed for modification. | Design systems so new functionality can be added without repeatedly changing existing code. Use interfaces, inheritance, composition, or other appropriate patterns. |
| **`L`iskov Substitution Principle (LSP)** | A derived class should be usable wherever its base class is expected without breaking functionality. | Ensure derived classes honor the expected behavior of their base classes. Avoid inheritance relationships that create unexpected behavior. |
| **`I`nterface Segregation Principle (ISP)** | Classes should not be forced to implement functionality they do not need. | Use smaller, focused interfaces instead of large interfaces that require unrelated methods. |
| **`D`ependency Inversion Principle (DIP)** | High-level systems should depend on abstractions rather than specific implementations. | Use interfaces or abstract classes to reduce direct dependencies between systems and make components easier to replace, test, and reuse. |
