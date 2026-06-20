# Color Adjustment Nodes

Seven nodes for non-destructive image color grading, all using mathematically accurate methods and supporting the [[Live Preview System]].

---

## Brightness

**Category:** `WtlNodes/image`

Adjusts the overall luminance of an image by scaling all pixel values by a linear multiplier derived from the `brightness` parameter.

### How It Works

```
output = clamp(input × (1 + brightness / 100), 0, 1)
```

At `brightness = 0` the image is unchanged. Positive values multiply pixel values above 1.0 which are then clamped, producing a brightening effect with natural highlight rolloff. Negative values bring pixels toward zero, darkening uniformly.

This is a simple but clean linear multiply — not gamma-corrected, not log. If you want stops-accurate exposure adjustment, use the **Exposure** node instead.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `brightness` | FLOAT | -100 to 100 | 0.0 | Brightness offset. 0 = no change. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Brightness-adjusted image |

---

## Contrast

**Category:** `WtlNodes/image`

Adjusts contrast around a fixed midpoint of 0.5, expanding or compressing the tonal range symmetrically.

### How It Works

```
output = clamp(0.5 + (input − 0.5) × (1 + contrast / 100), 0, 1)
```

The 0.5 pivot means pixels at mid-gray are unaffected. Positive contrast stretches the tonal range outward (shadows get darker, highlights get brighter). Negative contrast compresses everything toward gray. This behaves like a classic S-curve flattened into a linear operation.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `contrast` | FLOAT | -100 to 100 | 0.0 | Contrast amount. 0 = no change. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Contrast-adjusted image |

---

## Exposure

**Category:** `WtlNodes/image`

Adjusts exposure in photographic stops (EV) using the physically correct exponential formula. This is the right tool when you want to match real-world camera exposure changes.

### How It Works

```
output = clamp(input × 2^exposure, 0, 1)
```

Each +1 stop doubles the pixel values; each -1 stop halves them. This matches how a real camera sensor responds to a shutter/aperture change — unlike brightness, which is a linear offset. At `exposure = 0`, output equals input exactly.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `exposure` | FLOAT | -10.0 to 10.0 | 0.0 | Exposure in EV stops. +1 = one stop brighter, -1 = one stop darker. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Exposure-adjusted image |

> **Note:** ±10 EV covers an enormous range (1024:1 ratio). In practice, ±2 to ±3 EV is typical for creative adjustment.

---

## Saturation (HSV)

**Category:** `WtlNodes/image`

Adjusts color saturation by operating in HSV color space, where saturation is a direct axis. This produces perceptually accurate results without the hue contamination that can occur with naive RGB-space saturation operations.

### How It Works

The node performs a full RGB → HSV conversion per pixel:

1. Compute `max(R, G, B)` and `min(R, G, B)` to derive `V` (value) and `S` (saturation) and `H` (hue).
2. Scale the S channel: `S_new = clamp(S × (1 + saturation / 100), 0, 1)`
3. Convert back to RGB via the HSV → RGB sector formula.

All operations are vectorized in PyTorch on the GPU. The color wheel is preserved exactly — only the chroma distance from the neutral axis changes.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `saturation` | FLOAT | -100 to 100 | 0.0 | Saturation adjustment. -100 = full desaturation (grayscale). +100 = double saturation. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Saturation-adjusted image |

---

## Hue

**Category:** `WtlNodes/image`

Rotates the hue of every pixel by a fixed number of degrees in HSV space. Useful for creative color shifts, palette swaps, or matching a target color temperature via hue rotation.

### How It Works

The same RGB → HSV pipeline as Saturation is used. After computing `H` in degrees:

```
H_new = (H + hue_shift) % 360
```

The value and saturation channels are untouched. The image is then converted back to RGB.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `hue` | FLOAT | 0 to 360 | 0.0 | Hue rotation in degrees. 0 = no change, 180 = complement. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Hue-rotated image |

> **Note:** Hue is circular — 0° and 360° are identical. A value of 180° produces the complementary color scheme.

---

## Temperature (Tanner Helland's Algorithm)

**Category:** `WtlNodes/image`

Adjusts color temperature in Kelvin using Tanner Helland's empirically derived algorithm, which models the blackbody radiation curve of natural light sources. Includes luminance preservation to prevent temperature shifts from changing perceived brightness.

### How It Works

The node maps a Kelvin value to an RGB multiplier triplet using the Tanner Helland piecewise approximation:

- **Red:** Constant at max below 6600K; follows a power law above.
- **Green:** Logarithmic curve below 6600K; power law above.
- **Blue:** Zero below 1900K; logarithmic above, capped at 6600K.

These multipliers are then **normalized against 6500K** (the D65 neutral white point) so that `temperature = 6500` produces no change to the image.

After applying the channel multipliers, **luminance is preserved**:

```
scale = original_luma / adjusted_luma
output = clamp(adjusted × scale, 0, 1)
```

This ensures a warmer or cooler grade does not accidentally brighten or darken the image — the shift is purely chromatic.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `temperature` | FLOAT | 1000 to 40000 | 6500.0 | Color temperature in Kelvin. 6500 = neutral (D65). Below = warm/orange. Above = cool/blue. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Temperature-shifted image |

### Temperature Reference

| Kelvin | Real-world equivalent |
|---|---|
| 1000–2000 K | Candle flame |
| 2700–3200 K | Tungsten bulb |
| 4000–5000 K | Morning/evening daylight |
| 5500–6500 K | Midday daylight (neutral) |
| 7000–10000 K | Overcast sky / shade |
| 10000–40000 K | Blue sky, deep shade |

---

## Highlight & Shadow

**Category:** `WtlNodes/image`

Independently adjusts the brightness of highlights and shadows while leaving the opposite tonal range largely intact. Uses HSV-space value adjustment combined with Gaussian feathering for smooth transitions between affected and unaffected zones.

### How It Works

1. Each pixel's value `V` is computed in HSV space.
2. Two tone masks are derived from `V`:
   - **Shadow mask:** `clamp((midpoint − V) / midpoint, 0, 1)` — peaks in the darkest areas.
   - **Highlight mask:** `clamp((V − midpoint) / (1 − midpoint), 0, 1)` — peaks in the brightest areas.
3. If `feather_radius > 0`, both masks are blurred with a Gaussian kernel of the specified radius to smooth the transition zones.
4. The value channel is adjusted: `V_new = V + (shadow_adj / 100 × shadow_mask) + (highlight_adj / 100 × highlight_mask)`
5. The image is reconstructed from the modified HSV values back to RGB.

The feathering is done with OpenCV's `GaussianBlur`, which means it is hardware-accelerated and produces smooth, artifact-free transitions even at large radii.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `shadow_adjustment` | FLOAT | -100 to 100 | 0.0 | Brightens (positive) or darkens (negative) shadow tones. |
| `highlight_adjustment` | FLOAT | -100 to 100 | 0.0 | Brightens (positive) or darkens (negative) highlight tones. |
| `midpoint` | FLOAT | 0.0 to 1.0 | 0.5 | The luminance threshold that divides shadows from highlights. 0.5 = mid-gray pivot. |
| `feather_radius` | FLOAT | 0 to 200 | 50.0 | Gaussian blur radius for softening mask edges. 0 = hard cutoff. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Highlight/shadow adjusted image |

### Tips

- Raising shadows while lowering highlights creates a "lifted shadow" look similar to film negative tone curves.
- Set `midpoint` below 0.5 to make the shadow mask affect a wider tonal range; above 0.5 to restrict it to very dark areas only.
- `feather_radius` of 30–80 works well for most images. Very high values (150+) can cause bleeding between zones.
