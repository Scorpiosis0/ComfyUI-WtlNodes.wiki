# Sigma and Scheduler Nodes

Two nodes for creating and inspecting sigma schedules.

---

## Dual Ease Cosine Scheduler

**Category:** `WtlNodes/sigma`

A custom sigma scheduler that applies independent cosine easing to the beginning and end of the noise schedule. The curve shape is controlled separately at the top (high-noise denoising phase) and bottom (low-noise refinement phase), allowing precise tuning of when the model commits to structure versus when it refines detail.

### Background

Standard schedulers like `cosine` or `karras` apply a fixed mathematical relationship across the full schedule. The Dual Ease Cosine Scheduler was developed through FID (Fréchet Inception Distance) measurement and ablation testing to find parameter values that perform well across a variety of models and prompts. The key insight is that the top and bottom of the sigma curve benefit from different easing strengths — the downward ramp from `sigma_max` benefits from a gentler ease-in so the model is not immediately committed to coarse structure, while the final convergence benefits from a sharper ease-out so fine details are locked in cleanly.

### Tuning Methodology

The default values (`rho_start = 5.5`, `rho_end = 1.2`) were selected through a systematic ablation study using FID (Fréchet Inception Distance) as the objective metric:

- **Dataset:** CIFAR-10, 40,000 samples used for FID evaluation
- **Model:** Custom U-Net diffusion model trained on CIFAR-10 (trained for 2048 epochs)
- **FID computation:** InceptionV3 feature extraction, Fréchet distance between real and generated distributions
- **Search grid:**
  - `rho_start` swept over `[5.0, 5.25, 5.5, 5.75]`
  - `rho_end` swept over `[1.0, 1.1, 1.2]`
  - All 12 combinations evaluated with 40k generated samples each
- **Selection:** The combination producing the lowest FID score was chosen as the default

Results were exported as a heatmap over the (`rho_start`, `rho_end`) grid, with `rho_start = 5.5` and `rho_end = 1.2` emerging as the best-performing configuration.

### How It Works

The exact formula per step at normalized time `x ∈ [0, 1]`:

```
rho(x)   = rho_start + (rho_end - rho_start) * x
eased(x) = ((1 + cos(π * x)) / 2) ^ rho(x)
sigma(x) = sigma_max - (sigma_max - sigma_min) * (1 - eased(x))
```

The exponent `rho` transitions linearly from `rho_start` at the beginning of the schedule to `rho_end` at the end. Because it modulates the power applied to the cosine term, it non-linearly reshapes how quickly sigma descends at each phase:

- High `rho_start` → slow initial descent → model spends more time at high noise levels, allowing more exploration before committing to structure
- Low `rho_end` → fast final convergence → model sharpens details quickly at the end

After computing all steps, a final `0.0` is appended to terminate denoising (standard for all ComfyUI sigma schedules). A minimum spacing of `1e-4` is enforced between consecutive sigma values to prevent SDE instability.

The dual-exponent design means you can tune each phase completely independently, unlike fixed-exponent schedulers where a single `rho` affects the entire curve uniformly.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `steps` | INT | 1 to 10000 | 20 | Number of sampling steps. The output has `steps + 1` values. |
| `sigma_max` | FLOAT | 0.0 to 1000.0 | 14.614642 | Maximum sigma (start of denoising). Overridden by `model` if connected. |
| `sigma_min` | FLOAT | 0.0 to 1000.0 | 0.02917 | Minimum sigma (end of denoising before the terminal 0). Overridden by `model` if connected. |
| `rho_start` | FLOAT | 0.1 to 10.0 | 5.5 | Easing exponent for the upper half of the schedule. Higher = more gradual initial descent. |
| `rho_end` | FLOAT | 0.1 to 20.0 | 1.2 | Easing exponent for the lower half of the schedule. Higher = more gradual final approach. |
| `model` *(optional)* | MODEL | — | — | When connected, reads `sigma_max` and `sigma_min` directly from the model's sampling config. Required for models loaded as diffusion models (e.g. Flux, Aura, Anima) that have non-standard sigma ranges. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `SIGMAS` | SIGMAS | The computed sigma schedule |

### Tips

- The defaults (`rho_start = 5.5`, `rho_end = 1.2`) were selected through ablation testing. They are a solid starting point.
- **Changing `rho_start`** affects how quickly the model commits to composition and coarse structure. Higher values give it more time at high sigma.
- **Changing `rho_end`** affects the sharpness of the final refinement pass. Lower values give a sharper, faster landing.
- **Connect `model` when using diffusion-model checkpoints** (Flux, Aura, Anima, etc. loaded via a diffusion model loader rather than a standard checkpoint). These models have different sigma ranges than the SDXL defaults, so the manual `sigma_max`/`sigma_min` values will produce black or broken images without this connection.
- When `model` is connected, the `sigma_max` and `sigma_min` inputs are ignored — the node reads the correct values from the model automatically.
- Do not change `sigma_max` / `sigma_min` manually unless you know your model's specific sigma range and are not using the `model` input.
- `sigma_min` can be reduced slightly (e.g., `0.01`) for slightly crisper results, or raised slightly to avoid over-processing at the very end.
- Use the **Sigma Visualizer** node to inspect the curve shape before using it in a full generation.

---

## Sigma Visualizer

**Category:** `WtlNodes/sigma`

Renders a sigma schedule as a chart image displayed directly in the node preview. An output-only utility with no return value — its sole purpose is to visualize the shape of a sigma curve for inspection.

### How It Works

The node receives a SIGMAS tensor, converts it to a NumPy array, and generates a line plot using PIL. The chart is saved to a temp directory with a unique filename (derived from the hash of the sigma values + microsecond timestamp) to ensure it always updates in the preview.

The image is displayed via ComfyUI's standard `ui.images` mechanism and shown in the node's preview panel in real time.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `sigmas` | SIGMAS | Any sigma schedule to visualize |

### Outputs

None — this is an output-only node (`OUTPUT_NODE = True`). Connect it in parallel with your sampler, not in series.

### Tips

- Connect the output of any scheduler (Dual Ease Cosine, Karras, Exponential, etc.) directly to this node to inspect the curve shape without modifying the workflow.
- Useful for comparing two different schedulers side by side — just duplicate the node and connect each to a different sigma source.
- The chart updates every time the graph runs, so you can adjust scheduler parameters and immediately see the curve change.
