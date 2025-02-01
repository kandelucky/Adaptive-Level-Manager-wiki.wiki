<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>LevelManager Script Documentation</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      margin: 20px;
    }
    h1, h2 {
      color: #2c3e50;
    }
    ul {
      list-style-type: disc;
      margin-left: 20px;
    }
    code {
      background: #ecf0f1;
      padding: 2px 4px;
      border-radius: 4px;
    }
  </style>
</head>
<body>

  <h1>LevelManager Script Documentation</h1>

  <h2>Overview</h2>
  <p>
    The <strong>LevelManager</strong> script controls level progression by managing unlock criteria, loading levels, updating UI elements, and handling level map scrolling. It works with a collection of levels to determine their unlock state based on stars or score and notifies players when new levels are unlocked.
  </p>

  <h2>Key Variables</h2>
  <ul>
    <li><code>collectedPoints</code> (<em>int</em>): Tracks overall player progress (stars or score).</li>
    <li><code>collectOnlyFromDefaultLevels</code> (<em>bool</em>): Determines if progress is calculated only from levels with default settings.</li>
    <li><code>levelsSettings</code> (<em>AdaptiveLevelSettingsData</em>): Holds the default settings for level unlocking (criteria, thresholds).</li>
    <li><code>levels</code> (<em>Level[]</em>): Array of level objects in the scene.</li>
    <li><code>infoText</code> &amp; <code>collectedPointsText</code> (<em>TMP_Text</em>): UI elements for notifications and displaying collected points.</li>
    <li>
      <code>emptyStarSprite</code>, <code>greyStarSprite</code>, <code>goldStarSprite</code> (<em>Sprite</em>): Sprites used to display star progress.
    </li>
    <li>
      <code>isLevelMap</code> (<em>bool</em>), <code>levelMapScroller</code> (<em>SmoothLevelScroller</em>), <code>startGamePop</code> (<em>Transform</em>): Used for level map functionality and showing the start game popup.
    </li>
  </ul>

  <h2>Unity Methods</h2>
  <ul>
    <li><code>Start()</code>: Clears UI, hides the start popup, and calls <code>InitializeLevels()</code> to set up level states.</li>
  </ul>

  <h2>Public Methods</h2>
  <ul>
    <li>
      <code>InitializeLevels()</code>: Iterates through levels, sets each level’s unlock state, updates the tracker, and initializes the level map scroller.
    </li>
    <li>
      <code>LoadLevel(int levelIndex)</code>: Loads a level if it’s unlocked; if locked, notifies the user. In level map mode, it centers on the selected level and shows a delayed popup.
    </li>
    <li>
      <code>LoadLevelFromPop()</code>: Loads the level corresponding to the last active index (typically from a popup confirmation).
    </li>
    <li>
      <code>CloseGameStartPop()</code>: Hides the start game popup.
    </li>
    <li>
      <code>ClearAllData()</code>: Resets progress for all levels and reloads the current scene.
    </li>
  </ul>

  <h2>Private Methods</h2>
  <ul>
    <li>
      <code>ShowStartGamePopDelayed(float delayValue)</code> &amp; <code>StartGamePopRoutine(float delayValue)</code>: Coroutine logic to display the start game popup after a delay.
    </li>
    <li>
      <code>SetLevelUnlockState(int levelIndex)</code>: Sets a level's unlock state based on default or custom criteria.
    </li>
    <li>
      <code>DetermineUnlockState(int levelIndex)</code>: Returns whether a level should be unlocked based on criteria (stars or score).
    </li>
    <li>
      <code>FindValidPreviousLevelData(int levelIndex)</code>: Finds the last level with valid unlocking criteria to compare progress.
    </li>
    <li>
      <code>HandleUnlockedLevel(...)</code>: Processes additional logic and notifications when a level becomes unlocked.
    </li>
    <li>
      <code>HandleNewLevelUnlock(...)</code>: Processes logic for new level unlock notifications.
    </li>
    <li>
      <code>UpdateLevelCriteria(Level, LevelData)</code>: Updates UI elements (stars or score) based on the level’s unlocking method.
    </li>
    <li>
      <code>UpdateStars(Level, LevelData)</code> &amp; <code>GetStarSprites(LevelData)</code>: Retrieves and sets the appropriate star sprites for the level’s progress.
    </li>
    <li>
      <code>UpdateScore(Level, LevelData)</code>: Calculates and updates the high score display based on defined thresholds.
    </li>
    <li>
      <code>UpdateCollectedPoints(int pointsToAdd)</code>: Increments the overall collected points.
    </li>
    <li>
      <code>UpdateTrackerText()</code>: Updates the UI text showing collected stars or score.
    </li>
    <li>
      <code>NotifyNewLevelUnlocked(string levelName)</code> &amp; <code>NotifyLevelLocked(string levelName)</code>: Displays notifications for unlocked or locked levels.
    </li>
    <li>
      <code>CenterLevelMap(int levelIndex)</code> &amp; <code>InitializeLevelMapScroller()</code>: Centers the level map view on the current or last active level.
    </li>
    <li>
      <code>ClearUIText()</code> &amp; <code>HideStartGamePopup()</code>: Utility methods to clear UI texts and hide the start popup.
    </li>
  </ul>

</body>
</html>
