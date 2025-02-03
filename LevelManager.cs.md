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
- **Start Level Popup**: 
  - Appears after clicking unlocked level
  - Auto-centers level in map view if needed
  - Configurable delay (`levelStartPopupDelay`)
  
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
public void DisplayLevelStartPopup(int levelIndex) // Displays a popup window that allows the player to either start the game for the selected level
public void LoadCurrentLevel(); // Starts selected level
public void CloseLevelStartPopup(); // Closes confirmation dialog
public void ResetAllProgress(); // clear all saved data
```

## Important Notes
- **Dependencies**:
  - Requires `Level` class implementation
  - Uses `Storage` class for save/load operations
  - Needs TextMeshPro (TMP) components

- **Troubleshooting**:
  - "Levels array is null" -> Assign Level objects in Inspector
  - "Invalid level index" -> Check array bounds
  - Missing UI elements -> Assign all TMP_Text references

## Customization
- **Star Sprites**: Replace `emptyStarSprite`, `greyStarSprite`, `goldStarSprite`
- **Progress Calculation**:
  - Toggle `Collect Only From Default Levels` to include/exclude custom-configured levels
  - Modify `AdaptiveLevelSettingsData` for global rules