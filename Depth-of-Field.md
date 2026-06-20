# Depth of Field Nodes

Two nodes for applying depth-map-driven blur effects, ranging from a fast lightweight version to a full camera-simulation system with bokeh shape control and highlight blooming.

---

## Depth of Field (DOF)

**Category:** `WtlNodes/image`

A depth-map-based blur node that computes a per-pixel blur mask from a grayscale depth image and applies Gaussian blur weighted by that mask. Fast, predictable, and effective for most depth-of-field needs.

### How It Works

For each image in the batch:

1. **Depth normalization:** The depth map is normalized to `[0, 1]` regardless of its original range: `depth = (depth − min) / (max − min)`.
2. **Focus zone definition:** A hard in-focus zone is defined as `[focus_depth − hard_focus_range, focus_depth + hard_focus_range]`. Pixels within this zone have zero blur.
3. **Blur mask computation:**
   - Pixels below the hard zone: `blur_mask = (hard_zone_min − depth) / focus_range`
   - Pixels above the hard zone: `blur_mask = (depth − hard_zone_max) / focus_range`
   - The result is clamped to `[0, 1]`, giving a smooth ramp from sharp to fully blurred.
4. **Edge fix:** If `edge_fix > 0`, a morphological **closing** (dilate → erode) pass with an elliptical kernel is applied to the blur mask. This can help produce cleaner, tighter edges around the in-focus zone on some depth models.
5. **Blur application:** A Gaussian kernel is computed from `blur_strength`. Each pixel is blended: `result = original × (1 − blur_mask) + blurred × blur_mask`.

All heavy lifting (blur kernel, numpy operations) runs on CPU with OpenCV.

The node also outputs the **blur mask** as a MASK, which can be used downstream to selectively composite, inpaint, or further process blurred/sharp zones.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | The image to blur |
| `depth_map` | IMAGE | — | — | Grayscale or RGB depth map. Multi-channel maps are averaged to single channel. |
| `focus_depth` | FLOAT | 0.0 to 1.0 | 0.5 | The depth value that is perfectly in focus. 0 = background, 1 = foreground (model-dependent). |
| `blur_strength` | FLOAT | 0.0 to 100.0 | 10.0 | Maximum Gaussian blur radius in pixels. Higher = more blur on out-of-focus areas. |
| `hard_focus_range` | FLOAT | 0.0 to 0.5 | 0.0 | Size of the hard in-focus zone around `focus_depth`. Pixels within this range get zero blur. |
| `focus_range` | FLOAT | 0.0 to 1.0 | 0.25 | Falloff distance — how many depth units it takes to ramp from sharp to fully blurred. |
| `edge_fix` | INT | 0 to 5 | 0 | Closing kernel size (dilate→erode) applied to the blur mask. Fills thin unblurred strips at depth boundaries. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `image` | IMAGE | Depth-blurred image |
| `blur_mask` | MASK | The computed blur mask (0 = sharp, 1 = fully blurred) |

### Tips

- **Depth map polarity varies by model.** Some models output 0 = near, 1 = far (inverse depth). If your blur appears on the wrong objects, try `focus_depth = 1 - desired_depth`.
- **Depth Anything V2** works reliably for most scenes. **DepthPro** produces sharper object boundaries, especially for characters.
- `edge_fix = 2–3` can help get cleaner, tighter edges around the in-focus zone on some depth models. Leave at 0 if edges already look clean. Note that higher values may clip small features like hair strands into the blurred region — use `in_focus_mask_fix` to recover them.
- The output `blur_mask` is useful for selective compositing — e.g., feeding it to an inpaint node to only regenerate out-of-focus regions.

---

## Camera Depth of Field (WIP)

**Category:** `WtlNodes/image`

A full camera-simulation depth-of-field system with physically shaped bokeh kernels, highlight bloom, depth-aware multi-level blur, and multiple mask outputs for downstream use. Significantly more powerful and configurable than the basic DOF node.

> **WIP:** This node is in active development. Results are high quality but some parameter combinations may produce unexpected output.

### How It Works

The node operates in two blur modes selectable via `depth_aware_blur`:

#### Flat Blur Mode (`depth_aware_blur = false`)

A single bokeh-shaped kernel of size derived from `blur_strength` is convolved with all out-of-focus regions simultaneously. Out-of-focus pixels are masked before convolution to prevent sharp in-focus areas from bleeding into the bokeh.

The convolution uses PyTorch's `F.conv2d` on GPU, making it fast even at high blur strengths.

