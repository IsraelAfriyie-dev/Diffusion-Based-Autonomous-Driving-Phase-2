# Safety-Aware Diffusion Planning — Phase 2

## Driving animation

[![Open-loop replay of baseline and collision-guided trajectories](videos/phase2_baseline_vs_guided.gif)](videos/phase2_baseline_vs_guided.mp4)

Open-loop replay of one scenario, not a closed-loop simulation.
[View the MP4](videos/phase2_baseline_vs_guided.mp4)

## Project overview

This project extends our Phase 1 reproduction experiments
by evaluating collision-aware guidance during diffusion
trajectory generation.

The objective is to investigate whether guidance improves
prediction behavior and ultimately driving safety.

## Experiment 2.1 — Open-loop evaluation

- **50 evaluation scenarios**
- **Epoch 100 trained Diffusion Planner**
- **Identical model weights**
- **Unguided versus collision-guided inference**

## Results

| Metric | Baseline | Collision-guided |
|---|---:|---:|
| Mean ADE | 5.9374 m | 5.8236 m |
| Mean FDE | 12.2201 m | 11.9601 m |
| Mean runtime | 0.1086 s | 0.3238 s |

Guidance improved ADE in **23/50 scenarios**.

These results are preliminary and do not demonstrate
a reduction in collision risk.

The mean gains are concentrated in a few scenarios: two of the 50 account
for about 89% of the net mean ADE reduction, and the median per-scenario
ADE change is approximately zero.

### ADE by scenario

![Baseline and collision-guided ADE for 11 selected scenarios](figures/phase2_ade_selected_scenarios.png)

ADE in metres (lower is better). The graph shows 11 selected scenarios
(1, 3, 4, 7, 19, 21, 27, 33, 41, 43 and 50), not all 50; every scenario is
listed in the table below.

### Results for all 50 scenarios

Full data, including runtime and trajectory shift:
[phase2_50_scenario_comparison.csv](results/phase2_50_scenario_comparison.csv)

<details>
<summary>Show per-scenario ADE and FDE (metres)</summary>

A positive ADE change means guidance reduced the error.

