# UIManager

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`UIManager` coordinates runtime UI behaviour in Argonium:

- Shows information about the currently selected UTM object.
- Toggles the info panel on and off.
- Handles **Back to Main Menu** via an input action.
- Handles mode switching (Drone / Flight Declaration / Geofence), which drives layer filtering in `RayCastSystem`.

Attach this to a UI root object in the `Runtime` scene and wire up the fields in the Inspector.

## Inspector Fields

### `public TextMeshProUGUI info;`

The text UI element used to display information about the currently selected object.

- Typically bound to a text element in the Info Panel.

### `public GameObject InfoDisplay;`

The parent GameObject of the info panel UI.

- This object is toggled active/inactive to show or hide information.

### Input Actions

All are `InputActionReference` from the Input System:

- `public InputActionReference escape;`  
  Triggers “Back to Main Menu”.

- `public InputActionReference infoPanel;`  
  Toggles the info panel visibility.

- `public InputActionReference droneMode;`  
  Switches to Drone focus mode (filters raycast layers accordingly).

- `public InputActionReference flightDeclarationMode;`  
  Switches to Flight Declaration focus mode.

- `public InputActionReference geofenceMode;`  
  Switches to Geofence focus mode.

## Events

### `public static event Action<int> LayerMaskChange;`

Raised when the active UTM mode changes (Drone / Flight Declaration / Geofence).

- The `int` parameter is a layer index:
  - `10` – Drone
  - `12` – FlightDeclaration
  - `11` – Geofence

`RayCastSystem` listens to this and toggles layers in its raycast mask.

## Unity Messages

### `private void OnEnable()`

Subscribes to events:

- `RayCastSystem.OnObjectHit += DisplayText;`
- `escape.action.started += BackToMainMenu;`
- `infoPanel.action.started += ToggleDisplay;`
- `droneMode.action.started += ChangeLayerMask;`
- `flightDeclarationMode.action.started += ChangeLayerMask;`
- `geofenceMode.action.started += ChangeLayerMask;`

### `private void OnDisable()`

Unsubscribes from all of the above events and input actions.

## Public Methods

### `public void SetViewBox(string inputText)`

Currently just logs the input text:

- `Debug.Log(inputText);`

This is a placeholder for future functionality (e.g. setting a view bounding box parameter for RID/UTM calls).

### `public void ToggleDisplay(InputAction.CallbackContext obj)`

Toggles `InfoDisplay` active state when invoked from an input action.

### `public void ToggleDisplay()`

Overload without parameters (for UI button or other event):

- Calls `InfoDisplay.SetActive(!InfoDisplay.activeInHierarchy);`.

## Private Methods

### `void BackToMainMenu(InputAction.CallbackContext obj)`

Handles the escape/back action:

- Logs `"Back to Main Menu"`.
- Calls `SceneManager.LoadScene("MainMenu");`.

### `void ChangeLayerMask(InputAction.CallbackContext obj)`

Handles mode switching based on the input action name:

- If `obj.action.name == "DroneMode"`:
  - Logs `"DroneMode Changed"`.
  - Invokes `LayerMaskChange?.Invoke(10);`.

- Else if `obj.action.name == "FlightDeclarationMode"`:
  - Logs `"FlightDeclarationMode Changed"`.
  - Invokes `LayerMaskChange?.Invoke(12);`.

- Else if `obj.action.name == "GeofenceMode"`:
  - Logs `"GeofenceMode Changed"`.
  - Invokes `LayerMaskChange?.Invoke(11);`.

- Else:
  - Logs `"Unknown Action Attempted to Change the LayerMask"`.

This expects the Input Actions to be named exactly `"DroneMode"`, `"FlightDeclarationMode"`, and `"GeofenceMode"`.

### `void DisplayText(GameObject obj)`

Displays information about the selected object in the `info` text:

- Attempts to find a relevant component in the object or its parents and use its `ToString()` implementation.
- In broad terms:
  - For RID objects (Remote ID drones), it prefers a component on the parent that provides a good `ToString()` override.
  - For geofences or flight declarations, it uses their own `ToString()` methods.
- If no suitable component is found, logs that no object with the necessary components was returned.

The exact component types are determined by the implementation of `ToString()` in objects like `Geofence`, `FlightDeclaration`, and `RID`.

## Usage Notes

- `UIManager` acts as the bridge between:
  - Player input (Input System).
  - Selection events (`RayCastSystem.OnObjectHit`).
  - UI elements (info text, info panel, mode indicators).
- Scene names and layer indices must be consistent with the project:
  - The `"MainMenu"` scene must exist.
  - Layers 10, 11, and 12 should correspond to `"Drone"`, `"Geofence"`, and `"FlightDeclaration"` respectively, as used by `RayCastSystem`.