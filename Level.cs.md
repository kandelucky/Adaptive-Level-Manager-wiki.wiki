![](https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/level.png)

---

# Level Script Documentation (Short)

## Overview

The **Level** script manages individual level UI elements and saved progress. It:
- Loads level progress (status, stars, score) from storage.
- Updates UI elements (name, thumbnail, stars, score).
- Manages the level’s lock state.

## Key Variables

- **[[levelData]]**: Holds level info (display name, status, stars, score, thumbnail).
- **UI Elements**:  
  - `starUIIcons` (star images)  
  - `levelThumbnailIcon` (thumbnail image)  
  - `lockOverlayObject` (lock overlay)  
  - `starsContainer` & `scoreContainer` (UI containers)  
  - `levelNameText` & `levelScoreText` (text displays)

## Unity Methods

- **`Awake()`**:  
  - Calls `LoadLevelProgress()` to load saved data.
  - Hides star and score containers by default.

## Public Methods

- **`LoadLevel(AdaptiveLevelSettingsData levelManagerData)`**:  
  Loads the level using the LevelLoader if it’s not locked.

- **`SetUnlockState(bool isLocked)`**:  
  Toggles the lock overlay and refreshes UI.

- **`RefreshLevelUI()`**:  
  Updates the level name, score, and thumbnail based on current data.

- **`UpdateHighScore(int scoreThreshold)`**:  
  Displays the high score (and threshold if provided).

- **`UpdateStars(Sprite[] starSprites)`**:  
  Updates star icons with the given sprites.

## Private Methods

- **`LoadLevelProgress()`**:  
  Loads saved level status, stars, and high score from storage using keys derived from the level’s display name.

---

This short guide covers the essentials of the **Level** script for managing individual level displays and progress.