| # | Scenario token | Baseline ADE | Guided ADE | ADE change | Baseline FDE | Guided FDE |
|---:|---|---:|---:|---:|---:|---:|
| 1 | `018dc5518a7451c3` | 1.8811 | 1.8618 | +0.0193 | 3.5399 | 3.5071 |
| 2 | `0737fdc34fc8551a` | 0.1022 | 0.1021 | +0.0001 | 0.3310 | 0.3309 |
| 3 | `0bc1d75befaf5e7e` | 7.3994 | 6.8135 | +0.5859 | 22.7203 | 21.1136 |
| 4 | `0c10bba8effd5103` | 18.7488 | 15.9615 | +2.7873 | 40.6716 | 33.9805 |
| 5 | `0d8d07880b5c518b` | 0.0981 | 0.0982 | -0.0001 | 0.1404 | 0.1406 |
| 6 | `0dc1f4ce5dfe5aa8` | 2.1358 | 2.1299 | +0.0059 | 4.9377 | 4.9282 |
| 7 | `0eac594fed2c58d5` | 3.5371 | 3.0949 | +0.4421 | 4.2364 | 3.3756 |
| 8 | `0fdae6c03a105910` | 4.4553 | 4.6163 | -0.1610 | 8.7672 | 9.1006 |
| 9 | `159d1c73c32f5ebc` | 0.1728 | 0.1728 | -0.0000 | 0.3024 | 0.3024 |
| 10 | `18b6885c7abb5f5e` | 1.6227 | 1.7127 | -0.0901 | 3.6558 | 3.9012 |
| 11 | `1cfc30f169eb59c3` | 2.3482 | 2.3523 | -0.0041 | 3.6318 | 3.6408 |
| 12 | `1f97d9c8dedb5558` | 6.2908 | 6.3403 | -0.0496 | 15.7691 | 15.8610 |
| 13 | `27bc2651260b51d2` | 3.1233 | 3.1291 | -0.0058 | 4.5116 | 4.5198 |
| 14 | `3086bf8fa0605089` | 1.0708 | 1.0733 | -0.0026 | 2.4267 | 2.4339 |
| 15 | `318c4e7f92065185` | 1.0605 | 0.9414 | +0.1191 | 1.0591 | 0.8859 |
| 16 | `3ad67e71e4cd5989` | 1.7294 | 1.7631 | -0.0337 | 3.5594 | 3.6311 |
| 17 | `40d6b281a3ae5f8a` | 3.1501 | 3.1662 | -0.0161 | 4.9425 | 4.9618 |
| 18 | `418e1ee5654858f2` | 6.0709 | 6.1439 | -0.0730 | 11.7804 | 11.9217 |
| 19 | `470d4e617d2350a7` | 4.4445 | 4.6648 | -0.2203 | 11.8996 | 12.2210 |
| 20 | `48bc8a8bacf15be4` | 4.2651 | 4.2546 | +0.0104 | 12.1732 | 12.1431 |
| 21 | `4cd267664ec35f76` | 48.2045 | 48.1973 | +0.0073 | 95.1587 | 95.1452 |
| 22 | `4f524f93dcaa5b59` | 0.1690 | 0.1681 | +0.0008 | 0.9470 | 0.9415 |
| 23 | `53d6790b11905095` | 0.0585 | 0.0585 | +0.0000 | 0.1216 | 0.1215 |
| 24 | `598b43ac7f7e5a05` | 1.5075 | 1.4558 | +0.0517 | 2.3827 | 2.2499 |
| 25 | `5b4b3a2be82f5f3c` | 3.1001 | 3.0877 | +0.0124 | 7.1618 | 7.1371 |
| 26 | `5cfd37cb4f93511d` | 1.9009 | 1.9009 | -0.0000 | 2.7038 | 2.7038 |
| 27 | `61e0abbdb417516f` | 20.1129 | 17.8311 | +2.2819 | 37.3783 | 32.6010 |
| 28 | `636ed5b52820530b` | 0.0959 | 0.0959 | +0.0000 | 0.2261 | 0.2261 |
| 29 | `6ba2f043977d5f6d` | 0.1333 | 0.1334 | -0.0000 | 0.0650 | 0.0650 |
| 30 | `717dd35b8b905097` | 4.5184 | 4.5196 | -0.0012 | 8.0411 | 8.0438 |
| 31 | `748e800bf9ec5406` | 0.0387 | 0.0387 | +0.0000 | 0.0321 | 0.0321 |
| 32 | `7c6f7b95dd1c572e` | 0.5020 | 0.5080 | -0.0060 | 0.7064 | 0.7241 |
| 33 | `7cfdaa905b3d5c3a` | 1.4545 | 1.6974 | -0.2429 | 1.5281 | 1.9038 |
| 34 | `80ff4e15b59b5fb7` | 0.0619 | 0.0619 | -0.0000 | 0.0774 | 0.0774 |
| 35 | `8da9364e4f6056db` | 1.4385 | 1.4311 | +0.0074 | 3.1212 | 3.1090 |
| 36 | `9b3e8716fbc25e94` | 1.7228 | 1.7338 | -0.0110 | 7.4503 | 7.4897 |
| 37 | `a0af018fe1815871` | 1.1642 | 1.1284 | +0.0358 | 2.9649 | 2.8825 |
| 38 | `a88ba94dcd0b577d` | 0.0635 | 0.0635 | -0.0000 | 0.1491 | 0.1492 |
| 39 | `abf3b623347f596f` | 2.2738 | 2.2784 | -0.0046 | 4.5401 | 4.5512 |
| 40 | `b628ffa9cc5156e2` | 0.0691 | 0.0690 | +0.0000 | 0.0698 | 0.0698 |
| 41 | `c08456c03f285990` | 45.7914 | 45.9461 | -0.1546 | 89.7689 | 90.0939 |
| 42 | `c3c9bf1654bf5edd` | 0.0903 | 0.0903 | +0.0000 | 0.0692 | 0.0692 |
| 43 | `c89b7674c2885c19` | 32.9443 | 32.5516 | +0.3927 | 66.8729 | 66.1607 |
| 44 | `c9267f3765b7519e` | 2.9371 | 2.9374 | -0.0003 | 14.2037 | 14.2053 |
| 45 | `d9dbd73dd7c855c3` | 3.1319 | 3.1390 | -0.0071 | 4.7945 | 4.8058 |
| 46 | `dc56787e14d8552c` | 0.0494 | 0.0494 | -0.0000 | 0.0359 | 0.0359 |
| 47 | `deb95ac625715e8b` | 1.2966 | 1.3269 | -0.0303 | 3.0016 | 3.0850 |
| 48 | `ec10de2a04b15e48` | 0.1361 | 0.1365 | -0.0004 | 0.0619 | 0.0621 |
| 49 | `f8e270564b0450df` | 1.5588 | 1.5528 | +0.0059 | 3.8216 | 3.9467 |
| 50 | `f8e61985277e56be` | 46.6386 | 46.5970 | +0.0416 | 92.4917 | 92.4144 |

</details>

## Methodology

See [Experimental Methodology](docs/methodology.md).

## Planned next experiments

- Vehicle separation and collision-risk analysis
- Time-to-collision evaluation
- Closed-loop simulation with nuPlan
- Safety and computational trade-off evaluation

## Research attribution

Based on **Diffusion-Based Planning for Autonomous Driving
with Flexible Guidance**, Zheng et al. (ICLR 2025).

Original implementation:
https://github.com/ZhengYinan-AIR/Diffusion-Planner

Original paper:
https://arxiv.org/abs/2501.15564

Phase 1 research repository:
https://github.com/IsraelAfriyie-dev/Diffusion-Based-Autonomous-Driving-Phase-1

Dataset: Motional nuPlan Mini.

The original third-party source, datasets, and trained
model checkpoint are not redistributed in this repository
pending clarification of applicable permissions.

## Research status

- **Experiment 2.1 (open-loop evaluation): completed.**
- **Collision-risk evaluation: pending.**
- **Closed-loop safety evaluation: pending.**

The overall Phase 2 safety evaluation is not finished.
