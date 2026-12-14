# Robot Learning Portfolio

I'm building toward a **robot learning / embodied AI engineer** role. This repo is the map: one
manipulation task carried from RL in simulation all the way to a fine-tuned vision-language-action
model running on a real arm, with every result scored by the same evaluation harness.

**The task:** *"put the cube in the bin"*, later language-conditioned (*"put the red cube in the left bin"*).

> Started December 2026. Updated as each project lands. Results below are only filled in when
> they are reproducible with one command.

## Results

| Project | Headline result | Eval | Links |
| --- | --- | --- | --- |
| [P0 robobench](https://github.com/marimbel/robobench) | Shared harness: seeded perturbation grids, 95% intervals, reports | `robobench run` | v0.1 |
| P1 RL from scratch (MuJoCo) | *coming: months 1 to 2* | | |
| P2 Imitation to offline RL | *coming: month 3* | | |
| P3 Diffusion policy lab | *coming: months 4 to 5* | | |
| P4 VLA fine-tuning | *coming: months 5 to 7* | | |
| P5 Isaac Lab sim-to-real | *coming: months 6 to 8* | | |
| P6 Continual robot learning | *coming: months 8 to 9* | | |
| P7 SO-101 + ROS 2 + Jetson | *coming: months 9 to 11* | | |
| P8 Paper reproduction | *coming: months 10 to 12* | | |

## Projects

| # | Repo | What it shows |
| --- | --- | --- |
| P0 | [`robobench`](https://github.com/marimbel/robobench) | Automated evaluation across tasks, perturbations and simulators |
| P1 | `rl-from-scratch-mujoco` | PPO and SAC written by hand; locomotion and manipulation in MuJoCo; GPU training with MuJoCo Playground |
| P2 | `imitation-to-offline-rl` | BC, DAgger, IQL and CQL on the same demonstrations, as data quality drops |
| P3 | `diffusion-policy-lab` | Diffusion Policy and ACT via LeRobot, plus a from-scratch diffusion policy and ablations |
| P4 | `vla-finetune` | SmolVLA, pi0.5 and GR00T fine-tuned for language-conditioned manipulation; held-out objects and phrasings |
| P5 | `isaaclab-sim2real` | Procedural scenes and domain randomization in Isaac Lab; synthetic data; sim-to-real gap study |
| P6 | `continual-robot-learning` | New skills without forgetting (replay, EWC, per-skill LoRA); self-labeling; simulated fleet sharing |
| P7 | `so101-ros2-deploy` | SO-101 arm with ROS 2, MoveIt 2 and a C++ `ros2_control` interface; TensorRT on Jetson; failure taxonomy |
| P8 | `paper-repro` | One recent result reproduced and extended; workshop paper |

## Skills coverage

See [docs/coverage.md](docs/coverage.md) for how each requirement in the target job description
maps to a project.

## Timeline

See [docs/roadmap.md](docs/roadmap.md). Milestones:

- **M1 (month 3):** RL and imitation results public, robobench v0.1 released
- **M2 (month 6):** diffusion policy and first VLA fine-tune on Hugging Face; order the arm
- **M3 (month 9):** randomization study and forgetting results; Jetson set up
- **M4 (month 12):** real-robot demo reel, workshop paper submitted

## Study notes

- [notes/papers.md](notes/papers.md): one line per paper read
- [notes/theory.md](notes/theory.md): math, robotics, RL and deployment study tracks

## Setup

Everything through P3 runs on a CPU laptop plus rented cloud GPUs. Isaac Lab, CUDA and TensorRT
work (P5, P7) uses an NVIDIA GPU, rented or local.
