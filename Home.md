# ComfyUI-WtlNodes Wiki

A professional-grade custom node pack for ComfyUI built around accurate color science, non-destructive live preview, and deep per-parameter control across image editing, mask processing, latent manipulation, and workflow logic.

---

## Pages

### Core Concepts
- [[Live Preview System]] — How the RAM-based live preview and Apply/Skip system works across all interactive nodes

### Node Categories
- [[Color Adjustment]] — Brightness, Contrast, Exposure, Saturation, Hue, Temperature, Highlight & Shadow
- [[Depth of Field]] — Depth of Field (DOF), Camera Depth of Field (WIP)
- [[Image Effects]] — Dither, Film Grain, Chromatic Aberration, Film Artifacts, Image Filters, CRT TV Effect, ASCII Effect
- [[Image Transform]] — Image Resize, Image Rotation, Image Zoom, Image Translation
- [[Mask Nodes]] — Mask Processor, Mask Filter, Mask Resize, Mask Rotation, Mask Zoom, Mask Translation
- [[Latent Nodes]] — Empty Latent (Advanced), Add Noise to Latent, Tiled Sampler (Custom Advanced)
- [[Sigma and Scheduler]] — Dual Ease Cosine Scheduler, Power Ease Scheduler, Sigma Visualizer
- [[Sampling Acceleration]] — Cache Accelerator
- [[Preview and Compare]] — RAM Preview Image, RAM Image Compare, Blind Comparer, Image Batch, Mask Batch, Image Combiner, Mask Combiner
- [[Logic Nodes]] — Int, Float, Text, Add, Subtract, Multiply, Divide, Square, Square Root, Text Append, Int ↔ Float

---

## Quick Reference

| Category | Node Count |
|---|---|
| Color Adjustment | 7 |
| Depth of Field | 2 |
| Image Effects | 7 |
| Image Transform | 4 |
| Mask Nodes | 6 |
| Latent Nodes | 3 |
| Sigma / Scheduler | 3 |
| Sampling Acceleration | 1 |
| Preview / Compare | 7 |
| Logic | 11 |
| **Total** | **51** |

---

## Installation

```bash
cd ComfyUI/custom_nodes/
git clone https://github.com/Scorpiosis0/ComfyUI-WtlNodes.git
```

Or download the ZIP and extract into `ComfyUI/custom_nodes/`.
