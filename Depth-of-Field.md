# Camera Depth of Field

**Category:** `WtlNodes/image`

A full camera-simulation depth-of-field system with physically shaped bokeh kernels, highlight bloom, 8-level depth-graduated blur, and multiple mask outputs for downstream compositing.

---

## How It Works

### Depth mask computation

The depth map is normalized to `[0, 1]`. A hard in-focus zone `[focal_point − focal_plane, focal_point + focal_plane]` is defined — pixels within it get zero blur. Outside that zone the blur mask ramps linearly with depth distance divided by `focus_falloff`, clamped to `[0, 1]`.

If `edge_fix > 0`, a morphological closing (dilate → erode) pass is applied to the blur mask to fill thin unblurred strips at depth boundaries.

### Depth-graduated bokeh

8 blur levels are computed, with bokeh kernel sizes linearly interpolated from 1 px up to `max_kernel` (derived from `blur_strength`). Each pixel is blended between its two nearest levels based on its blur mask value. This produces smooth, graduated bokeh that closely mimics how a real lens blurs objects at varying distances — pixels barely out of focus get a small COC, pixels far from the focal plane get the full kernel.

Before each convolution, in-focus pixels are zeroed in the input so they do not leak sharpness into the background bokeh (masked convolution technique). The sum of kernel weights over non-zeroed pixels is tracked and used to normalize the output, preserving correct energy near focus boundaries.

### Bokeh kernel shapes

| Shape | Description |
|---|---|
| `circle` | Circular disk — standard camera aperture |
| `hexagon` | Six-sided aperture — common in many camera lenses |
| `octagon` | Eight-sided aperture — high-end cinema lenses |

All kernels are energy-normalized.

### Highlight blooming

When `highlight_factor > 0`, pixels within `[highlight_threshold_low, highlight_threshold_high]` luminance receive exponentially higher weight in the bokeh convolution. This simulates how real lenses and film cause bright highlights to glow more prominently in out-of-focus areas.

### In-focus mask fix

`in_focus_mask_fix` dilates the sharp zone by N pixels before blurring. This catches fine edges (hair, fur, thin outlines) that the depth model under-segmented. The dilated zone becomes the `border_mask` output and is processed separately from both sharp and blurred regions.

---

## Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | The image to blur |
| `depth_map` | IMAGE | — | — | Depth map. Multi-channel maps are averaged to single channel. Polarity is model-dependent. |
| `focal_point` | FLOAT | 0.0 to 1.0 | 0.5 | The depth value in perfect focus |
| `blur_strength` | FLOAT | 0.0 to 100.0 | 10.0 | Maximum bokeh kernel size in pixels |
| `focal_plane` | FLOAT | 0.0 to 0.5 | 0.0 | Hard in-focus zone half-width around `focal_point`. Pixels within this range get zero blur. |
| `focus_falloff` | FLOAT | 0.0 to 1.0 | 0.25 | Depth units over which blur ramps from 0 to max |
| `in_focus_mask_fix` | INT | 0 to 10 | 0 | Dilates the in-focus zone by N pixels — extends the sharp cutout to catch fine edges the depth model under-segmented |
| `bokeh_shape` | ENUM | circle / hexagon / octagon | circle | Shape of the simulated lens aperture |
| `highlight_factor` | FLOAT | 0.0 to 1.0 | 0.0 | Strength of highlight bloom in bokeh areas |
| `highlight_threshold_low` | FLOAT | 0.0 to 1.0 | 0.0 | Luminance lower bound for highlight detection |
| `highlight_threshold_high` | FLOAT | 0.0 to 1.0 | 1.0 | Luminance upper bound for highlight detection |
| `preview_mode` | ENUM | blur_mask / in_focus_mask / image | blur_mask | What to display in the live RAM preview: the grayscale blur amount map, the binary in-focus zone, or the fully blurred result |
| `apply_type` | ENUM | — | none | Interactive mode. See [[Live Preview System]]. |

---

## Outputs

| Output | Type | Description |
|---|---|---|
| `image` | IMAGE | Depth-blurred image with bokeh |
| `blur_mask` | MASK | Per-pixel blur amount (0 = sharp, 1 = fully blurred) |
| `in_focus_mask` | MASK | Binary mask of pixels considered in-focus (includes border zone) |
| `out_of_focus_mask` | MASK | Binary mask of pixels considered out-of-focus |
| `border_mask` | MASK | Pixels in the transition zone added by `in_focus_mask_fix` |

The four mask outputs allow for targeted downstream compositing, inpainting, or further processing of specific depth zones.

---

## Tips

- **Depth map polarity varies by model.** Some models output 0 = near, 1 = far. If blur appears on the wrong objects, try `focal_point = 1 − desired_focal_point`.
- **Depth Anything V2** is stable for complex scenes. **DepthPro** gives sharper object boundaries, especially for characters.
- `in_focus_mask_fix = 2–5` typically fixes most depth-map edge halo issues around characters.
- `bokeh_shape = hexagon` with `highlight_factor = 0.3–0.5` produces a natural cinematic look.
- `blur_mask` output can feed any compositing node to blend the DOF result with the original at a custom strength.
