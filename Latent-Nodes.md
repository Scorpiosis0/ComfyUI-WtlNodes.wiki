# Latent Nodes

Three nodes for creating, modifying, and sampling latent tensors.

---

## Empty Latent (Advanced)

**Category:** `WtlNodes/latent`

Creates an empty latent tensor with a comprehensive preset system covering common aspect ratios and resolutions. Eliminates the need to manually calculate resolution pairs or remember which dimensions are safe for generation.

### How It Works

In Ratio Mode (`use_ratio = true`), the node provides a curated list of resolutions for each aspect ratio. All resolutions in the presets are multiples of 64, which avoids generation artifacts from misaligned latent dimensions.

In Manual Mode (`use_ratio = false`), raw width/height values are used directly (step size 64 enforces alignment).

The `orientation` toggle swaps width and height when in Ratio Mode, switching between landscape and portrait framing without changing the ratio or resolution selection.

The latent is created as a zero-filled tensor of shape `[batch, 4, height//latent_compression, width//latent_compression]`. The `latent_compression` slider defaults to 8 (correct for SD 1.x, SDXL, SD3). Adjust it if your VAE uses a different spatial downscale factor.

### Available Ratio Presets

| Ratio | Available Resolutions |
|---|---|
| 1:1 | 512×512, 768×768, 1024×1024, 1536×1536, 2048×2048 |
| 3:2 | 960×640, 1152×768, 1344×896, 1536×1024, 1728×1152, 1920×1280 |
| 4:3 | 768×576, 1024×768, 1280×960, 1536×1152, 1792×1344 |
| 5:3 | 960×576, 1280×768, 1600×960, 1920×1152 |
| 16:9 | 1024×576, 2048×1152 |
| 16:10 | 1024×640, 2048×1280 |
| 21:9 | 1344×576, 2688×1152 |
| 32:9 | 2048×576, 4096×1152 |

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `use_ratio` | BOOLEAN | false | Switch between Ratio Mode and Manual Mode |
| `orientation` | BOOLEAN | false (Landscape) | In Ratio Mode: swap width/height for portrait framing |
| `ratio` | ENUM | 1:1 | Aspect ratio selector (Ratio Mode only) |
| `resolution` | ENUM | — | Resolution selector; list updates based on selected ratio |
| `width` | INT (64 step) | 1024 | Manual width in pixels |
| `height` | INT (64 step) | 1024 | Manual height in pixels |
| `batch_size` | INT | 1 | Number of latents in the batch |
| `latent_compression` | INT (1–64) | 8 | Spatial compression factor of the VAE. 8 = SD/SDXL/SD3. Change only if your model uses a non-standard VAE downscale. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `Latent` | LATENT | Empty latent tensor |
| `Latent Width` | INT | Width in latent space (pixels ÷ latent_compression) |
| `Latent Height` | INT | Height in latent space (pixels ÷ latent_compression) |
| `Width` | INT | Width in pixels |
| `Height` | INT | Height in pixels |

The pixel dimension outputs are useful for chaining into resize or other dimension-aware nodes without hardcoding values.

---

## Add Noise to Latent

**Category:** `WtlNodes/latent`

Injects procedural noise into a latent tensor, scaled to the first sigma value of the provided schedule. Supports six noise types with very different spatial and frequency characteristics.

### How It Works

Noise is generated in PyTorch and scaled by: `noise_strength = sigma × noise_multiplier`

The `scale` parameter controls the spatial frequency of procedural noise types (Perlin, Simplex, Worley, Voronoi) — it does not affect Gaussian or White noise.

The noisy latent is: `output = input + (noise × sigma × noise_multiplier)`

### Noise Types

| Type | Characteristics |
|---|---|
| **Gaussian** | Standard normal distribution. Identical to what most samplers use internally. Frequency-flat, no spatial structure. |
| **White** | Uniform random noise in `[-1, 1]`. Slightly different distribution from Gaussian — flat spectrum. |
| **Perlin** | Classic gradient noise (Ken Perlin, 1983). Smooth, coherent, organic-looking blobs. Uses the `scale` parameter for frequency. Implemented with the quintic fade function for smooth interpolation. |
| **Simplex** | Improved Perlin noise with fewer directional artifacts. Same smooth coherent look but more isotropic. Fully vectorized in PyTorch. |
| **Worley** | Cellular noise (Steven Worley, 1996). Distance-to-nearest-point field. Produces cell-like or stone-like patterns. |
| **Voronoi** | Nearest-point region noise. Assigns each pixel the value of its closest random point. Produces flat-region mosaic patterns. |

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `latent` | LATENT | — | — | Input latent to inject noise into |
| `sigmas` | SIGMAS | — | — | Sigma schedule; the first value sets the noise scale |
| `seed` | INT | 0 to 2⁶⁴ | 0 | Random seed for reproducibility |
| `noise_type` | ENUM | (see above) | Gaussian | Which noise distribution to use |
| `noise_multiplier` | FLOAT | 0.1 to 3.0 | 1.0 | Scales noise strength relative to sigma. 1.0 = sigma-matched. |
| `scale` | FLOAT | 0.1 to 100.0 | 10.0 | Spatial frequency of procedural noise. Lower = larger features. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `Latent` | LATENT | Latent with noise injected |

