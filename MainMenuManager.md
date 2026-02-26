# MainMenuManager

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`MainMenuManager` powers the main menu UI of Argonium.

It handles:

- Starting the runtime scene.
- Navigating to Settings and Credits.
- Exiting the application.
- Setting the Argon backend URL from a UI input field.

Attach this to the main menu canvas or a dedicated `MainMenu` GameObject in the `MainMenu` scene.

## Public Methods

### `public void StartGame()`

Starts the main runtime experience.

- Logs `"Pressed Start"`.
- Calls `SceneManager.LoadScene("Runtime")`.

### `public void ShowSettings()`

Loads the Settings scene.

- Logs `"Pressed Settings"`.
- Calls `SceneManager.LoadScene("Settings")`.

### `public void ShowCredits()`

Loads the Credits scene.

- Logs `"Pressed Credits"`.
- Calls `SceneManager.LoadScene("Credits")`.

### `public void ExitGame()`

Quits the application.

- Logs `"Pressed Exit"`.
- Calls `Application.Quit()`.

> Note: In the Unity Editor, `Application.Quit()` does nothing; only works in a built player.

### `public void SetURL(string url)`

Sets the Argon backend base URL at runtime.

- Assigns `APIEnv.argonURL = url`.

**Typical usage**

- Hook this up to a UI `InputField` or `TMP_InputField` in the main menu:
  - On End Edit / On Value Changed, call `MainMenuManager.SetURL` with the field text.

## Usage Notes

- All scene names (`"Runtime"`, `"Settings"`, `"Credits"`, `"MainMenu"`) must be added to the Build Settings.
- `SetURL` is a simple passthrough; validation of the URL is not performed here.