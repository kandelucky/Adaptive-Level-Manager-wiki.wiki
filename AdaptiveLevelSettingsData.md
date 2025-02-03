<br>
<h1 align="center">Adaptive Level Settings Data</h1>
<br>
<br>
<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/AdaptiveLevelSettingsData.png" alt="Adaptive Level Settings Data"><br>
<br>
</p>


**AdaptiveLevelSettingsData** is a `ScriptableObject` that defines global (default) configuration settings for your level system. It is also used for custom levels, allowing the **[[LevelManager.cs]]** to either apply the global default parameters or override them with custom parameters for specific levels.

## Unlock Criteria

The **Unlock Criteria** ([[Enums]]) setting determines the unlocking parameters for levels. The Level Manager can either apply the **global default settings** or override them with custom parameters for specific levels. The available options are:

- **Stars** – Unlocking is based on the minimum required star count.  
- **Score** – Unlocking depends on reaching a minimum score threshold.  
- **None** – The level is always unlocked, with no restrictions.

## Maximum Allowed Mistakes & Time Limit

This section defines the **maximum number of mistakes** a player can make and the **time limit** (in seconds) to complete a level.

- If either **value is set to `0`**, the corresponding mechanic (**mistakes or time limit**) is **disabled**.

## Stars and Score Settings

- **Stars** – Determines the number of stars required to complete and win a level.  
- **Score** – Specifies the score thresholds required to unlock the next level and win the current level.

---

## Usage with Custom Levels

This `ScriptableObject` is also used for **custom levels** in **[[LevelData]]** `ScriptableObject`.  

### 🔹 **How It Works**
- The **Level Manager** applies the **default parameters** from `AdaptiveLevelSettingsData`.  
- If a specific level defines **custom parameters**, these settings **override** the defaults.  

### 🎯 **Why This Matters**
This approach allows you to:
 - Use **Default settings ** for general level management.  
 - Apply  **Custom configurations** for more control over progression. 
 - Combine both for a flexible and balanced system.

---

## Important Notes

- If the **Default Unlock Criteria** is set to `None`, **OR**
- If the **Default Unlock Criteria** is set to `Stars/Score` and the **minimum stars or score requirement is set to `0`**:

  - ✅ The level is **unlocked from the start**.
  - ✅ The system **still tracks collected stars or scores** to monitor player progress.
  - ✅ **All levels** have the game-end status set to **`Done`**.

- If you have **Custom Levels** with valid unlock criteria *(e.g., stars with a minimum requirement)*, they are **also unlocked from the start**,  
    but they can have **multiple possible statuses** *(e.g., `Lose`, `Done`, `Win`)*.

⚠️ **Warning:**  
To ensure the game can properly **end**, you must **set a win value** (e.g., **`scoreToWin = 100`**) for the **score or stars requirement**.  
If no value is defined, the game may continue indefinitely without reaching a completion state.

---

By using `AdaptiveLevelSettingsData`, you can design **dynamic level unlocking systems**, tracking player progress through **stars, scores, or unrestricted access**, depending on your game’s needs.
