# Logic Nodes

Eleven utility nodes for passing and manipulating numeric and text values within a workflow. Found under `WtlNodes/logic`.

---

## Value Sources

Three nodes for injecting constant values into a workflow as typed outputs.

### Int

Outputs a single integer constant.

| Parameter | Type | Range | Default |
|---|---|---|---|
| `value` | INT | -2³¹ to 2³¹−1 | 0 |

**Output:** `int` (INT)

---

### Float

Outputs a single float constant.

| Parameter | Type | Range | Default |
|---|---|---|---|
| `value` | FLOAT | -1×10⁹ to 1×10⁹ | 0.0 |

**Output:** `float` (FLOAT)

---

### Text

Outputs a text string. Supports multiline input. Also displays the current value in the node's UI panel for easy inspection.

| Parameter | Type | Default |
|---|---|---|
| `value` | STRING (multiline) | "" |

**Output:** `text` (STRING)

---

## Math Operations

Four nodes for basic arithmetic. All accept either INT or FLOAT as the primary input (`x`) and automatically use the matching type for the second operand.

> **Type preservation:** If `x` is INT, the integer operand is used. If `x` is FLOAT, the float operand is used. The output type matches the input type.

---

### Add

Adds a value to the input.

| Parameter | Type | Default |
|---|---|---|
| `x` | INT or FLOAT | — |
| `int_value` | INT | 0 |
| `float_value` | FLOAT | 0.0 |

**Output:** `result` (INT or FLOAT) — `x + value`

---

### Subtract

Subtracts a value from the input.

| Parameter | Type | Default |
|---|---|---|
| `x` | INT or FLOAT | — |
| `int_value` | INT | 0 |
| `float_value` | FLOAT | 0.0 |

**Output:** `result` (INT or FLOAT) — `x - value`

---

### Multiply

Multiplies the input by a value.

| Parameter | Type | Default |
|---|---|---|
| `x` | INT or FLOAT | — |
| `int_value` | INT | 1 |
| `float_value` | FLOAT | 1.0 |

**Output:** `result` (INT or FLOAT) — `x × value`

---

### Divide

Divides the input by a value. Raises a `ValueError` on division by zero.

If both operands are integers and the result is a whole number, the output is INT. Otherwise it is FLOAT.

| Parameter | Type | Default |
|---|---|---|
| `x` | INT or FLOAT | — |
| `int_value` | INT | 1 |
| `float_value` | FLOAT | 1.0 |

**Output:** `result` (INT or FLOAT) — `x ÷ value`

---

## Single-Input Math

### Square

Returns the square of the input (`x²`). Output type matches input type.

| Parameter | Type |
|---|---|
| `a` | INT or FLOAT |

**Output:** `result` (INT or FLOAT)

---

### Square Root

Returns the square root of the input. Always outputs FLOAT. Raises a `ValueError` for negative inputs.

| Parameter | Type |
|---|---|
| `a` | INT or FLOAT |

**Output:** `result` (FLOAT)

---

## Text Utilities

### Text Append

Concatenates two or more strings with an optional separator. Slots expand dynamically as you connect more string inputs.

The node starts with `text_1` and `text_2` as required inputs (both are force-input sockets, meaning they must be connected — no inline text widget). Additional `text_3`, `text_4`, ... slots appear automatically as you connect more strings.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `text_1` | STRING (socket) | — | First string |
| `text_2` | STRING (socket) | — | Second string |
| `text_3+` | STRING (socket) | — | Additional strings (auto-expand) |
| `separator` | STRING | "" | String inserted between each concatenated part |

**Output:** `text` (STRING) — all inputs joined by `separator`

**Example:** With `separator = ", "` and inputs `"apple"`, `"banana"`, `"cherry"` → `"apple, banana, cherry"`

---

## Type Casting

### Int ↔ Float

Casts between INT and FLOAT types. Useful when a downstream node requires a specific numeric type but the upstream output is the other type.

When casting to INT, the value is rounded (`int(round(value))`) — not truncated.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `value` | INT or FLOAT | — | Value to cast |
| `cast_to_int` | BOOLEAN | false (→ FLOAT) | Toggle direction: `true` = cast to INT, `false` = cast to FLOAT |

**Output:** `result` (INT or FLOAT depending on toggle)

---

## Usage Examples

**Dynamic canvas size from aspect ratio:**
Connect `Empty Latent (Advanced)` → `Width` and `Height` outputs → any node that needs pixel dimensions. Use `Multiply` with `float_value = 0.5` to compute half-size for a preview resize.

**Prompt construction:**
Use `Text` nodes for subject, style, and quality strings → feed into `Text Append` nodes with `", "` separator → output goes to your sampler's positive conditioning.

**Sigma-scaled noise:**
Use `Float` node to set a custom `noise_multiplier` → wire into `Add Noise to Latent`. Adjust the float and re-queue without touching the noise node directly.
