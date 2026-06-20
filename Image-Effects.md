# Image Effects Nodes

Seven stylistic and technical effect nodes, all supporting the [[Live Preview System]].

---

## Dither

**Category:** `WtlNodes/image`

Reduces color depth using classical dithering algorithms. Useful for pixel-art aesthetics, retro looks, or deliberate banding effects. Supports independent bit-depth reduction per color channel.

### How It Works

The node reduces each channel to a discrete number of levels, then uses a dithering algorithm to distribute the quantization error and make the reduction perceptually smooth.

**Available methods:**

| Method | Description |
|---|---|
| `none` | Hard quantization with no dithering — produces raw banding. |
| `bayer` | Ordered dithering using a recursively generated Bayer matrix. Produces a characteristic crosshatch pattern. The matrix is generated at runtime and cached. |
| `arithmetic_add` | Adds a structured arithmetic pattern before quantization. Produces a regular dot-pattern dither. |
| `blue_noise` | Uses blue noise (high-frequency random noise) as the dither signal. Produces the most perceptually uniform dithering with the least visible pattern. |

`dither_scale` controls the spatial frequency of the dither pattern — lower values produce finer patterns, higher values produce larger, more visible ones.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `dither_method` | ENUM | none / bayer / arithmetic_add / blue_noise | bayer | The dithering algorithm to use |
| `r_levels` | INT | 2 to 256 | 8 | Number of discrete levels for the Red channel |
| `g_levels` | INT | 2 to 256 | 8 | Number of discrete levels for the Green channel |
| `b_levels` | INT | 2 to 256 | 8 | Number of discrete levels for the Blue channel |
| `dither_scale` | FLOAT | 0.25 to 5.0 | 1.0 | Scale/frequency of the dither pattern |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Dithered image |

### Tips

- 2 levels per channel produces a pure 1-bit black-and-white style dither.
- `blue_noise` at `dither_scale = 1.0` gives the most natural-looking result for photographic images.
- `bayer` at low `r/g/b_levels` (2–4) gives the classic Game Boy screen look.

---

## Film Grain

**Category:** `WtlNodes/image`

Adds physically-inspired film grain by generating smooth noise at a controllable grain size and intensity. Seed is generated per-session and persists across previews for consistent grain during interactive adjustment.

### How It Works

1. A base noise tensor is generated from the session seed.
2. The noise is upsampled to the image size using bilinear interpolation at the specified `grain_size` (larger grain = upsampled from a coarser grid).
3. If `monochrome = true`, the same noise pattern is applied to all three channels. If `false`, independent noise is generated per channel, producing colored grain similar to colour film stock.
4. Noise is scaled by `intensity / 100` and added to the image: `output = clamp(image + noise × intensity, 0, 1)`.

The grain seed is stable within a workflow run but regenerates on each new execution, so repeated runs produce different but valid grain patterns.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `intensity` | FLOAT | 0.0 to 100.0 | 20.0 | Grain amplitude. Higher = more visible grain. |
| `grain_size` | FLOAT | 0.5 to 10.0 | 2.0 | Physical size of grain clumps. 0.5 = fine; 10.0 = large chunky grain. |
| `monochrome` | BOOLEAN | — | true | If true, identical grain on all channels (B&W film). If false, independent per-channel grain (color film). |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Image with film grain applied |

---

## Chromatic Aberration

**Category:** `WtlNodes/image`

Simulates lens chromatic aberration by shifting the red and blue channels independently from the green channel. Supports both translational shift and radial scaling with a configurable center point and falloff, accurately modelling how real lenses distort color fringing at the edges.

### How It Works

For each channel (red and blue):
1. The channel is shifted by `(offset_x, offset_y)` pixels.
2. The channel is additionally scaled around the center point `(center_x, center_y)` by its respective scale factor (`red_scale` / `blue_scale`).
3. The `falloff` parameter controls how strongly the aberration increases toward the image edges — `falloff = 0` applies the effect uniformly; higher values concentrate it at the periphery, matching real lens behaviour.