#### Depth-Aware Blur Mode (`depth_aware_blur = true`)

8 blur levels are computed, with kernel sizes linearly interpolated from 1px up to `max_kernel` (derived from `blur_strength`). Each pixel is blended between its two nearest blur levels based on its actual blur mask value. This produces smooth, graduated bokeh that mimics how a real lens blurs objects at varying distances.

#### Bokeh Kernel Shapes

Three aperture shapes are available, each implemented as a 2D convolution kernel:

| Shape | Description |
|---|---|
| `circle` | Circular disk (standard lens aperture) |
| `hexagon` | Six-sided aperture (common in many camera lenses) |
| `octagon` | Eight-sided aperture (high-end cinema lenses) |

Kernels are normalized so total energy is preserved.

#### Highlight Blooming

When `highlight_factor > 0`, bright pixels receive extra weight in the bokeh convolution — this simulates how film and real lenses make highlights "glow" more in the bokeh. The effect is controlled by:

- `highlight_threshold_low` / `highlight_threshold_high`: The luminance range within which pixels are considered highlights.
- `highlight_factor`: How much extra weight bright pixels receive (exponential scaling).

#### In-Focus Mask Fix

`in_focus_mask_fix` dilates the sharp/in-focus mask by N pixels to fix the common artifact where sharp object edges show bokeh fringe due to depth map imprecision. The dilated border zone is processed separately.

#### Blur Fixed Edge (`blur_fixed_edge`)

When enabled, the border zone between in-focus and out-of-focus areas receives a gentle 5×5 Gaussian blur instead of being left fully sharp. This softens the transition and removes the "cutout" look on object edges.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | The image to blur |
| `depth_map` | IMAGE | — | — | Depth map image |
| `focal_point` | FLOAT | 0.0 to 1.0 | 0.5 | The depth value in perfect focus |
| `blur_strength` | FLOAT | 0.0 to 100.0 | 10.0 | Maximum blur kernel size |
| `focal_plane` | FLOAT | 0.0 to 0.5 | 0.0 | Hard in-focus zone half-width around `focal_point` |
| `focus_falloff` | FLOAT | 0.0 to 1.0 | 0.25 | Depth units over which blur ramps from 0 to max |
| `edge_fix` | INT | 0 to 5 | 0 | Closing (dilate→erode) on the blur mask — fills thin unblurred strips at depth boundaries |
| `in_focus_mask_fix` | INT | 0 to 10 | 0 | Dilates the in-focus zone by N pixels — extends the sharp cutout to catch fine edges (hair, fur) the depth model under-segmented |
| `bokeh_shape` | ENUM | circle / hexagon / octagon | circle | Shape of the simulated lens aperture |
| `highlight_factor` | FLOAT | 0.0 to 1.0 | 0.0 | Strength of highlight bloom in bokeh areas |
| `highlight_threshold_low` | FLOAT | 0.0 to 1.0 | 0.0 | Luminance lower bound for highlight detection |
| `highlight_threshold_high` | FLOAT | 0.0 to 1.0 | 1.0 | Luminance upper bound for highlight detection |
| `depth_aware_blur` | BOOLEAN | — | false | Enable 8-level depth-graduated blur for smooth bokeh falloff |
| `blur_fixed_edge` | BOOLEAN | — | false | Apply soft blur to the in-focus/out-of-focus border zone |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `image` | IMAGE | Depth-blurred image with bokeh |
| `blur_mask` | MASK | Per-pixel blur amount (0 = sharp, 1 = fully blurred) |
| `in_focus_mask` | MASK | Binary mask of pixels considered in-focus |
| `out_of_focus_mask` | MASK | Binary mask of pixels considered out-of-focus |
| `border_mask` | MASK | Pixels in the transition zone between sharp and blurred |

The four mask outputs allow for highly targeted downstream compositing, inpainting, or further processing of specific depth zones.

### Tips

- Start with `depth_aware_blur = false` for speed, then enable it for final renders when you want smooth bokeh gradients.
- `in_focus_mask_fix = 2–5` typically fixes most depth-map edge halo issues.
- `bokeh_shape = hexagon` with `highlight_factor = 0.3–0.5` produces a natural cinematic look.
- Depth Anything V2 and DepthPro are the recommended depth models. DepthPro gives sharper object boundaries; Depth Anything V2 is more stable for complex scenes.
- The `blur_mask` output can be used with any compositing node to blend the DOF result with the original image at custom strengths.
