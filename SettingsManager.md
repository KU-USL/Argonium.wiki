# SettingsManager

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`SettingsManager` powers the **Settings** scene UI:

- Binds toggles for:
  - Cylinder buffer visualisation.
  - Cesium OSM layer.
  - Cache vs live mode.
- Binds input fields for:
  - Passport URL.
  - Argon URL.
  - Client ID (Client Credentials).
  - Client Secret (Client Credentials).
- Reads current values from global state on enable and writes back when UI changes.

Attach this to a root GameObject in the `Settings` scene and wire the UI elements via the Inspector.

## Inspector Fields

### Toggles

- `public Toggle cylinderBufferToggle;`  
  Controls `FlightDeclaration.enableCylinderBuffer`.

- `public Toggle cesiumOSMToggle;`  
  Controls `GameManager.enableCesiumOSM`.

- `public Toggle cacheModeToggle;`  
  Controls `GameManager.enableCacheMode`.

### Input Fields

All are `TMP_InputField` (TextMesh Pro):

- `public TMP_InputField passportURL;`  
  Bound to `APIEnv.passportURL`.

- `public TMP_InputField argonURL;`  
  Bound to `APIEnv.argonURL`.

- `public TMP_InputField clientIDCC;`  
  Bound to `APIEnv.clientIdCC`.

- `public TMP_InputField clientSecretCC;`  
  Bound to `APIEnv.clientSecretCC`.

## Unity Messages

### `private void OnEnable()`

Initialises the UI with current global values:

- `cylinderBufferToggle.isOn = FlightDeclaration.enableCylinderBuffer;`
- `cesiumOSMToggle.isOn = GameManager.enableCesiumOSM;`
- `cacheModeToggle.isOn = GameManager.enableCacheMode;`

- `passportURL.text = APIEnv.passportURL;`
- `argonURL.text = APIEnv.argonURL;`
- `clientIDCC.text = APIEnv.clientIdCC;`
- `clientSecretCC.text = APIEnv.clientSecretCC;`

## Public Methods

### `public void EnableCylinderBuffer(bool toggle)`

- Sets `FlightDeclaration.enableCylinderBuffer = toggle;`.

### `public void EnableCesiumOSM(bool toggle)`

- Sets `GameManager.enableCesiumOSM = toggle;`.

### `public void EnableCacheMode(bool toggle)`

- Sets `GameManager.enableCacheMode = toggle;`.

### `public void SetPassportURL(string url)`

- Logs `"Set String!"`.
- Sets `APIEnv.passportURL = url;`.

### `public void SetArgonURL(string url)`

- Logs `"Set String!"`.
- Sets `APIEnv.argonURL = url;`.

### `public void SetClientIDCC(string token)`

- Logs `"Set String!"`.
- Sets `APIEnv.clientIdCC = token;`.

### `public void SetClientSecretCC(string token)`

- Logs `"Set String!"`.
- Sets `APIEnv.clientSecretCC = token;`.

## Usage Notes

- Wire the toggle `OnValueChanged(bool)` events to the `Enable*` methods.
- Wire `TMP_InputField` `OnEndEdit(string)` or `OnValueChanged(string)` events to the corresponding `Set*` methods.
- This script directly manipulates `APIEnv` and static flags on `GameManager` / `FlightDeclaration`; there is no validation or secure storage around the credentials here.