---

<h1 align="center">Enums</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/enums.png" alt="Level Script">
</p>

### LevelStatus  
Defines the current state of a level:  

- **Locked** – The level is locked and cannot be played.  
- **Unlocked** – The level is available for play.  
- **Lose** – The player has lost the level.  
- **Done** – The level was completed without a clear win/loss condition.  
- **Win** – The player successfully won the level.  

**Tooltips** in the script provide additional context for each status.

### UnlockCriteria  
Determines how levels are unlocked:  

- **Stars** – Unlocks based on the number of stars collected.  
- **Score** – Unlocks based on the player's score.  
- **None** – All levels are unlocked by default.  

Custom unlocking methods (e.g., **money, diamonds**) can be added as needed.

---

## Summary

The accompanying **LevelStatus** and **UnlockCriteria** enums provide a structured way to define **level outcomes** and **unlocking mechanics** across your game.
