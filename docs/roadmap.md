# Roadmap (12 months, about 10 to 15 hours a week)

| Months | Project | Done when |
| --- | --- | --- |
| 1 to 12 | P0 robobench | One command reproduces every number in this README; CI smoke test passes |
| 1 to 2 | P1 RL from scratch | PPO and SAC curves match published baselines over 5 seeds |
| 3 | P2 Imitation to offline RL | Table of BC, DAgger, IQL, CQL as data quality drops, with explanation |
| 4 to 5 | P3 Diffusion policy lab | Own implementation within about 10 points of LeRobot's; latency per chunk reported |
| 5 to 7 | P4 VLA fine-tuning | Three VLAs compared on held-out objects and phrasings, cost and latency; checkpoints on Hugging Face |
| 6 to 8 | P5 Isaac Lab sim-to-real | Sim-to-real gap vs randomization chart, with failure analysis |
| 8 to 9 | P6 Continual learning | Forgetting matrix and fleet-transfer chart |
| 9 to 11 | P7 Real robot | 60 to 90 s demo video, PyTorch vs TensorRT latency table, failure taxonomy from 50+ trials |
| 10 to 12 | P8 Paper reproduction | 4-page workshop paper and one merged upstream pull request |

## Hardware plan

- Months 1 to 3: current computer (CPU MuJoCo) and rented cloud GPUs. No purchases.
- Month 4, if training most weeks: Linux desktop with an NVIDIA RTX GPU (16 GB or more).
- Month 6: SO-101 leader and follower arms.
- Month 8: Jetson Orin Nano Super, USB or RealSense camera.
- Largest VLA runs (pi0.5, GR00T): rented 80 GB GPUs.
