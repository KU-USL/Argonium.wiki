# GameManager

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`GameManager` configures global Argonium behaviour when the runtime scene is loaded.

It controls:

- Whether **Cesium OSM** visualisation is enabled.
- Whether Argonium runs in **Cache Mode** (offline Chicago sample data) or **Live Mode** (connects to Argon backend).
- Bootstrapping of `GeofenceManager`, `FlightDeclarationManager`, and `AccessTokenManager`.

Attach this script to a central GameObject in the `Runtime` scene (e.g. `GameManager`).

## Static Fields

### `public static bool enableCesiumOSM = false;`

Controls whether the Cesium OSM tileset is active.

- When `true`, the `CesiumOSM` GameObject is enabled.
- When `false`, it is disabled.

This is also controlled from `SettingsManager`.

### `public static bool enableCacheMode = true;`

Controls whether the application uses:

- **Cache Mode** (`true`):  
  Uses local cached data (Chicago) without talking to the backend.
- **Live Mode** (`false`):  
  Enables `AccessTokenManager` and starts live UTM updates via VizUTM.

This is also controlled from `SettingsManager`.

## Inspector Fields

### `public GameObject CesiumOSM;`

Reference to the Cesium OSM tileset in the scene.

- May be left `null` if not used.
- If non-null, its active state is set based on `enableCesiumOSM`.

### `public FlightDeclarationManager FlightDeclarationManager;`

Reference to the `FlightDeclarationManager` component in the scene.

- Used to spawn flight declarations in cache mode.

### `public GeofenceManager GeofenceManager;`

Reference to the `GeofenceManager` component in the scene.

- Used to spawn geofences in cache mode.

### `public AccessTokenManager AccessTokenManager;`

Reference to the `AccessTokenManager` used for live mode.

- Enabled when `enableCacheMode == false`.

## Unity Messages

### `public void OnEnable()`

Called when the `GameManager` is enabled (e.g. when the `Runtime` scene loads).

Behaviour:

1. If `CesiumOSM` is not null:
   - Calls `CesiumOSM.SetActive(enableCesiumOSM)`.

2. If `enableCacheMode` is `true`:
   - Calls `FlightDeclarationManager.SpawnCachedData()`.
   - Calls `GeofenceManager.SpawnCachedData()`.

3. Else (live mode):
   - Enables `AccessTokenManager` (`AccessTokenManager.enabled = true;`), which will then obtain tokens and start live update loops.

## Usage Notes

- `enableCacheMode` and `enableCesiumOSM` are typically toggled from the **Settings** scene via `SettingsManager`.
- Make sure the references to the various managers and `CesiumOSM` are set in the Inspector.