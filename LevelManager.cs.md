<h1 align="center">LevelManager Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/levelManager.png" alt="LevelManager">
</p>

## Overview

The **LevelManager** script controls level progression by managing **unlock criteria, level loading, UI updates, and level map scrolling**. It determines level unlock states based on **stars or score** and notifies players when new levels become available.

---

## Key Variables

- **`collectedPoints (int)`** – Tracks player progress (stars or score).  
- **`collectOnlyFromDefaultLevels (bool)`** – Limits progress tracking to **default levels**.  
- **`levelsSettings` ([[AdaptiveLevelSettingsData]])** – Stores **global unlock settings** (stars, score, time limits).  
- **`levels` ([[Level.cs]])** – Array of levels in the scene.  
- **`infoText & collectedPointsText (TMP_Text)`** – UI elements for notifications and progress tracking.  
- **`emptyStarSprite, greyStarSprite, goldStarSprite (Sprite)`** – Visual star indicators.  
- **`isLevelMap (bool), levelMapScroller` ([[SmoothLevelScroller.cs]]), `startGamePop (Transform)`** – Level map management elements.  

---

## Unity Methods

- **`Start()`** – Clears UI, hides the start popup, and initializes level unlock states via `InitializeLevels()`.  

---

## Public Methods

- **`InitializeLevels()`** – Sets up level unlock states, updates the progress tracker, and initializes the level map scroller.  
- **`LoadLevel(int levelIndex)`** – Loads a level if unlocked; otherwise, notifies the player.  
- **`LoadLevelFromPop()`** – Loads the last active level (for pop-up confirmations).  
- **`CloseGameStartPop()`** – Hides the start game popup.  
- **`ClearAllData()`** – Resets all level progress and reloads the scene.  

---

## Private Methods

### Unlocking & Progress Tracking

- **`SetLevelUnlockState(int levelIndex)`** – Determines if a level is unlocked.  
- **`DetermineUnlockState(int levelIndex)`** – Checks unlock conditions (stars, score, or none).  
- **`FindValidPreviousLevelData(int levelIndex)`** – Finds previous levels for unlock comparison.  
- **`HandleUnlockedLevel(...)`** – Processes logic when a level becomes unlocked.  
- **`HandleNewLevelUnlock(...)`** – Triggers level unlock notifications.  
- **`UpdateCollectedPoints(int pointsToAdd)`** – Updates global collected points.  

### UI Updates

- **`UpdateLevelCriteria(Level, LevelData)`** – Updates UI (stars, score) based on unlock conditions.  
- **`UpdateStars(Level, LevelData)`** – Retrieves and sets star sprites.  
- **`UpdateScore(Level, LevelData)`** – Updates the high score display.  
- **`UpdateTrackerText()`** – Updates UI progress tracking.  

### Notifications & Map Management

- **`NotifyNewLevelUnlocked(string levelName)`** – Displays unlock notifications.  
- **`NotifyLevelLocked(string levelName)`** – Notifies when a locked level is selected.  
- **`CenterLevelMap(int levelIndex)`** – Centers the map on the selected level.  
- **`InitializeLevelMapScroller()`** – Sets up initial level map positioning.  

### Utility Methods

- **`ClearUIText()`** – Clears UI text elements.  
- **`HideStartGamePopup()`** – Hides the start game popup.  

---

🚀 **The LevelManager script is central to level progression, ensuring smooth gameplay flow and UI updates. This documentation serves as a reference for developers working with the Adaptive Level Manager.**
