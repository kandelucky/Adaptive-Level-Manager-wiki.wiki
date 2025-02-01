<h1 align="center">LevelLoader Script Documentation</h1>

<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/loader.jpg" alt="LevelLoader Script">
</p>

## Overview

The **LevelLoader** is a **persistent singleton** responsible for loading levels in the **Adaptive Level Manager** system. It applies either **global default settings** or **custom settings** (if overridden) and loads the scene defined in the **level data**.

---

## 🔹 Key Features

### ✅ Singleton Pattern
- Ensures only **one instance** exists using `DontDestroyOnLoad(gameObject)`.  

### 🎮 LoadLevel Method
- Determines whether to apply **default or custom settings**. 
- Accepts **level settings** in **level data**. 
- Loads the level scene