The green channel is left unchanged (it serves as the reference channel). The three channels are then recombined.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `offset_x` | INT | -100 to 100 | 0 | Horizontal pixel shift for red/blue channels |
| `offset_y` | INT | -100 to 100 | 0 | Vertical pixel shift for red/blue channels |
| `red_scale` | FLOAT | 0.5 to 1.5 | 1.0 | Radial scale factor for the red channel. Values > 1 expand; < 1 shrink. |
| `blue_scale` | FLOAT | 0.5 to 1.5 | 1.0 | Radial scale factor for the blue channel |
| `center_x` | FLOAT | 0.0 to 1.0 | 0.5 | Horizontal center of the radial aberration (normalized, 0.5 = image center) |
| `center_y` | FLOAT | 0.0 to 1.0 | 0.5 | Vertical center of the radial aberration |
| `falloff` | FLOAT | 0.0 to 2.0 | 1.0 | Edge falloff strength. 0 = uniform; higher = concentrated at edges. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Chromatic aberration applied image |

### Tips

- `offset_x = 2–5`, `red_scale = 1.01`, `blue_scale = 0.99`, `falloff = 1.5` gives a subtle but realistic lens fringing.
- Setting opposite `red_scale` / `blue_scale` values (one above 1, one below) produces the classic red-blue fringe split visible on cheap lenses.
- `center_x / center_y` away from 0.5 simulates an off-axis lens element.

---

## Film Artifacts

**Category:** `WtlNodes/image`

Adds retro film damage effects — scratches, dust, hair, light leaks, and vignette — using a pre-generated cache of artifact patterns for fast, high-quality results. All artifact types are independently controlled.

### How It Works

The node requires a pre-generated artifact cache file (`film_artifacts_cache.pkl`) located in the `image/` folder. This cache contains pre-rendered scratch patterns and hair shapes. It is loaded once into RAM on first use.

At render time, artifacts are randomly selected from the cache and composited on the image according to the seed and density parameters. The `seed` controls the random selection and placement — the same seed gives the same artifact layout on the same image.

**Artifact types:**

| Type | Control parameters | Description |
|---|---|---|
| Scratches | `scratch_density`, `scratch_max_length`, `scratch_max_width` | Vertical scratches across the frame |
| Dust | `dust_density`, `dust_max_size` | Small specks and blobs |
| Hair | `hair_density`, `hair_max_length` | Long organic curved hairs caught in the gate |
| Light leak | `light_leak_intensity` | Soft colored blobs simulating film fogging |
| Vignette | `vignette_strength` | Radial darkening toward edges |

The `intensity` parameter is a global master blend between the clean image and the fully-artifacted result.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `intensity` | FLOAT | 0 to 100 | 50.0 | Overall blend strength of all artifacts |
| `seed` | INT | 0 to 2³¹−1 | 0 | Random seed for artifact placement |
| `scratch_density` | FLOAT | 0 to 100 | 50.0 | How many scratches appear |
| `scratch_max_length` | FLOAT | 0 to 100 | 80.0 | Maximum length of scratches as % of frame height |
| `scratch_max_width` | INT | — | — | Maximum width of scratches in pixels |
| `dust_density` | FLOAT | 0 to 100 | — | Number of dust particles |
| `dust_max_size` | FLOAT | — | — | Maximum dust particle size |
| `hair_density` | FLOAT | 0 to 100 | — | Number of hair strands |
| `hair_max_length` | FLOAT | — | — | Maximum length of hair strands |
| `light_leak_intensity` | FLOAT | 0 to 100 | — | Opacity of light leak blobs |
| `vignette_strength` | FLOAT | 0 to 100 | — | Strength of edge darkening |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Image with film artifacts applied |

---

## Image Filters

**Category:** `WtlNodes/image`

A multi-mode stylistic filter node offering 11 distinct visual treatments. Each filter is fully blendable with the `strength` parameter and several have additional controls for fine-tuning.

### Available Filters

| Filter | Description |
|---|---|
| `none` | Pass-through, no effect |
| `b&w` | Desaturates to grayscale using luminance weighting |
| `sepia` | Classic brownish vintage tint |
| `duotone` | Reduces to a two-tone palette |
| `invert` | Inverts all pixel values (photographic negative) |
| `cartoon` | Edge-preserving simplification with strong edge lines |
| `sketch` | Pencil-sketch look derived from edge detection |
| `neon` | Dark background with glowing colored edges (controls: `neon_hue`, `neon_blur`) |
| `high_contrast` | Extreme contrast boost with crushed shadows and blown highlights |
| `emboss` | Emboss/relief effect showing directional luminance gradients |
| `infrared` | Simulates infrared film — foliage goes bright, skies go dark |

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `filter_type` | ENUM | (see above) | none | Which filter to apply |
| `strength` | FLOAT | 0.0 to 1.0 | 1.0 | Blend factor between original and filtered image |
| `edge_threshold` | FLOAT | 0.0 to 1.0 | 0.5 | Edge detection sensitivity (used by cartoon, sketch, neon) |
| `neon_hue` | FLOAT | 0.0 to 1.0 | 0.5 | Hue of the neon glow (0 = red, 0.33 = green, 0.66 = blue) |
| `neon_blur` | FLOAT | — | — | Glow radius for the neon filter |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Filtered image |

