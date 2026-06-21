# Sampling Acceleration

Nodes that speed up sampling without retraining the model.

---

## Cache Accelerator

**Category:** `WtlNodes/sampling`

A training-free speed-up that patches a model to reuse cached predictions across
adjacent denoising steps. Drop it between your model loader and the guider/sampler —
it returns a patched `MODEL` and requires no other workflow changes.

### Background

Across a denoising run the diffusion model's output changes very little from one step
to the next. **Temporal feature caching** exploits this: run the model fully on some
steps, and on the steps in between predict the output instead of recomputing it.

The hook sits at the **model input/output boundary** (ComfyUI's `DIFFUSION_MODEL`
wrapper), never touching model internals. That makes it **architecture-agnostic**: the
same node accelerates SDXL (UNet) and Anima (DiT) with no setting changes.

### How It Works

The skip decision is a **fixed interval**: inside the active window the model runs
fully every `cache_interval` steps; the steps in between use a predicted output
instead. Two guards protect quality:

- **Before `start_percent`** — always full compute (coarse composition must not be cached).
- **After `end_percent`** — always full compute (fine-detail steps must not be cached).

Predictions are kept separately for each condition pass (cond / uncond) and reset at
the start of every run.

### Prediction Method

On each skipped step the node predicts the **denoised image estimate x₀** rather than
the raw model output. x₀ is the smooth, monotonically converging signal that the model
is building toward the final image — it changes slowly and predictably, so a
2-point linear extrapolation through the two most recent full-compute measurements is
highly accurate.

Two refinements make this more precise:

**Sigma-curve geometry.** At the start of every run the node polls the full sigma
schedule produced by the sampler (the same curve the Sigma Visualizer plots). Step
positions on this curve are used to place the two x₀ anchor points geometrically, so
the extrapolation respects whatever shape the scheduler produced — Karras, Dual Ease
Cosine, Power Ease — without assuming any formula.

**Adaptive extrapolation cap.** The node measures how much x₀ actually moved between
the two anchors. When x₀ is barely changing (deep in the refinement phase) the
extrapolation is allowed to reach further. When x₀ is still converging faster it
clamps conservatively. This is self-calibrating per run and per region of the schedule.

The prediction falls back to a raw delta-ratio if the model's parameterization does not
support x₀ reconstruction (e.g. v-pred). This is detected automatically on the first
full-compute step and requires no configuration.

### Why the defaults differ from native EasyCache

ComfyUI's native EasyCache defaults to caching up to `end_percent = 0.95`, reusing
stale predictions during the detail-forming steps and visibly softening the result.
This node defaults `end_percent` to **0.7**, so the last ~30% of steps are always fully
computed — the single most important quality protection.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `model` | MODEL | — | — | The model to patch. |
| `cache_interval` | INT | 1 – 10 | 2 | Recompute every N steps; reuse on the rest. `1` disables skipping (clean A/B baseline). |
| `start_percent` | FLOAT | 0.0 – 1.0 | 0.2 | Cache window start. Steps before this fraction always run fully. |
| `end_percent` | FLOAT | 0.0 – 1.0 | 0.7 | Cache window end. Steps after this fraction always run fully. |
| `verbose` | BOOLEAN | — | False | Log each skipped step to the console, including the extrapolation t and adaptive cap values. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MODEL` | MODEL | The patched model. Feed it to your guider / sampler as usual. |

### Tips

- Each run logs `skipped X/Y steps (Nx speedup)` — check the console to confirm the
  interval is firing as expected.
- If detail looks soft, **lower `end_percent`** (e.g. 0.6). This is the most impactful
  quality knob.
- For more speed, raise `cache_interval` to 3 before widening the window.
- `cache_interval = 1` is a clean baseline: the node is wired in but never skips.
- Works on both UNet (SDXL) and DiT (Anima) models with no setting changes.
- Composes additively with Torch Compile and Sage Attention: each full-compute step
  benefits from those optimizations while the node reduces how many steps run at all.
