# BackButton

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`BackButton` is a simple UI helper used on “Back” buttons in scene UIs.  
When invoked, it loads the `MainMenu` scene.

This class is marked with a TODO in code to consolidate its behaviour into another class later.

## Public Methods

### `public void BackToMainMenu()`

Loads the `MainMenu` scene.

- Logs `"Pressed Back"` to the console.
- Calls `SceneManager.LoadScene("MainMenu")`.

**Typical usage**

- Attach `BackButton` to a UI button in any scene that should return to the main menu.
- Wire the button’s `OnClick()` event in the Inspector to call `BackButton.BackToMainMenu()`.

## Notes

- Depends on the `MainMenu` scene existing in the Build Settings.
- Uses `UnityEngine.SceneManagement.SceneManager` for scene loading.