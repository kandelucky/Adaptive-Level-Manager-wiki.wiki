
<h1 align="center">BaseLevelManager Script</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/base.png" alt="Level Script">
</p>

## Overview

The **BaseLevelManager** is an **abstract MonoBehaviour** that serves as a blueprint for managing levels in your game. It defines essential methods for:  

- **Initializing, starting, finishing, resetting, saving, and loading a level's progress**  
- **Collecting stars and scores**  

Derived classes (such as a **demo** or **full game level manager**) must implement these abstract methods to provide specific functionality.

---

## Abstract Methods

### InitializeLevel()
- **Called during:** `Awake()`  
- **Purpose:** Sets up the level.  
- **Usage:** Override to initialize variables, load level data, and prepare the level.  

### StartLevel()
- **Called when:** The scene starts or the player begins gameplay.  
- **Purpose:** Begins the level.  
- **Usage:** Implement logic like timers, enabling gameplay elements, or updating UI.  

### FinishLevel()
- **Called when:** The level ends due to win, loss, or completion.  
- **Purpose:** Handles level results and triggers end-of-level UI/events.  

### ResetLevel()
- **Purpose:** Resets level progress (e.g., clears scores, stars, mistakes, resets timers).  

### SaveProgress()
- **Purpose:** Saves the level’s progress (e.g., stars, high score, level status).  
- **Usage:** Implement persistent storage logic to allow progress to be reloaded.  

### LoadProgress()
- **Purpose:** Loads previously saved level progress.  
- **Usage:** Retrieve and apply stored data (e.g., stars, scores).  

### CollectStar()
- **Purpose:** Called when the player collects a star.  
- **Usage:** Updates the star count and triggers UI updates if necessary.  

### CollectScore()
- **Purpose:** Called when the player collects points.  
- **Usage:** Updates the score, compares with high scores, and updates the UI.  

---

## Summary

The **BaseLevelManager** standardizes the interface for level management by enforcing the implementation of key lifecycle methods. This ensures that any derived level manager will handle **initialization, gameplay, progress tracking, and completion** consistently.  

