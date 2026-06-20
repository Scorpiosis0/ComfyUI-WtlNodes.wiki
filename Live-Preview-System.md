# Live Preview System

The live preview system is a core architectural feature shared by most nodes in this pack. It allows you to adjust sliders and see the result in real time while the ComfyUI workflow is paused — without re-queuing the entire graph.

---

## How It Works

When a node is executing and `apply_type` is set to an interactive mode, the node **holds the workflow thread open** and enters a polling loop. During this loop:

1. The node immediately computes and sends a preview image to the node's display using in-memory (RAM) transfer — no files written to disk.
2. As you move sliders in the UI, the frontend sends the new parameter values to a backend route (`/tgsz_params`), which stores them in a per-node in-memory store.
3. The polling loop detects the parameter change, recomputes the result, and pushes a new preview — all while the workflow is still "running" on that node.
4. When you click **Apply**, the node records the current slider values, exits the loop, and outputs the final result downstream to the rest of the workflow.
5. If you click **Skip**, the node passes the original input through unchanged and exits immediately.

This means you can freely adjust color grading, blur depth, effects intensity, and so on and only commit when you are satisfied — with zero re-queuing cost.

---

## The `apply_type` Parameter

Every interactive node exposes an `apply_type` dropdown:

| Value | Behavior |
|---|---|
| `none` | Pauses the workflow and previews images **one by one**. For each image you get Apply/Skip buttons before the node moves to the next. |
| `auto_apply` | Applies the widget values directly with no pause and no preview loop — pure automatic mode for pipelines. |
| `apply_all` | Pauses the workflow and previews the **entire batch at once**. One Apply/Skip decision applies to all images. |

> **Tip:** Use `auto_apply` for automated pipelines where no manual intervention is needed. Use `none` to step through each image in a batch individually. Use `apply_all` to treat the whole batch as one unit.

---

## Processing Time Display

The node UI displays the processing time (in milliseconds) for the last preview computation. This helps you understand whether interactive use is practical for your hardware and image size before committing to a mode.

---

## RAM-Only Transfer

Previews are sent directly to the browser via WebSocket using base64-encoded image data — no files are written to `output/` or `temp/`. This keeps disk I/O at zero during the interactive session and makes previews instantaneous even for large images.

---

## Apply / Skip / Apply Again

- **Apply** — commits the current slider values and continues the workflow
- **Skip** — passes the original input through unchanged, exits the preview loop
- **Apply Again** — applies the effect and immediately re-enters the preview loop on the result, so the next adjustment is applied on top of the already-effected image (accumulative, without exiting)

---

## Which Nodes Support Live Preview

All nodes in the following categories support `apply_type` and live preview:

- All [[Color Adjustment]] nodes
- Both [[Depth of Field]] nodes
- All [[Image Effects]] nodes
- All [[Image Transform]] nodes
- All [[Mask Nodes]] (resize, rotate, zoom, translate, processor, filter)

[[Preview and Compare]] nodes (RAM Preview Image, RAM Image Compare, Blind Comparer) use the same RAM transfer infrastructure but operate differently — they are output/display nodes, not interactive filter nodes.
