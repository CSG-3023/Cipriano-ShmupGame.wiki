# Game Asset Naming Convention

To keep game projects organized, readable, and maintainable, all game assets should follow the naming conventions below. These conventions are designed to work across Unity, Unreal Engine, and other game development workflows.

Asset names should be **descriptive, consistent, and easy to identify**. When applicable, names follow the structure:

**Prefix + DescriptiveName + Suffix**

For example: `T_RubbyJewel_N`

* `T_` identifies the asset as a Texture.
* `RubbyJewel` identifies the asset.
* `_N` identifies the texture as a Normal Map.

Use **PascalCase** for descriptive names and avoid spaces, special characters, and unnecessary abbreviations.


## Common Game Asset Naming Convention

### 2D & 3D Assets
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Sprite | `SPR_` | — | `SPR_Heart` | 2D image asset used by UI or gameplay. |
| Static Mesh | `SM_` | — | `SM_Tree` | 3D model that does not require a skeletal rig. |
| Skeletal Mesh | `SK_` | — | `SK_Player` | 3D model with a skeletal rig, typically used for characters. |
| Prefab | — | — | `Player` | Reusable GameObject configuration. Use a descriptive name without a prefix. |
| Prefab Variant | `V_` | — | `V_Enemy` | Variant of an existing prefab with modified properties or components. |

#

### Animation
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Animation Clip | `ANM_` | — | `ANM_PlayerRun` | Animation sequence used by a character or object. |
| Animator Controller | `ANM_` | `_CNTRL` | `ANM_Player_CNTRL` | Controls animation states, transitions, and animation clips. |

#

### Audio
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Music | `MX_` | — | `MX_MainTheme` | Music used throughout the game or a specific gameplay experience. |
| Sound Effect | `SX_` | — | `SX_DoorOpen` | Short sound used to communicate an action, event, or interaction. |
| Ambient Sound | `SX_` | `_AMB` | `SX_Forest_AMB` | Sound that creates environmental atmosphere or ambience. |
| Dialogue | `DV_` | — | `DV_Guard_01` | Recorded dialogue or spoken voice. |

#
### Lights
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Light | `LT_` | — | `LT_Torch` | General-purpose light used to illuminate a scene. |
| Directional Light | `LT_` | `_D` | `LT_Sun_D` | Light that simulates a distant source such as the sun. |

# 

### Materials & Textures
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Material | `M_` | — | `M_Grass` | Defines the visual appearance of a surface. |
| UI Material | `M_` | `_UI` | `M_Button_UI` | Material specifically created for UI rendering. |
| Texture | `T_` | — | `T_Grass` | Image texture used by a material or other asset. |
| Normal Map | `T_` | `_N` | `T_Grass_N` | Texture that adds simulated surface detail for lighting. |
| Metallic Map | `T_` | `_M` | `T_Metal_M` | Texture that defines the metallic properties of a surface. |
| Ambient Occlusion | `T_` | `_AO` | `T_Wall_AO` | Texture that defines areas of simulated ambient shadowing. |
| Emission Map | `T_` | `_E` | `T_Light_E` | Texture that defines areas that emit light or glow. |

#

### Scenes / Levels
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| Gameplay Level | `L_` | — | `L_Forest` | Playable environment or gameplay space. |
| Menu Level | `L_` | `_UI` | `L_MainMenu_UI` | Level or scene used primarily for a menu or UI experience. |
| Test Level | `L_` | `_Test` | `L_PlayerMovement_Test` | Level or scene created to test a mechanic, system, or feature. |
| Cinematic Level | `L_` | `_CIN` | `L_Intro_CIN` | Level or scene created primarily for a cinematic or scripted sequence. |

#

### UI Assets & Elements
| Asset Type | Prefix | Suffix | Example | Notes |
|---|---|---|---|---|
| UI Document | `UI_` | — | `UI_MainMenu` | UI Toolkit `.uxml` document that defines a UI layout. |
| UI Style Sheet | `UI_` | `_SS` | `UI_MainMenu_SS` | UI Toolkit `.uss` style sheet used to define the appearance of a UI. |
| Font | `FONT_` | — | `FONT_Main` | Font asset used by the project or UI. |
| Panel | — | `_PNL` | `Inventory_PNL` | Container used to organize or group UI elements. |
| Button | — | `_BTN` | `Confirm_BTN` | Interactive UI element that performs an action when selected. |
| Image | — | `_IMG` | `Heart_IMG` | UI element that displays an image or sprite asset. |
| Text | — | `_TXT` | `Score_TXT` | UI element that displays text to the player. |

#

### Visual Effects
Asset Type | Prefix | Suffix | Example | Notes
-- | -- | -- | -- | --
Particle / VFX | `PS_` | — | `PS_Explosion` | Visual effect used for particles, environmental effects, or other visual feedback.
Volume | `VOL_` | — | `VOL_Fog` | Reusable volume used to define an area for effects, triggers, gameplay systems, or other volume-based behavior.

