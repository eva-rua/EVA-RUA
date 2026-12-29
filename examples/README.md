# EVA-RUA Closed-Loop Rollout & CoT Trace Examples

This directory contains **10 complete, verified closed-loop rollout traces (361 turns total)** produced by **EVA-RUA (`Qwen3.5-9B`)** under greedy decoding ($T = 0.0$), alongside their synchronized multi-view videos in [`../assets/videos/`](../assets/videos/).

- **Format & Action JSON Specification**: See [`schema.md`](schema.md).
- **Machine-Readable Manifest**: See [`cot_traces/index.json`](cot_traces/index.json).
- **Interactive Frame-Synced Viewer**: Open **[eva-rua.github.io/#showcase](https://eva-rua.github.io/#showcase)**.

---

## Complete Trace Index

| Episode ID | Benchmark | Split / Regime | Instruction / Chain | Turns | Avg Tok | Duration | Video | Trace |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `rt_rand_place_burger_fries` | RoboTwin 2.0 | Randomized (Dual-Arm) | Place the burger and fries onto the green tray | 26 | 250.8 | 29.9 s | [MP4](../assets/videos/rt_rand_place_burger_fries.mp4) | [JSON](cot_traces/rt_rand_place_burger_fries.json) |
| `rt_rand_put_object_cabinet` | RoboTwin 2.0 | Randomized (Dual-Arm) | Open cabinet drawer and place object inside | 30 | 235.6 | 33.3 s | [MP4](../assets/videos/rt_rand_put_object_cabinet.mp4) | [JSON](cot_traces/rt_rand_put_object_cabinet.json) |
| `rt_rand_scan_object` | RoboTwin 2.0 | Randomized (Dual-Arm) | Pick scanner and scan target object | 19 | 246.9 | 25.8 s | [MP4](../assets/videos/rt_rand_scan_object.mp4) | [JSON](cot_traces/rt_rand_scan_object.json) |
| `rt_rand_stack_blocks_three` | RoboTwin 2.0 | Randomized (Dual-Arm) | Stack three colored blocks vertically | 51 | 255.9 | 57.7 s | [MP4](../assets/videos/rt_rand_stack_blocks_three.mp4) | [JSON](cot_traces/rt_rand_stack_blocks_three.json) |
| `rt_rand_blocks_ranking_rgb` | RoboTwin 2.0 | Randomized (Dual-Arm) | Rank red, green, and blue blocks in order | 49 | 264.0 | 52.1 s | [MP4](../assets/videos/rt_rand_blocks_ranking_rgb.mp4) | [JSON](cot_traces/rt_rand_blocks_ranking_rgb.json) |
| `rt_clean_place_burger_fries` | RoboTwin 2.0 | Clean (Dual-Arm) | Place the burger and fries onto the tray | 27 | 249.4 | 30.6 s | [MP4](../assets/videos/rt_clean_place_burger_fries.mp4) | [JSON](cot_traces/rt_clean_place_burger_fries.json) |
| `libero10_t09_mug_microwave_close` | LIBERO-10 | Long-Horizon (Single-Arm) | Put the yellow and white mug in the microwave and close it | 27 | 180.4 | 11.8 s | [MP4](../assets/videos/libero10_t09_mug_microwave_close.mp4) | [JSON](cot_traces/libero10_t09_mug_microwave_close.json) |
| `libero10_t02_stove_moka_pot` | LIBERO-10 | Long-Horizon (Single-Arm) | Turn on the stove and put the moka pot on it | 29 | 177.8 | 13.2 s | [MP4](../assets/videos/libero10_t02_stove_moka_pot.mp4) | [JSON](cot_traces/libero10_t02_stove_moka_pot.json) |
| `calvinD_seq_0811` | CALVIN D | Zero-Shot 5/5 Chain | `push_red_block_right` → `lift_blue_block_slider` → `stack_block` → `turn_off_led` → `open_drawer` | 61 | 159.1 | 16.4 s | [MP4](../assets/videos/calvinD_seq_0811.mp4) | [JSON](cot_traces/calvinD_seq_0811.json) |
| `calvinD_seq_0352` | CALVIN D | Zero-Shot 5/5 Chain | 5 consecutive unseen Scene D manipulation subtasks | 42 | 162.4 | 12.0 s | [MP4](../assets/videos/calvinD_seq_0352.mp4) | [JSON](cot_traces/calvinD_seq_0352.json) |

---

## Walkthrough 1: Dual-Arm RoboTwin 2.0 (Randomized Clutter)

**Episode**: `rt_rand_place_burger_fries` · **Instruction**: *"Place the small rectangular hamburg and the golden fries in red holder onto the smooth green tray."*  
**Assets**: [Rollout Video (MP4)](../assets/videos/rt_rand_place_burger_fries.mp4) · [Full 26-Turn Trace (JSON)](cot_traces/rt_rand_place_burger_fries.json)

<p align="center">
  <img src="../assets/videos/rt_rand_place_burger_fries_poster.png" alt="RoboTwin 2.0 place_burger_fries randomized" width="90%" />
</p>

### Turn 8 — Coordinated Bimanual Pre-Grasp (`253` output tokens)

```text
<plan>
Head view: fries at (319, 157), burger at (48, 167), tray at (176, 180), left TCP at (40, 151), right TCP at (319, 134). Both grippers are open and empty. The smooth green tray sits between the wrapped burger beneath the left gripper and the red holder of golden fries beneath the right gripper. The left wrist view shows the pale wrapper beside a black fingertip, while the right wrist view shows the fries beside the holder. Both arms lower their open grippers toward the burger and fries for the grasp.
</plan>
```

```json
{
  "left_arm": {"x": 0.1, "y": -0.3, "z": -1.5, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
  "right_arm": {"x": -0.1, "y": -0.3, "z": -1.3, "roll": 0.02, "pitch": -0.01, "yaw": 0.02},
  "left_gripper": {"width": 0.0},
  "right_gripper": {"width": 0.0}
}
```

### Turn 18 — Off-Frame Wrist Fallback During Bimanual Hand-Off (`242` output tokens)

Notice how EVA-RUA explicitly notes `fries outside head frame, check wrist view` when the held object temporarily exits the primary camera field of view, relying on the wrist view for local verification:

```text
<plan>
Head view: burger at (134, 167), tray at (176, 180), left TCP at (125, 128), right TCP off-frame. fries outside head frame, check wrist view. The left gripper is open above the released burger, whose pale wrapper rests near the left rim of the smooth green tray. The right gripper is closed around the red holder, with the golden fries visible in the right wrist view. The left arm settles smoothly above the burger as the right arm carries the holder toward the open space beside it on the tray.
</plan>
```

```json
{
  "left_arm": {"x": -4.8, "y": -1.1, "z": 2.5, "roll": -0.35, "pitch": -0.15, "yaw": -0.16},
  "right_arm": {"x": -3.2, "y": 0.0, "z": -0.1, "roll": -0.05, "pitch": 0.01, "yaw": -0.05},
  "left_gripper": {"width": 0.0},
  "right_gripper": {"width": 0.0}
}
```

### Turn 26 — Final Placement Release (`238` output tokens · Verified Success)

```text
<plan>
Head view: fries at (213, 183), burger at (135, 166), tray at (176, 177), right TCP at (214, 163), left TCP off-frame. The left gripper is open after releasing the burger, which rests on the green tray beside the red holder. The right gripper is closed around the holder, with the golden fries visible close up in the right wrist view. The left arm settles smoothly without re-grasping the burger as the right gripper opens to release the holder onto the tray.
</plan>
```

```json
{
  "left_arm": {"x": 0.0, "y": 0.0, "z": 0.0, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
  "right_arm": {"x": 0.0, "y": 0.0, "z": 0.0, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
  "left_gripper": {"width": 0.0},
  "right_gripper": {"width": 8.0}
}
```

---

## Walkthrough 2: Long-Horizon LIBERO-10

**Episode**: `libero10_t09_mug_microwave_close` · **Instruction**: *"put the yellow and white mug in the microwave and close it"*  
**Assets**: [Rollout Video (MP4)](../assets/videos/libero10_t09_mug_microwave_close.mp4) · [Full 27-Turn Trace (JSON)](cot_traces/libero10_t09_mug_microwave_close.json)

<p align="center">
  <img src="../assets/videos/libero10_t09_mug_microwave_close_poster.png" alt="LIBERO-10 mug microwave close" width="75%" />
</p>

### Turn 1 — Initial Approach & Wrist Alignment (`184` output tokens)

```text
<plan>
Agent view: yellow and white mug at (62, 85), microwave door handle at (68, 52), microwave interior off-frame, TCP at (63, 31). The gripper is open and empty. In the agent view, the yellow and white mug sits below the gripper, with the open microwave to the mug’s right. In the wrist view, the mug’s rim is near the top center, its yellow handle points right, and the gripper fingers frame the lower edge. The gripper moves toward the mug to line up for a grasp.
</plan>
```

```json
{
  "arm": {"x": 5.9, "y": 0.1, "z": -0.9, "roll": 0.01, "pitch": -0.02, "yaw": -0.12},
  "gripper": {"width": 0.0}
}
```

### Turn 9 — Grasp & Lift Clear of Tabletop (`177` output tokens)

```text
<plan>
Agent view: yellow and white mug at (62, 85), microwave door handle at (68, 52), microwave interior off-frame, TCP at (54, 74). The gripper is partially closed around the yellow and white mug, which sits just below and to the right of the wrist in the agent view. The open black microwave is farther right, while the wrist view shows the mug’s yellow handle close to the gripper against the tabletop. The gripper lifts the mug clear of the surface for placement inside the microwave.
</plan>
```

```json
{
  "arm": {"x": 0.8, "y": 1.0, "z": 1.6, "roll": -0.06, "pitch": -0.01, "yaw": -0.05},
  "gripper": {"width": 0.0}
}
```

### Turn 18 — Release Inside Microwave Cavity (`185` output tokens)

```text
<plan>
Agent view: yellow and white mug at (109, 80), microwave door handle at (68, 55), microwave interior off-frame, TCP at (100, 57). The gripper is open after releasing the mug. In the tabletop view, the gripper sits above and slightly left of the yellow and white mug at the black microwave opening; in the wrist view, the mug rests inside the dark cavity with its white rim visible and its yellow handle extending toward the gripper. The arm settles smoothly away from the released mug without re-grasping it.
</plan>
```

```json
{
  "arm": {"x": -2.4, "y": -1.5, "z": 3.9, "roll": 0.02, "pitch": 0.01, "yaw": 0.04},
  "gripper": {"width": 0.0}
}
```

---

## Walkthrough 3: Zero-Shot 5-Task CALVIN D Sequence

**Episode**: `calvinD_seq_0811` · **Subtask Chain (5/5 completed in unseen Scene D)**:  
`push_red_block_right` → `lift_blue_block_slider` → `stack_block` → `turn_off_led` → `open_drawer`  
**Assets**: [Rollout Video (MP4)](../assets/videos/calvinD_seq_0811.mp4) · [Full 61-Turn Trace (JSON)](cot_traces/calvinD_seq_0811.json)

<p align="center">
  <img src="../assets/videos/calvinD_seq_0811_poster.png" alt="CALVIN D seq 0811" width="75%" />
</p>

### Subtask 1 · Turn 1 (`push_red_block_right`, `165` output tokens)

```text
<plan>
Static view: red block at (153, 124), TCP at (111, 127). The gripper is open and empty, with its fingertips just above and to the left of the red block on the wooden tabletop. In the gripper view, the block appears near the upper center between the separated fingertips; the static view shows clear tabletop on the block’s right for the push. The gripper moves toward the block’s near face to line up for contact.
</plan>
```

```json
{
  "arm": {"x": -0.6, "y": 4.1, "z": 0.2, "roll": 0.01, "pitch": -0.01, "yaw": 0.04},
  "gripper": {"width": 0.0}
}
```

### Subtask 4 · Turn 36 (`turn_off_led`, `155` output tokens)

```text
<plan>
Static view: LED button at (108, 117), TCP at (99, 110). The gray gripper is open and empty, with its fingertips just above and slightly left of the round black LED button on the wooden tabletop. The blue and red blocks sit farther across the table, while the wrist camera shows the button just below the gap between the fingertips. The gripper approaches the button and begins closing its fingers to grasp it.
</plan>
```

```json
{
  "arm": {"x": -0.2, "y": 0.3, "z": -0.1, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
  "gripper": {"width": -8.0}
}
```

### Subtask 5 · Turn 61 (`open_drawer`, `152` output tokens · Full 5/5 Success)

```text
<plan>
Static view: drawer handle at (158, 205), TCP at (163, 196). The white gripper is closed around the dark gray handle on the brown drawer front, below the red and blue blocks on the tabletop. In the gripper view, the handle spans the frame just beneath the fingertips. The gripper draws the handle away from the cabinet, sliding the drawer open along its track.
</plan>
```

```json
{
  "arm": {"x": 0.1, "y": -5.0, "z": 0.9, "roll": 0.01, "pitch": 0.03, "yaw": -0.02},
  "gripper": {"width": 0.0}
}
```

---

## Representative Cross-Embodiment Training Observations (`assets/frames/`)

EVA-RUA jointly trains on five heterogeneous public datasets unified in `(u, v)` pixel space (`907,490` cleaned turns across `49,623` trajectories). Representative RGB observations are included in [`../assets/frames/`](../assets/frames/):

| RoboTwin 2.0 (Dual-Arm Sim) | LIBERO (Tabletop Sim) | CALVIN ABC (Long-Horizon Sim) | DROID (Real Franka) | EgoDex (Human Ego) |
| :---: | :---: | :---: | :---: | :---: |
| ![RoboTwin](../assets/frames/rt_burger_t00_head.png) | ![LIBERO](../assets/frames/libero_t00_head.png) | ![CALVIN](../assets/frames/calvin_t00_head.png) | ![DROID](../assets/frames/droid_t00_head.png) | ![EgoDex](../assets/frames/egodex_t00_head.png) |
