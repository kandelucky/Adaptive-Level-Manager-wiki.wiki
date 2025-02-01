<br>
<h1 align="center">Adaptive Level Settings Data</h1>
<br>
<br>
<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/AdaptiveLevelSettingsData.png" alt="Adaptive Level Settings Data"><br>
<br>
</p>


**AdaptiveLevelSettingsData** is a `ScriptableObject` that defines global (default) configuration settings for your level system. It is also used for custom levels, allowing the **[[LevelManager.cs]]** to either apply the global default parameters or override them with custom parameters for specific levels.

## Current Level Data [[LevelData]]

This section holds a reference to the current level’s data, which remains **hidden in the Unity Inspector**.

## Unlock Criteria

The **Unlock Criteria** setting determines the unlocking parameters for levels. The Level Manager can either apply the **global default settings** or override them with custom parameters for specific levels. The available options are:

- **Stars** – Unlocking is based on the minimum required star count.  
- **Score** – Unlocking depends on reaching a minimum score threshold.  
- **None** – The level is always unlocked, with no restrictions.

## Maximum Allowed Mistakes & Time Limit

This section defines the **maximum number of mistakes** a player can make and the **time limit** (in seconds) to complete a level.

- If either **value is set to `0`**, the corresponding mechanic (**mistakes or time limit**) is **disabled**.

## Stars and Score Settings

- **Stars** – Determines the number of stars required to complete and win a level.  
- **Score** – Specifies the score thresholds required to unlock the next level and win the current level.

## Important Notes

If the **Unlock Criteria** is set to `None` and either the **minimum stars** or **score requirement** is set to `0`, the level will be **unlocked from the start**. However, these settings affect gameplay differently:

1. **Setting minimum stars or score to `0`**  
   - The level is unlocked initially.  
   - The system **still tracks collected stars or scores** to monitor player progress.

2. **Setting Unlock Criteria to `None`**  
   - The **manager ignores** any collected stars or scores.  
   - These values **have no effect** on level unlocking once the game starts.

## Usage with Custom Levels

This `ScriptableObject` is also used for **custom levels** in **[[LevelData]]** `ScriptableObject`. The **Level Manager** applies the **default parameters** from `AdaptiveLevelSettingsData` unless a specific level defines **custom parameters** that override these settings.

This flexible approach allows a mix of **default and custom configurations**, ensuring **fine-grained control** over level progression.

---

By using `AdaptiveLevelSettingsData`, you can design **dynamic level unlocking systems**, tracking player progress through **stars, scores, or unrestricted access**, depending on your game’s needs.
