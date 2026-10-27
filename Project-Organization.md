# 🗃️ Puzzle Game - Project Organization

The project uses an **asset-based folder structure** for game assets and a **namespace-based structure** for scripts. Follow the structure below when adding new project content.

## Project Assets

Game assets are organized by asset type.
```text
Assets/
├── Audio/
├── Materials/
│   ├── M_Ground
│   └── M_Wall
├── Models/
│   ├── SM_Crate
│   ├── SK_Player
│   └── SM_Tree
├── Prefabs/
│   ├── Player
│   ├── Ground
│   └── Crate
├── Scenes/
│   └── L_Castle
├── Scripts/
└── Sprites/
    └── SPR_PowerUp
```

- Only create folders that are required by the project. **Avoid empty or unnecessary folders.**
- See [Asset Naming Conventions](Asset-Naming-Conventions) for asset naming requirements.

#

## Scripts

Scripts are organized by the `CSG` namespace, component category, and individual component.

```text
Scripts/
└── CSG/
    ├── Behaviors/
    │   └── [Component].cs
    ├── Physics/
    │   └── [Component].cs
    └── General/
        └── [Component].cs
```
- `General/` contains shared or general-purpose components that do not fit into a more specific category.