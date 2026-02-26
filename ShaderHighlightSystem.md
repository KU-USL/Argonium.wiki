# ShaderHighlightSystem

**Namespace:** *(global)*  
**Inherits from:** `MonoBehaviour`

## Description

`ShaderHighlightSystem` is a reusable component for material colour-based highlighting:

- Stores a list of named highlight “effects”.
- For each effect, interpolates a material’s colour over time using an `AnimationCurve`.
- Supports looping and non-looping effects.
- Handles restoring original colours when effects stop.

It is used directly on UTM digital twins and also dynamically added by `RayCastSystem` for hover effects.

## Supporting Types

### `HighlightEffect` (struct)

A serialisable description of a single highlight effect:

- `public string effectName;`  
  Unique name used to trigger the effect (e.g. `"Hover"`, `"Select"`).

- `public Color targetColor;`  
  Target colour for the material to move towards.

- `public AnimationCurve curve;`  
  Defines interpolation over time (x = time, y = blend factor).

- `public bool loop;`  
  Whether this effect loops.

- `public int speedMultiplier;`  
  Scales the time parameter to control how fast the curve is traversed.

## Inspector Fields

### `public List<HighlightEffect> effects = new List<HighlightEffect>();`

List of all available highlight effects configured for this component.

### `public Renderer objectRenderer;`

Renderer whose materials will be affected.

- If left `null`, the component will attempt to use `GetComponent<Renderer>()` in `Start()`.

### `public int materialIndex = 0;`

Index of the material in `objectRenderer.materials` to affect when `affectAllMaterials` is `false`.

- Must be within the range of the renderer’s material array.

### `public bool affectAllMaterials = false;`

When `true`, all materials on `objectRenderer` are affected.  
When `false`, only the material at `materialIndex` is affected.

## Internal State

- A list of `Material` references for the affected materials.
- A list of original `Color` values for each material.
- `Coroutine currentCoroutine;` – the currently running interpolation coroutine.
- `string currentEffectName;` – name of the current effect.
- `bool isNonLoopingEffectRunning;` – prevents interruption of non-looping effects.
- `bool isInitialized;` – indicates whether `Start()` successfully configured materials.

## Unity Messages

### `void Start()`

Initialises the component:

1. If `objectRenderer` is `null`, tries `GetComponent<Renderer>()`.
2. If a renderer is found:
   - If `affectAllMaterials` is `true`:
     - Adds all `objectRenderer.materials` to the internal list, and stores their colours.
   - Else, if `materialIndex` is in range:
     - Adds `objectRenderer.materials[materialIndex]` and its colour.
   - Else:
     - Logs an error about material index.
   - Sets `isInitialized = true`.
3. If no renderer is found:
   - Sets `isInitialized = false`.

## Public Methods

### `public void StartEffect(string effectName)`

Starts (or switches to) the named effect.

Behaviour:

1. Looks up a `HighlightEffect` in `effects` where `effectName` matches.
2. If no such effect exists (e.g. name mismatch), does nothing.
3. If `currentCoroutine` is running with the same `effectName`, does nothing (effect already running).
4. If another effect is running and no non-looping effect is in progress:
   - Stops the current coroutine.
   - Calls `ResetToDefaultState()` to restore original colours.
5. Records `currentEffectName` and starts `InterpolateColor(effect)` as a coroutine.

### `public void StopEffect()`

Stops the current effect and restores the default state if allowed.

Behaviour:

- If a coroutine is running and there is no non-looping effect currently in progress:
  - Stops the coroutine.
  - Clears `currentCoroutine` and `currentEffectName`.
  - Calls `ResetToDefaultState()`.

### `public void ResetToDefaultState()`

Restores all affected materials to their original colours (captured at startup).

- Iterates over internal material list and assigns saved original colours.

## Coroutines

### `private IEnumerator InterpolateColor(HighlightEffect effect)`

Interpolates the material colours according to `effect`:

1. Waits until `isInitialized` is true.
2. Captures the current colours of all affected materials as `initialColors`.
3. Reads the end time of the curve (`curveEndTime`).
4. Sets `isNonLoopingEffectRunning` based on `effect.loop` (non-looping effects set this to `true`).
5. While running:
   - Evaluates the curve at the current time (`t = effect.curve.Evaluate(time)`).
   - For each affected material:
     - `material.color = Color.Lerp(initialColor, effect.targetColor, t);`
   - Increments `time` by `Time.deltaTime * effect.speedMultiplier`.
   - If `time` exceeds `curveEndTime`:
     - If `loop` is `true`:
       - Resets `time` to 0 and uses current colours as new `initialColors`.
     - Else:
       - Breaks out of the loop.
   - `yield return null;`.

6. If the effect is non-looping:
   - Ensures materials end at `effect.targetColor`.
   - Sets `isNonLoopingEffectRunning = false`.

7. Clears `currentCoroutine` and `currentEffectName`.

## Usage Notes

- Configure `effects` in the Inspector with meaningful names (e.g. `"Hover"`, `"Select"`).
- For flight declarations and drones, the same component can be reused:
  - Attach `ShaderHighlightSystem` to meshes that should react to hover/selection.
- `RayCastSystem` may also dynamically add `ShaderHighlightSystem` to objects, cloning `effects` from a “base” instance (`baseShaderHighlight`).