# EVA-RUA Supervision Format & Trace Schema

This document specifies the dual-channel `<plan>` planning format, the structured end-effector Action JSON contract, and the JSON schema used by the closed-loop traces in [`cot_traces/`](cot_traces/).

---

## 1. Dual-Channel Isolation (`<plan>` vs. `<think>`)

To prevent formatting interference and catastrophic forgetting of native reasoning capabilities, EVA-RUA separates embodied spatial planning from general deliberation:

- **General Channel (`<think>...</think>`)**: Unmasked and preserved via decoupled full-vocabulary forward-KL regularization on 42k base-model self-distilled general anchors.
- **Embodied Channel (`<plan>...</plan>`)**: On embodied turns, the prompt appends an empty `<think></think>` cue and opens `<plan>`, while pre-softmax logits for `<think>` and `</think>` are hard-masked to $-\infty$ during embodied cross-entropy.

---

## 2. Four-Part `(u, v)`-Anchored `<plan>` Structure

Every embodied rationale inside `<plan>...</plan>` is concise (~100–130 tokens), strictly **action-number-free** (prohibiting numeric displacements inside `<plan>` to prevent text-copying shortcuts), and organized into four segments:

1. **Pixel-Anchor Prefix (`Anchor`)**: Strictly in-bounds 2D integer pixel coordinates $(u, v) \in [0, W_k) \times [0, H_k)$ (`0-OOB`) of key task objects and the end-effector tool-center point (TCP) in the primary camera view (e.g., `Agent view: yellow and white mug at (62, 85), TCP at (63, 31).`). When an object or TCP temporarily exits the primary frame, it is explicitly marked `off-frame` / `outside head frame, check wrist view`.
2. **Global Tabletop State (`Global`)**: Current gripper open, closed, or holding state together with the relative scene layout in the primary view.
3. **Wrist Close-Up Alignment (`Wrist`)**: Local fingertip occlusion and contact verification from the wrist camera(s) to prevent hallucinated grasps.
4. **Qualitative Action Intent (`Commit`)**: Next motion direction or grasp/release transition phrased qualitatively before emitting the Action JSON.

---

## 3. Structured Action JSON Contract

### Single-Arm (`m = 1`, 7-DoF: LIBERO, CALVIN, DROID)

```json
{
  "arm": {
    "x": 5.9,
    "y": 0.1,
    "z": -0.9,
    "roll": 0.01,
    "pitch": -0.02,
    "yaw": -0.12
  },
  "gripper": {
    "width": 0.0
  }
}
```

### Dual-Arm (`m = 2`, 14-DoF: RoboTwin 2.0, EgoDex)

```json
{
  "left_arm":  {"x": 0.1,  "y": -0.3, "z": -1.5, "roll": 0.0,  "pitch": 0.0,   "yaw": 0.0},
  "right_arm": {"x": -0.1, "y": -0.3, "z": -1.3, "roll": 0.02, "pitch": -0.01, "yaw": 0.02},
  "left_gripper":  {"width": 0.0},
  "right_gripper": {"width": 0.0}
}
```

- `x, y, z`: Incremental end-effector translation delta (cm).
- `roll, pitch, yaw`: Incremental end-effector orientation delta (rad).
- `gripper.width`: Incremental gripper aperture command (`0.0` hold, positive open, negative close; onset transitions cleaned via Paper Appendix Eq. (3)).

---

## 4. `cot_traces/*.json` File Schema

Each episode file in [`cot_traces/`](cot_traces/) is a self-contained JSON object:

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | Unique rollout identifier matching the video filename |
| `domain` | `string` | Benchmark family (`robotwin`, `libero`, or `calvin`) |
| `variant` | `string` | Evaluation split (`randomized`, `clean`, `long`, or `zeroshot`) |
| `task` | `string` | Official task / sequence identifier |
| `instruction` | `string` | Natural-language task instruction (or 5-task chain for CALVIN D) |
| `video`, `poster` | `string` | Repository-relative paths to the synchronized MP4 and poster PNG |
| `resolution`, `fps`, `duration_sec` | `int[]`, `float`, `float` | Video metadata |
| `total_turns`, `avg_output_tokens` | `int`, `float` | Total closed-loop decision turns and mean output tokens per turn |
| `verified_success` | `bool` | Official simulator episode success flag (`true` for all 10 demos) |
| `turns` | `object[]` | Ordered list of closed-loop turns (`turn`, `frame_start`, `frame_end`, `plan`, `action`, `output_tokens`, `success`, plus `subtask_*` for CALVIN D) |
