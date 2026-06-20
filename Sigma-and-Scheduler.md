# Sigma and Scheduler Nodes

Two nodes for creating and inspecting sigma schedules.

---

## Dual Ease Cosine Scheduler

**Category:** `WtlNodes/sigma`

A custom sigma scheduler that applies independent cosine easing to the beginning and end of the noise schedule. The curve shape is controlled separately at the top (high-noise denoising phase) and bottom (low-noise refinement phase), allowing precise tuning of when the model commits to structure versus when it refines detail.

### Background

Standard schedulers like `cosine` or `karras` apply a fixed mathematical relationship across the full schedule. The Dual Ease Cosine Scheduler was developed through FID (Fréchet Inception Distance) measurement and ablation testing to find parameter values that perform well across a variety of models and prompts. The key insight is that the top and bottom of the sigma curve benefit from different easing strengths — the downward ramp from `sigma_max` benefits from a gentler ease-in so the model is not immediately committed to course structure, while the final convergence benefits from a sharper ease-out so fine details are locked in cleanly.

### How It Works

The scheduler generates a sequence of `steps + 1` sigma values interpolated between `sigma_max` and `sigma_min` using a hybrid cosine-power curve:

1. A normalized time axis `t ∈ [0, 1]` is created with `steps + 1` points.
2. For the upper half of the schedule (`t < 0.5`): a cosine-based easing function with exponent `rho_start` controls the curve.
3. For the lower half (`t >= 0.5`): a cosine-based easing function with exponent `rho_end` controls the curve.
4. The two halves are joined smoothly and mapped to the `[sigma_min, sigma_max]` range.
5. A final `0.0` is appended (as required by all ComfyUI sigma schedules).

The dual-exponent design means you can make the top of the schedule aggressive (fast initial denoising) while making the bottom conservative (slow, gentle final refinement), or vice versa, without affecting either half.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `steps` | INT | 1 to 10000 | 20 | Number of sampling steps. The output has `steps + 1` values. |
| `sigma_max` | FLOAT | 0.0 to 1000.0 | 14.614642 | Maximum sigma (start of denoising). Default matches SDXL's max. |
| `sigma_min` | FLOAT | 0.0 to 1000.0 | 0.02917 | Minimum sigma (end of denoising before the terminal 0). |
| `rho_start` | FLOAT | 0.1 to 10.0 | 5.5 | Easing exponent for the upper half of the schedule. Higher = more gradual initial descent. |
| `rho_end` | FLOAT | 0.1 to 20.0 | 1.2 | Easing exponent for the lower half of the schedule. Higher = more gradual final approach. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `SIGMAS` | SIGMAS | The computed sigma schedule |

### Tips

- The defaults (`rho_start = 5.5`, `rho_end = 1.2`) were selected through ablation testing. They are a solid starting point.
- **Changing `rho_start`** affects how quickly the model commits to composition and coarse structure. Higher values give it more time at high sigma.
- **Changing `rho_end`** affects the sharpness of the final refinement pass. Lower values give a sharper, faster landing.
- Do not change `sigma_max` unless you know your model's specific sigma range. Changing it without understanding the model's training distribution can significantly harm quality.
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
