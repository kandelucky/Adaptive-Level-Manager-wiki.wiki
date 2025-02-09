### **Adaptive Level Manager Documentation**  


<p align="center">
  <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/Cover-2.jpg" alt="SmoothLevelScroller">
</p>


##

Welcome to the **Adaptive Level Manager** documentation. This guide is organized by priority, starting with the **core configuration and foundational scripts**, followed by **level management**, and ending with **utility components**.

---

## **Documentation Structure & Priorities**  

###  **1. [[Home]]**  
The main landing page where you can get an **overview of the system** and navigate to the other sections.  

###  **2. [[LevelManager.cs]]** (Core Level Progression)  
Manages **overall level progression**, including **unlocking logic, UI notifications, and level map navigation**.  

###  **3. [[Level.cs]]** (Individual Level Management)  
Handles the **UI and progress tracking** for each individual level, including **status updates, star displays, and unlocking conditions**.  

###  **4. [[AdaptiveLevelSettingsData]]** (Core Configuration)  
Details the **global and custom level settings** stored in a `ScriptableObject`, including **unlock criteria, stars, score, time limits, and allowed mistakes**.  

###  **5. [[LevelData]]** (Per-Level Configuration & Progress)  
Describes the `ScriptableObject` that stores **each level’s configuration and progress**, including **display name, thumbnail, scene name, and player progress**.  

###  **6. [[LevelLoader.cs]]** (Level Loading & Transitions)  
Covers **how levels are loaded**, how transitions between scenes work, and how the system applies **settings during level loading**.
  
###  **7. [[BaseLevelManager.cs]]** (Abstract Foundation)  
Defines the **essential methods** for managing levels. This abstract class serves as a **blueprint** for any game implementation.

###  **8. [[SmoothLevelScroller.cs]]** (Level Map Navigation)  
Explains the **smooth scrolling functionality** for **level maps**.    

###  **9. [[DemoGameManager.cs]]** (Example Implementation)  
A **concrete example** of a **level manager**, demonstrating **level initialization, gameplay logic, progress tracking, and UI updates** in a demo environment.  

###  **10. [[Enums]]** (System-Wide Constants)  
Documents the **enumerations** (`LevelStatus`, `UnlockCriteria`, etc.) used throughout the system, providing **clear definitions** of each value.  

###  **11. [[Storage.cs]]** (Persistent Data Management)  
Describes how the system **saves and loads** persistent data such as **level status, stars, high scores and status**.  

###  **12. [[Tutorial For Minimal Version]]** (Step-by-Step Guide)

Provides a detailed tutorial for setting up the **minimal working version** of the **Level Manager**, including required scripts, configuration steps, and scene setup.  Explains how the system actually works.
