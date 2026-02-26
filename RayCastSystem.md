# RayCastSystem

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`RayCastSystem` handles pointing and selection in the Argonium runtime:

- Casts rays from the mouse cursor or screen centre (for gamepad).
- Tracks **hover** and **selection** states.
- Applies visual highlighting effects via `ShaderHighlightSystem` on UTM digital twins (Drones, Geofences, Flight Declarations).
- Raises an event when an object is selected, which `UIManager` uses to display info.

This class is explicitly marked in its comments as a candidate for refactor due to branching complexity.

## Public Fields

### `public bool hoverEnabled = false;`

Flag for enabling/disabling hover logic.  
Currently the guarding `if (!hoverEnabled) return;` in `Update()` is commented out, so hover is always active, but this field is available for future use.

### `public bool objectSelected = false;`

Indicates whether an object is currently selected.

### `public InputActionReference test;`

Input action used primarily for testing.

- Subscribed via `test.action.started += Fire;`.
- When triggered, logs `"Button Pressed!"`.

### `public InputActionReference select;`

Input action for **selection** (e.g. mouse click or gamepad button).

- Subscribed via `select.action.started += SelectObject;`.

### `public PlayerInput playerInput;`

Reference to the `PlayerInput` component (from the Input System).

- Used to inspect `currentControlScheme`:
  - `"KeyboardAndMouse"` vs gamepad schemes.

### `public ShaderHighlightSystem baseShaderHighlight;`

A reference highlight profile to copy from when adding `ShaderHighlightSystem` components dynamically to hovered objects.

- Its `effects` list is cloned when runtime components are added.

## Events

### `public static event Action OnObjectHit;`

Raised when an object is successfully selected by a raycast.

- Invoked with the selected collider’s `GameObject` as argument.
- `UIManager` listens to this event to update the info panel.

## Internal State

These are private in code but important for understanding behaviour:

- `GameObject currentHover, previousHover;`  
  Track the currently hovered and previously hovered objects.

- `GameObject currentSelection, previousSelection;`  
  Track current and previous selections for proper effect cleanup.

- `int layerMask;`  
  Bitmask of layers considered for raycasting.

  - Initialised in `Start()` as the mask for `"Drone"`, `"Geofence"`, and `"FlightDeclaration"`.

- `Ray hoverRay;`  
  Cached ray for hover logic.

## Public Methods

### `public void RecalculateMask(int mask)`

Toggles a layer in the internal `layerMask` used for raycasting.

- Uses bitwise XOR: `layerMask ^= (1 << mask);`.
- Intended to be called with a layer index (e.g. `10` for Drone, `11` for Geofence, `12` for FlightDeclaration).
- `UIManager.LayerMaskChange` invokes this method.

## Unity Messages

### `private void OnEnable()`

- Subscribes input and UI events:
  - `test.action.started += Fire;`
  - `select.action.started += SelectObject;`
  - `UIManager.LayerMaskChange += RecalculateMask;`

### `private void OnDisable()`

- Unsubscribes:
  - `test.action.started -= Fire;`
  - `select.action.started -= SelectObject;`
  - `UIManager.LayerMaskChange -= RecalculateMask;`

### `void Start()`

- Initialises `layerMask` with:

      LayerMask.GetMask("Drone", "Geofence", "FlightDeclaration");

### `void Update()`

Per-frame hover handling:

1. Determine whether we are in `"KeyboardAndMouse"` control scheme:
   - If so, cast from `Camera.main.ScreenPointToRay(Input.mousePosition)`.
   - Else, cast from the screen centre (`new Vector2(Screen.width / 2, Screen.height / 2)`).
2. Call `HandleHover(hoverRay)`.

(There is commented-out support for `hoverEnabled` gating.)

## Private Methods

### `private void Fire(InputAction.CallbackContext obj)`

Test callback: logs `"Button Pressed!"`.

### `private void SelectObject(InputAction.CallbackContext obj)`

Handles input for selection:

1. Chooses a ray (mouse or screen centre) based on `playerInput.currentControlScheme`.
2. Calls `HandleSelect(ray)`.

### `void HandleSelect(Ray ray)`

Performs selection raycast:

- Casts `Physics.Raycast(ray, out hit, Mathf.Infinity, layerMask)`.
- If an object is hit:
  - If the hit collider is on the `"FlightDeclaration"` layer, treat the **parent** GameObject as the selection (flight declarations are composed of children).
  - Otherwise use the collider’s GameObject.
  - If `currentSelection == previousSelection`, return (no change).
  - If the object has a highlighting component (e.g. `ShaderHighlightSystem` on itself or children):
    - Stop effects on the previous selection (including child effects for flight declarations).
    - Start `"Select"` effect on the new selection:
      - For flight declarations: iterate children and call `StartEffect("Select")` where active.
      - For single objects: call `StartEffect("Select")` on the component.
  - Invoke `OnObjectHit` with the collider’s GameObject.
  - Update `previousSelection`, set `objectSelected = true`.

- If there is no valid highlight component:
  - Ensure any previous selection’s effect is stopped and state is reset.

- If the raycast hits nothing:
  - Stop and clear previous selection highlights and reset selection state.

### `void HandleHover(Ray ray)`

Very similar to `HandleSelect`, but manages **hover** instead of selection:

- Raycast using `layerMask`.
- Resolve flight declaration vs. simple object:
  - For `"FlightDeclaration"` layer, use parent GameObject as `currentHover`.
- Early bail-outs:
  - If `currentHover == previousHover`, return.
  - If `currentHover == previousSelection`, return (don’t re-hover selected object).
- If the object already has a highlight component:
  - Stop hover effect on `previousHover` (if it’s different from `previousSelection`).
  - Start `"Hover"` effect on the new hover object (or its children for flight declarations).
- If the object does *not* have a highlight component:
  - Dynamically add `ShaderHighlightSystem`:
    - Clone `effects` from `baseShaderHighlight`.
    - Adjust one effect’s `targetColor` to a darkened variant of the base material colour.
    - Start `"Hover"` effect.
- If the raycast hits nothing:
  - Stop hover effect on `previousHover` (unless it is the current selection).
  - Clear hover state.

### `string GetHierarchyPath(Transform transform)`

Utility used for debug logging:

- Walks up the transform parent chain and builds a string like:

      Root/Parent/Child/HitObject

## Usage Notes

- Requires properly set up layers `"Drone"`, `"Geofence"`, `"FlightDeclaration"`.
- Interactive highlighting depends on:
  - Objects having a `ShaderHighlightSystem` component, **or**
  - `baseShaderHighlight` being defined so `RayCastSystem` can add one at runtime.
- `UIManager` relies on `OnObjectHit` to display information about the selected object.