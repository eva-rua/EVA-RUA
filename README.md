<div align="center">

<img src="assets/logo_mark.png" alt="EVA-RUA Logo" width="72" />

# EVA-RUA: Efficient, Versatile, and Aligned Robot-Use Agents

**Brian Qiu**<sup>1,&dagger;</sup> &middot; **Zitai Sun**<sup>2,&dagger;</sup> &middot; **Yiqun Li**<sup>3</sup> &middot; **Xiangrui Zeng**<sup>3</sup> &middot; **Sen Cui**<sup>4</sup> &middot; **Cheng Yin**<sup>3,5,*</sup> &middot; **Mengwei Xu**<sup>2,*</sup>

<sup>1</sup>University of Chinese Academy of Sciences &nbsp;&middot;&nbsp; <sup>2</sup>Beijing University of Posts and Telecommunications<br />
<sup>3</sup>Huazhong University of Science and Technology &nbsp;&middot;&nbsp; <sup>4</sup>Tsinghua University &nbsp;&middot;&nbsp; <sup>5</sup>Beijing Zhongguancun Academy

<sub><sup>&dagger;</sup>Equal contribution &nbsp;&middot;&nbsp; <sup>*</sup>Corresponding authors</sub>

<br />

[![Project Page](https://img.shields.io/badge/Project%20Page-eva--rua.github.io-007F9E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://eva-rua.github.io)
[![Paper](https://img.shields.io/badge/Paper-PDF-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://eva-rua.github.io/paper.pdf)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-orange?style=for-the-badge&logo=github&logoColor=white)](#code--usage)
[![Checkpoints](https://img.shields.io/badge/Checkpoints-Coming%20Soon-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](#release-status)
[![Datasets](https://img.shields.io/badge/Datasets-Coming%20Soon-3B82F6?style=for-the-badge&logo=huggingface&logoColor=white)](#release-status)
[![License](https://img.shields.io/badge/License-Apache--2.0-2EA44F?style=for-the-badge)](LICENSE)

</div>

---

Official repository for **EVA-RUA** — a data curation and prior-preserving SFT framework that trains a 9B generalist Robot-Use Agent (`Qwen3.5-9B`) from offline simulation, real-robot, and egocentric human data in **230 H100 GPU-hours** (`81.15%` LIBERO, `62.80% / 61.04%` RoboTwin 2.0, `3.43` zero-shot CALVIN D, `70.8%` 9-benchmark general average).

> **Note:** Training, data, and evaluation code are currently being cleaned for release (**Coming Soon**). In the meantime, this repository hosts verified closed-loop rollout videos, turn-by-turn `<plan>` CoT + Action JSON traces, and paper figures.

<p align="center">
  <img src="assets/figures/fig1_overview.png" alt="EVA-RUA Overview" width="100%" />
</p>

## Release Status

- [x] Paper ([PDF](https://eva-rua.github.io/paper.pdf)) & [Project Page](https://eva-rua.github.io)
- [x] Rollout videos ([`assets/videos/`](assets/videos/)) & CoT trace examples ([`examples/`](examples/))
- [ ] Training, data & evaluation code (*Coming Soon*)
- [ ] Model checkpoints (*Coming Soon*)
- [ ] Datasets (*Coming Soon*)

## Code & Usage

*Coming soon.* Installation, training, inference, and closed-loop evaluation instructions will be released here alongside the code:

```text
EVA-RUA/
├── assets/          # Paper figures, 10 closed-loop rollout videos, cross-embodiment frames
├── examples/        # Turn-by-turn <plan> CoT + Action JSON traces (361 turns) & format schema
├── data/            # [Coming Soon] Cleaning, 2D anchoring & H-Bootstrap annotation scripts
├── training/        # [Coming Soon] Prior-preserving dual-channel Forward-KL SFT
└── eval/            # [Coming Soon] RoboTwin 2.0, LIBERO & CALVIN D closed-loop harnesses
```

## Rollout Videos & CoT Examples

Watch frame-synced multi-view rollouts with live reasoning at **[eva-rua.github.io/#showcase](https://eva-rua.github.io/#showcase)**, or browse the raw MP4 videos and JSON traces directly below (full walkthroughs and schema in [`examples/`](examples/)).

<table>
  <thead>
    <tr>
      <th width="33%">RoboTwin 2.0 · Randomized</th>
      <th width="33%">RoboTwin 2.0 · Randomized</th>
      <th width="33%">RoboTwin 2.0 · Randomized</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="assets/videos/rt_rand_place_burger_fries.mp4"><img src="assets/videos/rt_rand_place_burger_fries_poster.png" alt="place_burger_fries randomized" width="100%" /></a><br />
        <b><code>place_burger_fries</code> (Rand)</b><br />
        <a href="assets/videos/rt_rand_place_burger_fries.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_rand_place_burger_fries.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/rt_rand_stack_blocks_three.mp4"><img src="assets/videos/rt_rand_stack_blocks_three_poster.png" alt="stack_blocks_three randomized" width="100%" /></a><br />
        <b><code>stack_blocks_three</code> (Rand)</b><br />
        <a href="assets/videos/rt_rand_stack_blocks_three.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_rand_stack_blocks_three.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/rt_rand_blocks_ranking_rgb.mp4"><img src="assets/videos/rt_rand_blocks_ranking_rgb_poster.png" alt="blocks_ranking_rgb randomized" width="100%" /></a><br />
        <b><code>blocks_ranking_rgb</code> (Rand)</b><br />
        <a href="assets/videos/rt_rand_blocks_ranking_rgb.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_rand_blocks_ranking_rgb.json">CoT JSON</a>
      </td>
    </tr>
    <tr>
      <td align="center">
        <a href="assets/videos/rt_rand_put_object_cabinet.mp4"><img src="assets/videos/rt_rand_put_object_cabinet_poster.png" alt="put_object_cabinet randomized" width="100%" /></a><br />
        <b><code>put_object_cabinet</code> (Rand)</b><br />
        <a href="assets/videos/rt_rand_put_object_cabinet.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_rand_put_object_cabinet.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/rt_rand_scan_object.mp4"><img src="assets/videos/rt_rand_scan_object_poster.png" alt="scan_object randomized" width="100%" /></a><br />
        <b><code>scan_object</code> (Rand)</b><br />
        <a href="assets/videos/rt_rand_scan_object.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_rand_scan_object.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/rt_clean_place_burger_fries.mp4"><img src="assets/videos/rt_clean_place_burger_fries_poster.png" alt="place_burger_fries clean" width="100%" /></a><br />
        <b><code>place_burger_fries</code> (Clean)</b><br />
        <a href="assets/videos/rt_clean_place_burger_fries.mp4">MP4</a> &middot; <a href="examples/cot_traces/rt_clean_place_burger_fries.json">CoT JSON</a>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th width="25%">LIBERO-10</th>
      <th width="25%">LIBERO-10</th>
      <th width="25%">CALVIN D (5/5 Zero-Shot)</th>
      <th width="25%">CALVIN D (5/5 Zero-Shot)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="assets/videos/libero10_t09_mug_microwave_close.mp4"><img src="assets/videos/libero10_t09_mug_microwave_close_poster.png" alt="LIBERO mug microwave" width="100%" /></a><br />
        <b>Mug in Microwave</b><br />
        <a href="assets/videos/libero10_t09_mug_microwave_close.mp4">MP4</a> &middot; <a href="examples/cot_traces/libero10_t09_mug_microwave_close.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/libero10_t02_stove_moka_pot.mp4"><img src="assets/videos/libero10_t02_stove_moka_pot_poster.png" alt="LIBERO stove moka pot" width="100%" /></a><br />
        <b>Stove &amp; Moka Pot</b><br />
        <a href="assets/videos/libero10_t02_stove_moka_pot.mp4">MP4</a> &middot; <a href="examples/cot_traces/libero10_t02_stove_moka_pot.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/calvinD_seq_0811.mp4"><img src="assets/videos/calvinD_seq_0811_poster.png" alt="CALVIN D seq 0811" width="100%" /></a><br />
        <b>5-Task Chain (<code>0811</code>)</b><br />
        <a href="assets/videos/calvinD_seq_0811.mp4">MP4</a> &middot; <a href="examples/cot_traces/calvinD_seq_0811.json">CoT JSON</a>
      </td>
      <td align="center">
        <a href="assets/videos/calvinD_seq_0352.mp4"><img src="assets/videos/calvinD_seq_0352_poster.png" alt="CALVIN D seq 0352" width="100%" /></a><br />
        <b>5-Task Chain (<code>0352</code>)</b><br />
        <a href="assets/videos/calvinD_seq_0352.mp4">MP4</a> &middot; <a href="examples/cot_traces/calvinD_seq_0352.json">CoT JSON</a>
      </td>
    </tr>
  </tbody>
</table>

### Sample `<plan>` + Action JSON (`rt_rand_place_burger_fries`, Turn 18/26)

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

> More turn-by-turn walkthroughs (RoboTwin 2.0, LIBERO-10, CALVIN D) and the full JSON format specification are available in [`examples/README.md`](examples/README.md) and [`examples/schema.md`](examples/schema.md).

## Main Results

| Model | Regime | RT2 Clean | RT2 Rand | LIBERO | CALVIN D | Vision-5 | Text-4 | All-9 | GPU-h |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Native Qwen3.5-9B | Base VLM | – | – | 0.15 | 0.00 | 70.8 | 73.0 | 71.8 | – |
| PEAR-27B | Online RL | 8.00<sup>zs</sup> | 5.33<sup>zs</sup> | 74.4 | 0.37<sup>zs</sup> | – | – | – | ~50,000 |
| SPAR-9B-CoSFT | CPT+Co-SFT | 41.86 | 33.70 | **94.05** | 3.02 | 58.1 | 36.9<sup>&starf;</sup> | 48.7<sup>&starf;</sup> | – |
| **EVA-RUA (Ours, 9B)** | **Multi-Source SFT** | **62.80** | **61.04** | 81.15 | **3.43** | **69.7** | **72.1** | **70.8** | **230** |

<sub>For complete baselines (tool-augmented RUAs, proprietary APIs) and per-benchmark breakdowns, see the [paper](https://eva-rua.github.io/paper.pdf) or [project page](https://eva-rua.github.io/#results).</sub>

<details>
<summary><b>Architecture &amp; Qualitative Figures</b></summary>
<p align="center"><img src="assets/figures/fig2_architecture.png" alt="EVA-RUA Architecture" width="100%" /></p>
<p align="center"><img src="assets/figures/fig3_qualitative.png" alt="Qualitative Rollouts" width="100%" /></p>
</details>

## Citation

```bibtex
@article{qiu2026evarua,
  title   = {EVA-RUA: Efficient, Versatile, and Aligned Robot-Use Agents},
  author  = {Qiu, Brian and Sun, Zitai and Li, Yiqun and Zeng, Xiangrui and Cui, Sen and Yin, Cheng and Xu, Mengwei},
  journal = {arXiv preprint},
  year    = {2026},
  url     = {https://eva-rua.github.io}
}
```

## License

Released under the [Apache License 2.0](LICENSE).
