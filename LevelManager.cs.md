<h1 align="center">LevelManager Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/levelManager.png" alt="LevelManager">
</p>

# LevelManager Documentation

## Overview
The `LevelManager` script handles dynamic level unlocking, progress tracking, UI management, and level map navigation. It supports both star-based and score-based progression systems.

## Key Features
- **Adaptive Unlocking**: Levels unlock based on player performance (stars/score).
- **Customizable Settings**: Per-level configuration overrides or uses global settings.
- **Progress Tracking**: Collect stars/points across levels.
- **Interactive UI**: Level start popups, status messages, and progress display.
- **Scrollable Level Maps**: Smooth auto-centering on unlocked levels.

## Setup
1. **Required Components**:
   - Assign `AdaptiveLevelSettingsData` asset to `Default Level Settings`
   - Populate `Level Objects` array with scene Level objects
   - Configure UI elements:
     - Level Start Popup (Canvas element)
     - TMP_Text components for status messages
   - (Optional) Assign `SmoothLevelScroller` for level maps

2. **Level Configuration**:
   ```csharp
   [SerializeField] private Level[] levelObjects; // Assign in Inspector
   ```

## Usage
### Level Unlocking
Levels unlock when players meet criteria from previous levels:
- **Global Criteria**: Set in `Default Level Settings`
- **Per-Level Overrides**: Enable in individual Level objects

**Unlock Types**:
- `Stars`: Collect required stars from prior levels
- `Score`: Achieve minimum score thresholds
- `None`: Always unlocked (first level default)

### UI Elements

**Start Level Popup:**

- Appears when an unlocked level is clicked.
- Centers the level on the map if needed.
- Delays by `levelStartPopupDelay` (configurable).
- If `useLevelStartPopup` is enabled, a confirmation popup appears before starting the level.
- If disabled, the level loads immediately without a popup.

- **Progress Tracking**:
  - Displays total collected stars/score
  - Updates automatically (`pointsTrackerText`)

### Level Map Scrolling
Enable `Is Level Map` and assign `SmoothLevelScroller` for:
- Automatic centering on new unlocks
- Manual scroll navigation
- Remembering last viewed position

### Common Actions
```csharp
public void InitiateLevelStart(int levelIndex) 
// Verifies unlock conditions and either displays a popup or starts the level.

public void LoadCurrentLevel()
// Starts the level currently displayed in the level popup.

public void CloseLevelStartPopup()
// Closes the start popup if enabled.

public void ResetAllProgress()
// Clears all saved player data and reloads the scene.

public void InitializeLevelSystem()
// Initializes levels, applies unlock conditions, and updates progress tracking.

```

## Important Notes
- **Dependencies**:
  - Requires `Level` class implementation
  - Uses `Storage` class for save/load operations
  - Needs TextMeshPro (TMP) components

- **Troubleshooting Enhancements**: 
  - The **LevelManager** script is designed to handle all potential issues by logging warnings and error messages. It detects missing configurations, incorrect level indices, and unassigned UI elements, ensuring clear debugging feedback.

- **Minimal Setup Required**:
  - **LevelManager** can function with minimal setup. Even if most fields are left empty, it will still work as long as `AdaptiveLevelSettingsData` is assigned and level settings are properly configured. Simply populate the Level Objects array with the level objects from the scene.

## Customization
- **Star Sprites**: Replace `emptyStarSprite`, `greyStarSprite`, `goldStarSprite`
- **Progress Calculation**:
  - Toggle `Collect Only From Default Levels` to include/exclude custom-configured levels
  - Modify `AdaptiveLevelSettingsData` for global rules
