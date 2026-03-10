# OmniTrack: General Motion Tracking via Physics-Consistent Reference

[![arXiv](https://img.shields.io/badge/arXiv-2602.23832-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.23832)
[![Project Page](https://img.shields.io/badge/Project_Page-OmniTrack-green)](https://omnitrack-humanoid.github.io/)
[![Video](https://img.shields.io/badge/Video-YouTube-red?logo=youtube)](https://youtu.be/5u93K6YZV3g)

Official repository for **OmniTrack**, a general humanoid motion tracking framework based on physics-consistent references.

## Overview

OmniTrack addresses a key challenge in humanoid motion tracking: human motion references can contain physically infeasible artifacts after retargeting (e.g., floating or penetration), which harms control stability.

The framework uses two stages:

1. A privileged generalist policy rolls out physically plausible trajectories in simulation.
2. A general control policy tracks these feasible references for stable and coherent control transfer.

According to the project page, OmniTrack demonstrates:

- Strong tracking quality and generalization to unseen motions
- Long-horizon stable tracking (including 1-hour continuous tracking)
- Dynamic online teleoperation
- Complex acrobatic behaviors such as consecutive side flips

## Open-Source Status

Current repository status: **code release in progress**.

Todo checklist:

- [x] Paper and demonstration videos
- [ ] Checkpoints
- [ ] Sim-to-sim evaluation code
- [ ] Dataset

## Citation

```bibtex
@article{omnitrack2026,
  title   = {OmniTrack: General Motion Tracking via Physics-Consistent Reference},
  author  = {Li, Yuhan and Zhi, Peiyuan and Wang, Yunshen and Liu, Tengyu and Yan, Sixu and Liu, Wenyu and Wang, Xinggang and Jia, Baoxiong and Huang, Siyuan},
  journal = {arXiv preprint arXiv:2602.23832},
  year    = {2026}
}
```
