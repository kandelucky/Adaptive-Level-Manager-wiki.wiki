Overview
The LevelManager script controls level progression by managing unlock criteria, loading levels, updating UI elements, and handling level map scrolling. It works with a collection of levels to determine their unlock state based on stars or score and notifies players when new levels are unlocked.

Key Variables
collectedPoints (int):
Tracks overall player progress (stars or score).

collectOnlyFromDefaultLevels (bool):
Determines if progress is calculated only from levels with default settings.

levelsSettings (AdaptiveLevelSettingsData):
Holds the default settings for level unlocking (criteria, thresholds).

levels (Level[]):
Array of level objects in the scene.

infoText & collectedPointsText (TMP_Text):
UI elements for notifications and displaying collected points.

emptyStarSprite, greyStarSprite, goldStarSprite (Sprite):
Sprites used to display star progress.

isLevelMap (bool), levelMapScroller (SmoothLevelScroller), startGamePop (Transform):
Used for level map functionality and showing the start game popup.

Unity Methods
Start():
Clears UI, hides the start popup, and calls InitializeLevels() to set up level states.
Public Methods
InitializeLevels():
Iterates through levels, sets each level’s unlock state, updates the tracker, and initializes the level map scroller.

LoadLevel(int levelIndex):
Loads a level if it’s unlocked; if locked, notifies the user. In level map mode, it centers on the selected level and shows a delayed popup.

LoadLevelFromPop():
Loads the level corresponding to the last active index (typically from a popup confirmation).

CloseGameStartPop():
Hides the start game popup.

ClearAllData():
Resets progress for all levels and reloads the current scene.

Private Methods
ShowStartGamePopDelayed(float delayValue) & StartGamePopRoutine(float delayValue):
Coroutine logic to display the start game popup after a delay.

SetLevelUnlockState(int levelIndex):
Sets a level's unlock state based on default or custom criteria.

DetermineUnlockState(int levelIndex):
Returns whether a level should be unlocked based on criteria (stars or score).

FindValidPreviousLevelData(int levelIndex):
Finds the last level with valid unlocking criteria to compare progress.

HandleUnlockedLevel(...) & HandleNewLevelUnlock(...):
Processes additional logic and notifications when a level becomes unlocked.

UpdateLevelCriteria(Level, LevelData):
Updates UI elements (stars or score) based on the level’s unlocking method.

UpdateStars(Level, LevelData) & GetStarSprites(LevelData):
Retrieves and sets the appropriate star sprites for the level’s progress.

UpdateScore(Level, LevelData):
Calculates and updates the high score display based on defined thresholds.

UpdateCollectedPoints(int pointsToAdd):
Increments the overall collected points.

UpdateTrackerText():
Updates the UI text showing collected stars or score.

NotifyNewLevelUnlocked(string levelName) & NotifyLevelLocked(string levelName):
Displays notifications for unlocked or locked levels.

CenterLevelMap(int levelIndex) & InitializeLevelMapScroller():
Centers the level map view on the current or last active level.

ClearUIText() & HideStartGamePopup():
Utility methods to clear UI texts and hide the start popup.