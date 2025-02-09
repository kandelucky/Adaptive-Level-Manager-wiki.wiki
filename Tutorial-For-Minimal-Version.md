# Minimal Version Setup Guide for Level Manager

This guide provides step-by-step instructions for setting up the **Adaptive Level Manager** in your Unity project with minimal configuration.

## Installation

1. Import **Adaptive Level Manager** into your Unity project.
2. Ensure all necessary files are included. If you want to see how the demo versions work, make sure all files are selected. If not, having only the Prefabs and Scripts folders will be sufficient.
3. Install **TextMeshPro (TMP)** and add all demo scenes to **Build Settings** (File > Build Settings > Scenes In Build). (Required for demo projects).

### Required Scripts

To set up the Level Manager, you only need five scripts:

- **[[LevelManager.cs]]**
- **[[Level.cs]]**
- **[[LevelLoader.cs]]**
- **[[LevelData]]** *(ScriptableObject)*
- **[[AdaptiveLevelSettingsData]]** *(ScriptableObject)*

## Creating Scenes

1. Create two scenes: **Menu** and **Game**.
2. Open **Build Settings** and add both scenes.


## Adding LevelManager and LevelLoader

1. In the **Menu** scene, create an empty **GameObject** named **LevelManager**.
2. Attach **[[LevelManager.cs]]** to this object.
3. Add **[[LevelLoader.cs]]** either as a prefab or on a new **GameObject** in the **Menu** scene.

## Adding Buttons

1. Add buttons to the **Menu** scene.
2. Attach the **[[Level.cs]]** script to these buttons to designate them as **Level Objects**.
3. Assign appropriate names to the buttons.

## Configuring LevelManager Events

1. Add an **OnClick()** event to each level button.
2. Link the **[[LevelManager.cs]]** object to the **InitiateLevelStart(int levelIndex)** method.
3. Specify the appropriate level index as a parameter.

<div align="center">
    <a href="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/tutorial%201.png">
        <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/tutorial%201.png" width="600">
    </a>
</div>

## Creating LevelData Files

1. **LevelData** is a **ScriptableObject** storing level-specific information.
2. Create **[[LevelData]]** files via **Assets > Create > AdaptiveLevelManager > Level Data**.
3. Set the **Scene Name** field to determine the target scene for each level ("Game").
4. Optionally, create unique scenes for different levels.

## Assigning LevelData to Level Objects (Buttons)

1. Assign the corresponding **LevelData** file to each **Level Object**.

## Creating AdaptiveLevelSettingsData File

1. **[[AdaptiveLevelSettingsData]]** is a **ScriptableObject** managing Level Manager settings.
2. Create it from **Assets > Create > AdaptiveLevelManager > AdaptiveLevelSettingsData**.
3. Leave all parameters at default (0) for a minimal setup.
4. Set **Unlock Criteria** to **None**.

## Configuring LevelManager

1. In the **LevelManager** object, assign:
   - **Level Objects** (all level buttons)
   - **[[AdaptiveLevelSettingsData]]** file
2. Leave other fields empty.

<div align="center">
    <a href="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/tutorial%202.png">
        <img src="https://github.com/kandelucky/Adaptive-Level-Manager-wiki/blob/main/Images/tutorial%202.png" width="600">
    </a>
</div>

## Adding a Back Button in the Game Scene

1. In the **GameFor** scene, add a button for returning to the **Menu** scene.
2. Configure an **OnClick()** event for this button.
3. Link it to **SceneManager.LoadScene("Menu")** (use your own script or **DemoSceneChanger.cs**).

## Conclusion

By following these steps, your **Level Manager** will be functional with minimal configuration. Players can select a level and transition between scenes. Additional features such as **stars, scores, level unlocking, and notifications** can be added later.

## Demos
For fully functional setups, check **Demo1** and **Demo2** with **example games** in the **Demo** folder.
##

**Important:**
The Level Manager may show **LogWarnings** if required settings are missing. These logs help users ensure all necessary configurations are set up correctly and do not impact basic functionality.

