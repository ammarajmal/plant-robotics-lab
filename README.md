<div align="center">

# Plant Robotics Lab

**Perception for selective strawberry-plant care:** track the leaf a robot is about to remove through gripper occlusion, across main and wrist cameras, and report it only when verified.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-headless-5C3EE8?style=flat&logo=opencv&logoColor=white)
![SAM 2](https://img.shields.io/badge/SAM_2-video_memory-0467DF?style=flat)
![RealSense](https://img.shields.io/badge/Intel-RealSense-0071C5?style=flat&logo=intel&logoColor=white)
![Tests](https://img.shields.io/badge/tests-140_passing-2E8B57?style=flat)

</div>

<p align="center"><img src="docs/figures/fr3_rig.jpg" width="640" alt="Bimanual FR3 robot rig with RealSense cameras and strawberry plants"></p>
<p align="center"><sub>Bimanual FR3 rig with a main RGB-D camera and wrist cameras (the host lab, Daejeon).</sub></p>

## The problem

At the moment of the grasp the gripper hides the target from the main camera, for **1.0–1.6 s** before each grasp in the recordings, while similar-looking leaves sit next to it. A robot must not act on the wrong organ, so the target has to be kept, verified, or reported as lost.

<p align="center"><img src="docs/figures/occlusion_problem.jpg" width="820" alt="Approach: target visible; one second before the grasp: hidden by the gripper; grasp"></p>

## System design

<p align="center"><img src="docs/figures/system_design.png" width="860" alt="Input cameras and joint angles, SAM 2 video memory tracking, identity verifier, target track and safety rule"></p>
<p align="center"><sub>The tracker proposes; the verifier decides. Calibration and robot kinematics tell the verifier where the gripper is and where the target must appear in each camera.</sub></p>

## Results (internship research at the host lab, Sep–Nov 2026)

Measured on the host lab's FR3 recordings, with ground truth taken from the grasp itself (no manual annotation):

| Result | Value |
|---|---|
| Correct leaf kept at grasp closing | **7 / 7 grasps** |
| Mask outside the leaf at the grasp (SAM 2 memory vs. per-frame tracker) | **6 %** vs. 23 % |
| Wrong-target frames, pilot occlusion run (without → with verifier) | **3 → 0** (identity switches 2 → 0) |
| Speed, verifier included (RTX 4070, tiny model, 512 px) | **13 ms per frame, ≈ 76 Hz per camera** |
| Wrist-camera calibration, held-out error (left / right D405) | **3.1 mm / 2.5 mm** |

<table>
<tr>
<td width="50%"><img src="docs/figures/correct_leaf_at_grasp.jpg" alt="Four grasps 0.3 s before closing: SAM 2 memory mask stays on the target leaf"></td>
<td width="50%"><img src="docs/figures/wrist_handover.jpg" alt="Target projected into the wrist cameras 1.5 s and 0.5 s before closing"></td>
</tr>
<tr>
<td align="center"><sub>The target leaf just before closing, four of the seven grasps (white cross: grasp point)</sub></td>
<td align="center"><sub>Hand-over: target projected into the wrist cameras (circle ±1 cm) while the main camera is blind</sub></td>
</tr>
</table>

## What this repository contains

The open engineering foundation for this work. The research tracker itself (SAM 2 + identity verifier) lives in a separate private repository.

| Module | Purpose |
|---|---|
| `io/resolver.py`, `domain/datasets.py` | Dataset and episode resolution from manifests (raw data stays outside Git) |
| `io/video.py`, `io/decode_audit.py` | Video decoding with structural checks and a decode audit |
| `playback/` | Headless three-view playback with a provenance manifest |
| `tracking/blue_marker.py`, `tracking/evaluation.py` | Colour-marker tracking baseline and its evaluation |
| `doctor.py`, `cli.py` | `prl` command line: status and read-only readiness checks |

## Quick start

```bash
uv sync --extra dev
uv run pytest -q
uv run ruff check .
uv run ruff format --check .
uv run python -m compileall -q src tests
uv run prl status
uv run prl doctor     # read-only readiness check
./scripts/check       # full local quality gate (same as CI)
```

Headless nominal three-view evidence can be generated with
`prl playback three-view --config configs/playback/three_view.yaml`. The
configuration must name all three source files; playback fails on missing,
corrupt, or structurally incompatible streams and writes a provenance manifest.

Read [docs/index.md](docs/index.md) and [docs/planning/roadmap.md](docs/planning/roadmap.md).

The original host-lab repository is an external reference; raw datasets and weights remain outside Git.
Python 3.12 is the preferred integration baseline. PRL's initial video layer
uses NumPy and headless OpenCV only; it does not claim camera synchronization,
target identity, tracking, or robot capability.