---

## CRT TV Effect

**Category:** `WtlNodes/image`

A full CRT monitor simulation covering every major visual characteristic of a real display — phosphor structure, beam optics, scanline mask, screen curvature, and signal artifacts. Each layer is independently controllable and all parameters are live-adjustable.

### How It Works

Effects are applied in this order:

1. **Grayscale** *(optional)*: Desaturates the image to luminance before any CRT processing. Pairs cleanly with `phosphor_tint` for a pure monochrome-phosphor look.
2. **Phosphor tint:** Shifts the image toward P31 green-phosphor character — high contrast, crushed darks, warm green highlights. At full strength the image becomes green/black with no original colour.
3. **Defocus:** Small isotropic Gaussian blur modelling electron beam spot size and aperture-grille bleed. Gives each pixel a subtle phosphor halo that softens the underlying image the way real CRT optics do.
4. **Phosphor dots:** RGB cosine triad overlay mimicking the sub-pixel structure of the phosphor screen. Each period contains a red, green, and blue cosine peak offset by a third, with a vertical sine modulation for the vertical mask structure.
5. **Halation:** Full-frame additive glow simulating light diffusion through the glass faceplate and phosphor persistence. Brighter pixels bloom into their surroundings.
6. **Bloom:** Threshold-based multi-scale glow (2% + 9% of short dimension, blended 65/35) applied to highlights only. Runs before the scanline structure so it does not produce hard kernel-edge rings.
7. **Scanlines:** Periodic dark bands matching the inter-row shadow mask — `cos(π·y / spacing)²` gives bright phosphor-row centres and dark gaps between them, with period exactly equal to `scanline_spacing` pixels.
8. **Raster beam:** Stylistic single bright line at a fixed vertical position, simulating the visible sweep of the electron beam on low-persistence phosphors. Brightness is modulated per-column by the underlying image luma, so the beam glows harder over bright content, giving it an organic horizontal ripple.
9. **Noise:** Per-session random frame noise applied before curvature so it does not appear on the black border.
10. **Barrel curvature:** Radial distortion in normalised device coordinates — produces even black borders on all sides regardless of image aspect ratio.
11. **Chromatic aberration:** Red and blue channel horizontal offset simulating electron gun misalignment.
12. **Vignette:** Radial brightness falloff toward the screen edges.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `beam_intensity` | FLOAT | 0.0 to 1.0 | 0.5 | Brightness of the raster beam trace. 0 = disabled. |
| `beam_position` | FLOAT | 0.0 to 100.0 | 50.0 | Vertical position of the beam. 0 = top, 100 = bottom. |
| `beam_width` | FLOAT | 0.3 to 20.0 | 2.0 | Core Gaussian sigma in pixels. Larger = wider, softer line. |
| `beam_glow` | FLOAT | 0.0 to 1.0 | 0.5 | Halo radius around the beam core. Uses Hann-windowed Laplacian — zero slope at boundary, invisible edge on dark backgrounds. |
| `scanline_intensity` | FLOAT | 0.0 to 1.0 | 0.3 | Darkness of the inter-row gaps in the phosphor shadow mask. |
| `scanline_spacing` | INT | 2 to 8 | 3 | Pixels per scanline period. 2 = alternating rows; higher = wider phosphor rows. |
| `curvature` | FLOAT | 0.0 to 0.5 | 0.15 | Barrel distortion amount. 0 = flat; 0.5 = very curved. |
| `chromatic_aberration` | FLOAT | 0.0 to 5.0 | 1.0 | Red/blue channel horizontal offset in pixels. |
| `halation` | FLOAT | 0.0 to 1.0 | 0.2 | Screen-glass diffusion glow intensity. |
| `bloom` | FLOAT | 0.0 to 1.0 | 0.35 | Highlight bloom strength. |
| `phosphor_tint` | FLOAT | 0.0 to 1.0 | 0.2 | Blend toward P31 green-phosphor palette. |
| `phosphor_dots` | FLOAT | 0.0 to 1.0 | 0.15 | Visibility of the RGB sub-pixel triad overlay. |
| `phosphor_dot_size` | FLOAT | 1.0 to 12.0 | 3.0 | Period of the phosphor triad in pixels. |
| `defocus` | FLOAT | 0.0 to 1.0 | 0.3 | Beam spot blur — softens the image before all other effects. |
| `noise` | FLOAT | 0.0 to 1.0 | 0.1 | Frame noise intensity. Seeded per-session for consistent noise during interactive adjustment. |
| `vignette` | FLOAT | 0.0 to 1.0 | 0.4 | Edge darkening amount. |
| `grayscale` | BOOLEAN | — | false | Desaturate to luminance before processing. Pair with `phosphor_tint` for a pure green-phosphor monochrome look. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | CRT-effect image |

