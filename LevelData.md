<h1 align="center">LevelData ScriptableObject</h1>

<p align="center">
  <br><img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/LevelData.png" alt="LevelData Script"><br>
</p>

## Overview

The **LevelData** `ScriptableObject` is a core component of the [[Level.cs]] script. It defines the essential properties and behavior of the **current level**, determining how it functions within the game.

Each level has its own **LevelData instance**, which stores its specific settings and configurations. You can expand **LevelData** by adding **custom variables** that match your game's mechanics—such as **health, enemies, currency, or any other unique attributes**.

This flexibility makes **LevelData** the foundation for **highly customizable levels**, allowing you to tailor each level's mechanics to fit different gameplay requirements.

---

## Level Properties

- **`levelDisplayName`** (`string`) – The display name of the level.  
- **`levelThumbnail`** (`Sprite`) – The thumbnail image representing the level.  

---

## Scene Configuration

- **`sceneName`** (`string`) – The name of the scene associated with this level.  

---

## Level Settings

- **`overrideDefaultSettings`** (`bool`) – If enabled, the level uses its own unlock criteria instead of global (default) settings.  
- **`levelSettings`** ([[AdaptiveLevelSettingsData]]) – Reference to a `ScriptableObject` defining unlock criteria and other custom settings for this level.  

---

## Progress Data
- `[ReadOnly]`**`status`** (`LevelStatus`) ([[Enums]])– The current status of the level (Locked, Unlocked, etc.).  
- `[ReadOnly]`**`starsCollected`** (`int`) – Number of stars collected in this level.  
- `[ReadOnly]`**`highScore`** (`int`) – Highest score achieved in this level.  

---

## Reset Function

- **`ResetLevelData()`** – Resets level progress (status, stars, and high score) to initial values.  

---

## Additional Notes

- The **`[ReadOnly]`** attribute is used to **prevent accidental modifications** of certain fields in the Unity Inspector.

