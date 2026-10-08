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

The hook sits where the sampler asks for the **denoised estimate of each conditioning**
(ComfyUI's `calc_cond_batch`), never touching model internals. Every model ComfyUI can
sample goes through that point, and the values there are already denoised x₀ in full
precision. That makes the node **universal**: UNet or DiT (SDXL, Anima, Flux, SD3, …),
any parameterization (eps, v-prediction, flow), any precision (fp16, bf16, fp32). On a
skipped step nothing model-side runs at all — ControlNet and adapters are skipped too.

### How It Works

The skip decision is a **fixed interval**: inside the active window the model runs
fully every `cache_interval` sampler evaluations; the ones in between use a predicted
output instead. Two guards protect quality:

- **Before `start_percent`** — always full compute (coarse composition must not be cached).
- **After `end_percent`** — always full compute (fine-detail steps must not be cached).

Both are fractions of the sampling steps, whatever the scheduler: with 40 steps,
`0.2`–`0.8` means steps 9–32. Each run logs the exact steps the window covers.

Predictions are kept separately for each conditioning (cond / uncond) and for each
pass of an evaluation — extra guidance passes (PAG, SAG, Skip Layer Guidance) and
context windows each get their own history. Everything resets at the start of every run.

### No Fallback

The node never swaps in a lower-quality approximation:

- If a planned skip can't be predicted properly (not enough history yet, the prompt
  switched mid-run, a guidance pass appeared or changed), that evaluation simply runs
  for real. You lose a little speed, never quality, and the end-of-run log says why.
- If the sampling path can't be cached at all (a sampler or guider that doesn't go
  through `calc_cond_batch`, or a sigma schedule that isn't a decreasing curve, such as
  flipped or restart sigmas), the node **stops with an error** instead of silently doing
  nothing.

### Prediction Method

On each skipped step the node predicts the **denoised image estimate x₀** rather than
the raw model output. x₀ is the signal the model is building toward the final image,
and it is predicted by extrapolating the trend of the most recent full-compute
measurements. Coarse structure and fine detail are predicted differently:

- **Coarse structure** (composition, shapes, colour areas) is extrapolated only as far
  as the trend has actually been holding (direction-aware, below), which keeps layout
  faithful to the uncached image.
- **Fine detail** (texture, edges) uses plain linear extrapolation, whose slight
  overshoot reads as crispness rather than drift.

The two are split with a soft spatial blur of about 2 latent pixels (≈16 image pixels).

The refinements:

**Sigma-curve geometry.** At the start of every run the node polls the full sigma
schedule produced by the sampler (the same curve the Sigma Visualizer plots). Step
positions on this curve are used to place the two x₀ anchor points geometrically, so
the extrapolation respects whatever shape the scheduler produced — Karras, Dual Ease
Cosine, Power Ease — without assuming any formula. Evaluations that fall between
schedule points (the midpoints of DPM++ 2S / SDE samplers) get a fractional position
instead of being snapped to the nearest step.

**Direction-aware extrapolation.** From the last three full computes the node measures
how much of the previous x₀ move the latest move continued. A steady trend is
extrapolated fully; a move that reversed means x₀ is oscillating, so it is held instead;
anything in between goes partway. This is done separately for the uncond prediction and
for the CFG guidance difference (cond − uncond): with strong CFG (e.g. SDXL at cfg 6) the
guidance part zig-zags from step to step while the base trends smoothly, and plain
linear extrapolation of it overshoots — which showed up as slightly oversaturated
results. Until three full computes exist, planned skips simply run for real.

Measured against uncached runs at interval 2 (composition = PSNR after 8× downscale,
higher = closer layout; detail = fine-texture energy vs the uncached image):

| | Composition | Detail |
|---|---|---|
| SDXL, plain linear (original method) | 25.15 dB | +4.3% |
| SDXL, this node | 26.11 dB | +6.0% |
| Anima, plain linear (original method) | 37.73 dB | −0.7% |
| Anima, this node | 37.54 dB | −1.2% |

On SDXL the node keeps the layout closer to the uncached image while staying at least
as crisp as plain linear extrapolation; on Anima the two are about equal.

### Why the defaults differ from native EasyCache

ComfyUI's native EasyCache defaults to caching up to `end_percent = 0.95`, reusing
stale predictions during the detail-forming steps and visibly softening the result.
This node defaults `end_percent` to **0.8**, so the last ~20% of steps are always fully
computed — the single most important quality protection.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `model` | MODEL | — | — | The model to patch. |
| `cache_interval` | INT | 1 – 10 | 2 | Recompute every N model evaluations; predict the rest. `1` disables skipping (clean A/B baseline). |
| `start_percent` | FLOAT | 0.0 – 1.0 | 0.2 | Cache window start, as a fraction of the sampling steps. Steps before it always run fully. |
| `end_percent` | FLOAT | 0.0 – 1.0 | 0.8 | Cache window end, as a fraction of the sampling steps. Steps after it always run fully. |
| `verbose` | BOOLEAN | — | False | Log every evaluation (computed / predicted) to the console. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MODEL` | MODEL | The patched model. Feed it to your guider / sampler as usual. |

### Tips

- At the start of each run the console shows which steps the window covers
  (`window: [0.2, 0.8] = steps 9-32 of 40`), and at the end
  `N model evals: X predicted, Y computed (Zx fewer model calls)` — check them to confirm
  the interval is firing as expected. Samplers like Heun or
  DPM++ 2S/SDE make two model evaluations per step, so they show about twice as many
  evals as steps.
- If detail looks soft, **lower `end_percent`** (e.g. 0.6). This is the most impactful
  quality knob.
- For more speed, raise `cache_interval` to 3 before widening the window.
- `cache_interval = 1` is a clean baseline: the node is wired in but never skips.
- Works on any model with no setting changes — UNet or DiT, eps, v-prediction or flow,
  fp16, bf16 or fp32.
- Composes additively with Torch Compile and Sage Attention: each full-compute step
  benefits from those optimizations while the node reduces how many steps run at all.
- Use one Cache Accelerator per model chain; applying it twice stops with an error.