### Tips

- For a subtle vintage monitor: `defocus = 0.2`, `scanline_intensity = 0.2`, `curvature = 0.05`, `vignette = 0.3`, rest low or off.
- For a green-phosphor terminal: enable `grayscale`, set `phosphor_tint = 0.8–1.0`, add some `halation` and `bloom`.
- For an extreme arcade-CRT look: high `phosphor_dots`, `scanline_intensity`, `curvature`, `bloom`, and some `noise`.
- `beam_intensity` is a stylistic effect — it represents the visible raster sweep seen on low-persistence phosphors, not standard TV scanlines. Use sparingly for a "screen in a dark room" feel.
- `phosphor_dot_size` should roughly match `scanline_spacing` × 1.5 for a physically plausible triad-to-row ratio.
- Bloom and halation are doubled in effective strength compared to their raw values to compensate for the darkening introduced by `phosphor_dots` at higher intensities.

---

## ASCII Effect

**Category:** `WtlNodes/image`

Converts an image to ASCII art rendered at full resolution, with complete control over the character set, font rendering, character-to-brightness mapping, and color reproduction. Built on PIL font rendering, supporting any system-installed font with bold and italic variants.

### How It Works

1. **Brightness-to-character mapping:** The image is divided into a grid of cells of size `char_size × char_size`. Each cell's average brightness is computed using the weighted formula: `luma = R × red_weight/255 + G × green_weight/255 + B × blue_weight/255`.
2. **Character density ramp:** On first use (or when the font changes), the node renders every printable ASCII character (32–126) in the selected font and measures their pixel density (filled pixel ratio). Characters are sorted from least dense (space) to most dense (typically `@` or `M`). This ramp is cached per font configuration.
3. **Character selection:** Each cell's luma is mapped to the character ramp to select the appropriate character.
4. **Rendering:** Each character is drawn in the cell's dominant color on the specified background using PIL's `ImageDraw.text()`. The output image is the same resolution as the input but composed entirely of rendered text characters.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `red_weight` | FLOAT | 0 to 255 | 255.0 | Red channel contribution to brightness calculation |
| `green_weight` | FLOAT | 0 to 255 | 255.0 | Green channel contribution to brightness calculation |
| `blue_weight` | FLOAT | 0 to 255 | 255.0 | Blue channel contribution to brightness calculation |
| `char_set` | ENUM | — | — | Which character set to use for the density ramp |
| `char_size` | INT | — | — | Size of each character cell in pixels |
| `background` | ENUM | black / white | black | Background color of the rendered ASCII canvas |
| `font_name` | STRING | — | — | System font name (e.g., `consolas`, `courier new`) |
| `bold` | BOOLEAN | — | false | Use bold variant of the font |
| `italic` | BOOLEAN | — | false | Use italic variant of the font |
| `spacing` | INT | — | — | Additional pixel spacing between characters |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Full-resolution ASCII art render |

### Tips

- Monospace fonts (Consolas, Courier New, Lucida Console) produce the most accurate results since all characters have equal width.
- Reduce `char_size` for finer ASCII detail; increase it for a classic large-character look.
- Adjusting the RGB weights lets you shift which tonal channel drives the character selection — useful for isolating structures from specific color ranges.
- The character density ramp is only recomputed when the font changes — subsequent renders with the same font are fast.
