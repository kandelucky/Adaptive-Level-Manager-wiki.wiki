
<h1 align="center">Level Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/level.png" alt="Level.cs Script">
</p>

## Overview

The **Level** script is a **MonoBehaviour** that **creates and manages a level object**. It gathers all **relevant information** about the level using [[LevelData]] which works together with [[AdaptiveLevelSettingsData]] if the level has custom settings.

Each **Level instance** represents a **playable level** in the game. The **[[LevelManager.cs]]** uses these instances to recognize and display available levels in the menu.

---

## Prefabs
<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/SceneLevel.jpg" alt="Level.cs Prefabs">
</p>
There are **two prefab versions** of this object:

- **Map Demo Prefab** – Used in the **map-based demo scene**.  
- **List Demo Prefab** – Used in the **list-based demo scene**.  

---

## Key Variables

- **`levelData`** – Reference to the **[[LevelData]] ScriptableObject**, which stores the level’s configuration and progress.

### Level Images
- **`Image[] starUIIcons`** – Array of star icons used to display collected stars.  
- **`Image levelThumbnailIcon`** – Displays the level’s thumbnail image.  
- **`GameObject lockOverlayObject`** – UI overlay indicating if the level is locked.  

### Level UI Elements
- **`GameObject starsContainer`** – Holds the star UI elements.  
- **`GameObject scoreContainer`** – Holds the score UI element.  
- **`TMP_Text levelNameText`** – Displays the level’s name.  
- **`TMP_Text levelScoreText`** – Displays the level’s high score.  

---

## Public Methods

### LoadLevel(AdaptiveLevelSettingsData levelManagerData)
- Loads the level if it is unlocked.  
- Applies level data and calls LevelLoader to load the scene.  

### SetUnlockState(bool isLocked)
- Updates the lock overlay and refreshes the UI.  

### RefreshLevelUI()
- Updates level name, high score, and thumbnail.  

### UpdateHighScore(int scoreThreshold)
- Updates the score display.  
- Shows "currentScore / scoreThreshold" if applicable.  

### UpdateStars(Sprite[] starSprites)
- Updates star icons based on the provided sprites.  

---

## Private Methods

### LoadLevelProgress()
- Loads saved level progress (status, stars, high score).  
- Retrieves data using the level’s display name as a key.  
 
