<br>
<h1 align="center">Demo GameManager script</h1>
<br>
<br>
<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/gameManager.png" alt="Adaptive Level Settings Data"><br>
<br>
</p>

# DemoGameManager Script Documentation

## Overview

The **DemoGameManager** script is an implementation of the abstract [[BaseLevelManager.cs]] class. It manages **demo-level gameplay** within the **Adaptive Level Manager** system, handling:  

- **Level initialization and UI updates**  
- **Tracking player progress (stars, score, mistakes, and time limits)**  
- **Determining level completion conditions (win, lose, or neutral completion)**  
- **Saving and loading progress**  
- **Navigating back to the main menu**  

This script is designed to work with both **global** and **custom level settings**, applying the correct logic based on `AdaptiveLevelSettingsData`.

---

## Key Variables

### UI Elements
- **levelIcon (Image)** – Displays the level’s icon in the UI.  
- **levelNameText (TMP_Text)** – Shows the level’s name.  
- **starsText (TMP_Text)** – Displays collected stars with these best values.  
- **highScoreText (TMP_Text)** – Shows the current and high scores.  
- **timerText (TMP_Text)** – Displays remaining time.  
- **mistakesText (TMP_Text)** – Shows the player’s mistake count.  

### Pop-ups
- **losePopUp (Transform)** – Shown when the player loses.  
- **donePopUp (Transform)** – Displayed for neutral completion.  
- **winPopUp (Transform)** – Shown when the player wins.  

### Level Data & Settings
- **levelSettings ([[AdaptiveLevelSettingsData]])** – Stores level-specific settings, such as time limits and unlock conditions.  
- **levelData ([[LevelData]])** – Holds configuration and progress data for the level.  
- **levelStatus ([[Enums]])** – Tracks the level’s current state (Unlocked, Win, Lose, or Done).  

### Gameplay Tracking
- **demoScore (int)** – Tracks the player’s score.  
- **demoStars (int)** – Tracks collected stars.  
- **elapsedTime (float)** – Tracks how long the level has been active.  
- **currentMistakes (int)** – Counts player mistakes.  

### Navigation
- **MenuSceneName (string)** – The name of the main menu scene for returning after level completion.  

---

## Unity Methods

### Start()
- Called when the scene starts.  
- Calls `StartLevel()` to initialize the level.  

### Update()
- Updates the timer while the level is active.  
- Calls `CheckTimeExpiration()` when time runs out.  

---

## Overridden Methods (from BaseLevelManager)

### InitializeLevel()
- Loads **level data** from `LevelLoader`.  
- Applies **global or custom settings**.  
- Updates the UI and prepares the level.  

### StartLevel()
- Starts the level with **correct settings**.  
- Enables gameplay elements and updates UI.  

### FinishLevel()
- Determines **level outcome** (win, lose, or neutral).  
- Calls `ShowCompletionPopup()` to display results.  
- Saves progress and updates the UI.  

### CollectScore()
- Increases the player's score.  
- Updates the **UI and high score** if necessary.  
- Checks if the **win condition** is met.  

### CollectStar()
- Adds a **collected star** to the total.  
- Updates the UI and checks for **win conditions**.  

### LoadProgress()
- Placeholder for loading saved **progress**.  

### ResetLevel()
- **Resets** the level’s state (score, stars, mistakes).  
- Clears pop-ups and updates UI.  

### SaveProgress()
- Saves the **current level state** (status, score, stars).  

---

## Private Methods

### CheckUnlockCriteria()
- Determines **how the level is unlocked** (via stars, score, or no conditions).  
- Calls `HandleStarsCriteria()` or `HandleScoreCriteria()` accordingly.  

### HandleStarsCriteria() & HandleScoreCriteria()
- Evaluates **win/loss conditions** based on collected stars or score.  
- Updates `levelStatus` accordingly.  

### HandleTimeUpLogic() & HandleMistakesExceededLogic()
- Determines **what happens when time runs out or mistakes exceed the limit**.  

### CheckTimeExpiration()
- Monitors **elapsed time** and calls `FinishLevel()` if time is up.  

### UpdateUI()
- Updates **level name, stars, score, mistakes, and timer** in the UI.  

### ShowCompletionPopup()
- Displays **the correct pop-up** based on the level outcome.  

### IsHigherStatus(newStatus, currentStatus)
- Compares level statuses to check if the **new status is an improvement**.  

---

## Public Utility Methods

### AddMistake()
- Increments the **mistake counter**.  
- Calls `FinishLevel()` if mistakes exceed the limit.  

### GoToMenu()
- Loads the **main menu scene**.  

---

## Conclusion

The **DemoGameManager** script provides a **fully functional demo-level management system**. It controls **gameplay progression, UI updates, and level completion**, ensuring seamless integration with the **Adaptive Level Manager**.  

This script can be extended or modified to fit **custom game logic** while maintaining a structured and efficient level flow.
