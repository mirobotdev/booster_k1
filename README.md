# booster_k1

Booster K1 open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

MiRobot is an authorised Booster Robotics partner. This repository brings the publicly released Booster Robotics code relevant to the **Booster K1** humanoid together in one place, keeps it in sync with the original repositories, and is the base that ROKO integrates with.

> All code under `upstream/` is © Booster Robotics Technology Co., Ltd and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Getting the code

```bash
git clone --recurse-submodules https://github.com/mirobotdev/booster_k1.git
```

Already cloned without submodules?

```bash
git submodule update --init --recursive
```

`upstream/robocup_demo` stores its vision models and libraries in Git LFS. Install [Git LFS](https://git-lfs.com) (`git lfs install`) before cloning if you need them.

## What's inside

| Folder | Original repository | What it is | Licence | How it's included |
|---|---|---|---|---|
| `upstream/booster_robotics_sdk` | [BoosterRobotics/booster_robotics_sdk](https://github.com/BoosterRobotics/booster_robotics_sdk) | C++ SDK for controlling Booster robots (Python SDK via `pip install booster_robotics_sdk_python`) | Apache-2.0 | Copied (subtree) |
| `upstream/booster_gym` | [BoosterRobotics/booster_gym](https://github.com/BoosterRobotics/booster_gym) | Reinforcement-learning framework for humanoid locomotion | Apache-2.0 | Copied (subtree) |
| `upstream/booster_train` | [BoosterRobotics/booster_train](https://github.com/BoosterRobotics/booster_train) | RL training tasks for Booster robots on Isaac Lab | Apache-2.0 | Copied (subtree) |
| `upstream/booster_deploy` | [BoosterRobotics/booster_deploy](https://github.com/BoosterRobotics/booster_deploy) | Run the same policy code in simulation and on the real robot | Apache-2.0 | Copied (subtree) |
| `upstream/robocup_demo` | [BoosterRobotics/robocup_demo](https://github.com/BoosterRobotics/robocup_demo) | Official T1/K1 RoboCup stack: vision, brain, game controller | Apache-2.0 | Linked (submodule; uses Git LFS) |
| `upstream/booster_assets` | [BoosterRobotics/booster_assets](https://github.com/BoosterRobotics/booster_assets) | Robot descriptions (URDF/MJCF, meshes) and motion data | BSD-3-Clause | Linked (submodule; ~320 MB) |
| `upstream/booster_robotics_sdk_ros2` | [BoosterRobotics/booster_robotics_sdk_ros2](https://github.com/BoosterRobotics/booster_robotics_sdk_ros2) | ROS 2 messages and services for robot control | Not yet declared upstream | Linked only (submodule) |
| `roko/` | — | MiRobot's ROKO integration for K1 | Apache-2.0 | MiRobot code |

`platform.yaml` is the machine-readable version of this table that ROKO reads.

## Requirements (from Booster's SDK)

- Ubuntu 22.04 LTS, aarch64 or x86_64, gcc 11.4
- ROS 2 Humble for the ROS 2 interface and ROKO

## Keeping in sync with Booster

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Booster's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Booster code are offered back to Booster as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Booster", "Booster Robotics", "K1" and "T1" belong to Booster Robotics Technology Co., Ltd. The Apache licence grants no trademark rights.