### Tips

- Gaussian noise at `noise_multiplier = 1.0` is functionally equivalent to standard sampler noise initialization.
- Perlin/Simplex noise at `scale = 5–20` introduces large-scale spatial structure that can bias composition.
- Worley/Voronoi noise can produce unusual cell-like compositional biases — useful for experimental generation.
- Combine this node with a low-strength follow-up sampler pass to "steer" generation with a specific spatial noise template.

---

## Tiled Sampler (Custom Advanced)

**Category:** `sampling/custom_sampling`

A tiled sampling node that divides a large latent into overlapping tiles, samples each tile independently, and blends them back together using cosine-feathered masks and a dedicated seam-fix pass. Allows sampling resolutions far larger than VRAM would normally allow.

### How It Works

#### Tiling

The latent is divided into `n_rows × n_cols` tiles based on `tile_factor` (which determines how many tiles span the short side). Tile boundaries are computed to be as uniform as possible, with the last tile always reaching the image edge.

Each tile is sampled independently using the full sampling pipeline (noise, guider, sampler, sigmas).

#### Context Overlap

`context_size` pixels of surrounding image are included with each tile so the model can see neighboring content during generation. This drastically reduces discontinuities at tile edges compared to blind tiling.

#### Seam Blending

After all tiles are sampled, seam positions are identified (the boundaries between adjacent tiles). A **seam fix pass** is performed:

1. A cosine mask is generated centered on each seam with:
   - A flat zone of width `seam_flat_width` (mask = 1.0, full regeneration)
   - A feathered falloff of width `seam_feather` on each side (cosine ramp from 1 → 0)
2. This mask is used as an inpainting mask to re-sample the seam area, blending the two neighboring tiles.
3. `seam_fix_max_sigma` rescales the input sigmas for this pass — keeping it low (0.3–0.7) produces subtle regeneration that fixes discontinuities without overwriting tile content.

#### Tile Factor Options

The `tile_factor` controls how many tiles span the short dimension:

| Value | Short side tiles |
|---|---|
| `/2` | 2 tiles |
| `/4` | 4 tiles |
| `/8` | 8 tiles |

The long side automatically gets as many tiles as needed to cover the dimension at the derived tile size.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `noise` | NOISE | — | — | Noise source (from noise node) |
| `guider` | GUIDER | — | — | Guider (CFG, etc.) |
| `sampler` | SAMPLER | — | — | Sampler (Euler, DPM++, etc.) |
| `sigmas` | SIGMAS | — | — | Sigma schedule |
| `latent_image` | LATENT | — | — | The latent to sample into |
| `tile_factor` | ENUM | /2, /4, /8 | /2 | Number of tiles along the short side |
| `context_size` | INT | 0 to 512 | 256 | Pixels of surrounding image included as context per tile |
| `seam_flat_width` | INT | 8 to 256 | 128 | Width of the fully regenerated zone at each seam |
| `seam_feather` | INT | 0 to 256 | 128 | Feather falloff width on each side of the seam flat zone |
| `seam_fix_max_sigma` | FLOAT | 0.1 to 10.0 | 0.7 | Peak sigma for the seam fix pass. Lower = more conservative fix. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `output` | LATENT | Fully sampled and seam-fixed latent |
| `tiles` | IMAGE | Debug visualization of tile boundaries (decoded to pixel space) |

### Tips

- `tile_factor = /2` with `context_size = 256` and `seam_flat_width = 128` + `seam_feather = 128` are good defaults for 2× resolution generation.
- `seam_fix_max_sigma = 0.6–0.8` fixes most seam artifacts without changing tile content noticeably.
- Increase `context_size` if tiles look coherent individually but still show content discontinuities at boundaries.
- The `tiles` output is useful for debugging — it shows you exactly where tile boundaries fell.
- This node is in the `sampling/custom_sampling` category, not `WtlNodes` — slot it in place of the standard `SamplerCustomAdvanced` node.
