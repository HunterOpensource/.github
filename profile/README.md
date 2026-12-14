<div align="center">

<img src="assets/hunter-sim-logo.png" width="160" alt="HunterOpensource logo" />

# HunterOpensource

**Hunter130 系列人形机器人的开源训练与仿真组织**

GPU 并行仿真训练 → ONNX 策略导出 → 桌面仿真演示

</div>

---

## 目录

- [1. 组织简介](#1-组织简介)
- [2. 机器人本体：Hunter130 系列](#2-机器人本体hunter130-系列)
- [3. 总体架构与技术栈](#3-总体架构与技术栈)
- [4. 仓库详解](#4-仓库详解)
- [5. 快速开始](#5-快速开始)
- [6. 演示动作库](#6-演示动作库)
- [7. 许可证与致谢](#7-许可证与致谢)
- [8. 联系与贡献](#8-联系与贡献)

---

## 1. 组织简介

HunterOpensource 围绕 **Hunter130 系列人形机器人**，提供从 GPU 并行仿真训练（`mjlab_research` / `amp` / `supermimic`）到 ONNX 导出、桌面仿真演示（`hunter_sim`）的完整开源链路。三款机型共享同一套模型资产、训练配置与动作数据，换机型不换流程。

<div align="center">

| | | |
| --- | --- | --- |
| <img src="assets/walk-hunter130s.gif" width="260" alt="Hunter130S 行走" /> | <img src="assets/backflip.gif" width="260" alt="后空翻" /> | <img src="assets/dance-popping.gif" width="260" alt="震感舞" /> |
| AMP 速度跟踪行走 | SuperMimic 后空翻跟踪 | SuperMimic 舞蹈跟踪 |

</div>

---

## 2. 机器人本体：Hunter130 系列

| 机型 | 自由度 | 构成 | 质量 | 身高 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `hunter130_25dof` | 25 | 腿 6×2 + 腰 3 + 臂 5×2 | ≈ 30.9 kg | ≈ 1.18 m | EncosTech 原版，手腕仅 roll |
| `hunter130_29dof` | 29 | 上表 + 腕 pitch/yaw ×2 | ≈ 32.0 kg | ≈ 1.18 m | Hunter130 本体 + Hunter130S 前臂混装 |
| `hunter130s` | 29 | 腿 6×2 + 腰 3 + 臂 7×2 | ≈ 37.6 kg | ≈ 1.33 m | Hunter130S 整机，三自由度腕 |
| `hunter130s_dexhand` | 29 + 21×2 | 上表 + EC-DexHand v2 | — | ≈ 1.33 m | 演示变体，手指位置伺服 |

模型取自 EncosTech `hunter130_hardware` 与 S130 模型包，29DoF 为混装派生，均以 **BSD-3-Clause** 分发；`motors.json` 逐关节给出刚度、阻尼与力矩上限，训练与仿真共用。

<div align="center">
<table>
<tr>
<td><img src="assets/walk-hunter130-25dof.gif" width="300" alt="Hunter130 25DoF 行走" /><br /><sub><b>25DoF</b>：手腕仅 roll</sub></td>
<td><img src="assets/walk-hunter130-29dof.gif" width="300" alt="Hunter130 29DoF 行走" /><br /><sub><b>29DoF</b>：混装前臂</sub></td>
<td><img src="assets/walk-hunter130s.gif" width="300" alt="Hunter130S 行走" /><br /><sub><b>Hunter130S</b>：三自由度腕</sub></td>
</tr>
</table>
</div>

---

## 3. 总体架构与技术栈

```mermaid
flowchart LR
    subgraph base["仿真基座"]
        M["mjlab_research<br />MuJoCo Warp · Hunter 资产 · 动作加载"]
    end
    subgraph train["策略训练"]
        A["amp<br />速度跟踪 + 跌倒恢复"]
        S["supermimic<br />全身动作跟踪"]
    end
    subgraph demo["演示应用"]
        H["hunter_sim<br />桌面 MuJoCo 仿真"]
    end
    subgraph real["实机运行"]
        I["env_installer<br />系统环境一键安装"]
        D["hunter_deploy<br />ROS 2 实机部署"]
    end
    M --> A
    M --> S
    A -- "amp.onnx" --> H
    S -- "mimic.onnx / skills.onnx" --> H
    A -- "ONNX 策略" --> D
    S -- "ONNX 策略" --> D
    I --> D
```

| 仓库 | 角色 |
| --- | --- |
| [mjlab_research](https://github.com/HunterOpensource/mjlab_research) | GPU 仿真与强化学习基座（MuJoCo Warp、RSL-RL、ONNX 导出） |
| [amp](https://github.com/HunterOpensource/amp) | AMP 运动控制训练（mjlab + 内置 rsl_rl） |
| [supermimic](https://github.com/HunterOpensource/supermimic) | 全身动作跟踪训练（可微世界模型） |
| [hunter_sim](https://github.com/HunterOpensource/hunter_sim) | 桌面仿真与策略演示（MuJoCo、ONNX Runtime、PySide6） |
| [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy) | 实机部署（ROS 2） |
| [env_installer](https://github.com/HunterOpensource/env_installer) | 实机环境一键安装（ROS 2 + 系统依赖） |

**技术栈**：Python 3.12/3.13 · MuJoCo / MuJoCo Warp · PyTorch · RSL-RL（AMP-PPO）· 可微世界模型 · ONNX Runtime · PySide6 · viser。

---

## 4. 仓库详解

### 4.1 mjlab_research — GPU 加速仿真与强化学习基座

**仓库地址**：<https://github.com/HunterOpensource/mjlab_research>

[mjlab](https://github.com/mujocolab/mjlab) 的研究分支（mujocolab → HybridRobotics → HunterOpensource）：基于 **MuJoCo Warp** 的 Isaac Lab 风格环境 API，是 supermimic 训练与 Hunter 资产的共同基座。提供三机型资产库、多片段动作加载与统一 ONNX 导出。

```bash
uv run demo
uv run train <TASK> --env.scene.num-envs 4096
uv run play <TASK> --video   # 回放并导出 MP4
```

### 4.2 amp — 运动控制：速度跟踪与跌倒恢复

**仓库地址**：<https://github.com/HunterOpensource/amp>

AMP + PPO 运动控制训练：一个策略同时覆盖**速度跟踪**与**跌倒起身**。任务 `Hunter130-{25DoF,29DoF,S}-AMP-{Flat,Rough}`，每机型 18 段 50 Hz 参考动作。用法见[中文训练指南](https://github.com/HunterOpensource/amp/blob/main/README_zh.md)。

```bash
cd amp && python -m pip install -e .    # 另需拷贝 mjlab_patch 观测补丁，详见指南
python -m scripts.train Hunter130S-AMP-Flat --env.scene.num-envs=256
python -m scripts.play  Hunter130S-AMP-Flat   # 回放并导出 ONNX
```

### 4.3 supermimic — 全身动作跟踪

**仓库地址**：<https://github.com/HunterOpensource/supermimic>

用**一个可微世界模型**训练全身动作跟踪策略，逐帧跟踪参考动作（舞蹈、武术等大幅动作）。[论文 arXiv:2610.28480](https://arxiv.org/abs/2610.28480) · [项目主页](https://supermimic.github.io)

- **任务**：`SuperMimic-{GenCoord,MaxCoord}-{Hunter130-25DoF,Hunter130-29DoF,Hunter130S,G1}`（关节空间 / 逐刚体两种状态表示）；参考窗口 10 帧跨步采样。
- **用法**（需与 mjlab_research 同级克隆；导出 `policy_motion.onnx` → hunter_sim 的 `mimic.onnx` / `skills.onnx`）：

```bash
uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130S --runner.run-name ...
uv run src/supermimic/scripts/play.py SuperMimic-GenCoord-Hunter130S --wandb-path <RUN_PATH>
```

### 4.4 hunter_sim — 桌面仿真与策略演示

**仓库地址**：<https://github.com/HunterOpensource/hunter_sim>

Ubuntu 24.04 的 MuJoCo 桌面应用（PySide6，无 ROS）：键盘 / iBUS 遥控 / Rebocap 动捕 / EC 手套驱动四款机型（`--robot hunter130s|25dof|29dof|dexhand`），实时运行 AMP 走路与 SuperMimic 跟踪策略（50 Hz ONNX）。

- **模式**：动作库 11 段（策略跟踪 / 参考回放两种播放）；110 N 鼠标拖拽抗扰动（橙色力箭头）；免安装便携包。
- **启动**：

```bash
cd hunter_sim
sudo apt install python3-venv libgl1 libegl1 libxcb-cursor0 libxkbcommon-x11-0 fonts-noto-cjk pkexec acl
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
./run.sh          # 默认 Hunter130S
```

<div align="center">

| 策略跟踪 | 抗扰动 | 灵巧手 |
| --- | --- | --- |
| <img src="assets/pose-replay-vs-tracking.gif" width="300" alt="回放与跟踪对比" /> | <img src="assets/disturbance.gif" width="300" alt="110N 抗扰动" /> | <img src="assets/dexhand.gif" width="300" alt="灵巧手" /> |
| 左：参考回放 / 右：策略跟踪 | 110 N 拉拽下继续行走 | 灵巧手变体 |

| 武术 · 南拳 | 武术 · 太极 | 技巧 · 后空翻 |
| --- | --- | --- |
| <img src="assets/nanquan.gif" width="300" alt="南拳" /> | <img src="assets/taichi.gif" width="300" alt="太极" /> | <img src="assets/backflip.gif" width="300" alt="后空翻" /> |

</div>

### 4.5 hunter_deploy — 实机部署

**仓库地址**：<https://github.com/HunterOpensource/hunter_deploy>

Ubuntu 24.04 + ROS 2 Jazzy 的实机部署（默认 Hunter130 25DoF，可切 29DoF / 130S）：`./setup.sh` 安装编译后，`ros2 launch ec_controller real.launch.py` 启动控制器、`ros2 run ec_radio radio_node` 起遥控；CH4 准备 / CH5 行走 / CH6 打太极，`motion:=动作名` 可换动作库。

### 4.6 env_installer — 实机环境安装器

**仓库地址**：<https://github.com/HunterOpensource/env_installer>

为 hunter_deploy 一键安装系统环境：ROS 2 Jazzy Desktop、控制器依赖与 Encos 软件包，支持 amd64 / arm64、中科大 / 官方 ROS 源与离线预检，并统一升级系统包、启用 SSH。

---

## 5. 快速开始

| 仓库 | 环境要求 | 启动命令 |
| --- | --- | --- |
| mjlab_research | Linux + NVIDIA GPU，Python 3.11–3.14，uv | `uv run demo` |
| amp | Linux + NVIDIA GPU，Python 3.11–3.13 | `python -m scripts.train Hunter130S-AMP-Flat --env.scene.num-envs=256` |
| supermimic | Linux + NVIDIA GPU，Python 3.13，uv | `uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130S` |
| hunter_sim | Ubuntu 24.04 桌面，Python 3.12 | `./run.sh` |

- `supermimic` 依赖同级目录的 `mjlab_research`（editable）；`amp` 安装后需复制一次 `mjlab_patch/` 补丁；`hunter_sim` 运行时零训练依赖，可单独使用。

---

## 6. 演示动作库

`hunter_sim` 内置 11 段动作（每机型独立重定向，合计约 12 分 17 秒），支持 **SuperMimic 策略跟踪**（物理驱动）与**参考姿态回放**两种播放模式。

| 动作 | 类型 | 时长 | 动作 | 类型 | 时长 |
| --- | --- | ---: | --- | --- | ---: |
| 震感舞 | 舞蹈 | 47.93 s | 竞赛南拳 · 选段 | 武术 | 21.30 s |
| 霹雳舞 | 舞蹈 | 29.50 s | 段位长拳 · 二段 | 武术 | 29.56 s |
| 曳步舞 | 舞蹈 | 32.02 s | 段位长拳 · 三段 | 武术 | 33.36 s |
| 西海岸舞 | 舞蹈 | 39.90 s | 42 式太极拳 · 开篇 | 武术 | 60.94 s |
| 长篇舞蹈组合 | 舞蹈 | 119.43 s | 42 式太极拳 · 长篇 | 武术 | 315.84 s |
| 后空翻 | 技巧 | 7.10 s | | | |

**来源**：[G1 Dances](https://huggingface.co/datasets/Kyry10/g1-dances)（AIST++ heldout，引用 Tsuchida 等 ISMIR 2019）· [G1 Moves](https://huggingface.co/datasets/exptech/g1-moves)（CC BY 4.0）· [KungfuAthleteBot](https://huggingface.co/datasets/LuluCao/KungfuAthleteBot)（Apache 2.0）· 后空翻自制；G1 轨迹经重采样、关节重定向与平滑适配 Hunter 各机型。

---

## 7. 许可证与致谢

- **许可**：mjlab_research / supermimic 为 [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)；Hunter 机器人模型为 BSD-3-Clause；amp / hunter_sim 见各仓库；演示动作见 §6。
- **致谢**：[mjlab](https://github.com/mujocolab/mjlab) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) / [Legged Lab](https://github.com/leggedrobotics/legged_gym) / [TienKung-Lab](https://github.com/TienKung-Lab) · [Unitree](https://github.com/unitreerobotics) · [EncosTech](https://github.com/EncosTech)；SuperMimic 参考 ControlVAE / robotic_world_model / DreamerV3；动作数据来源方见 §6。

---

## 8. 联系与贡献

- **GitHub 组织**：<https://github.com/HunterOpensource>　欢迎 Issue / PR（mjlab_research 见 [CONTRIBUTING.md](https://github.com/HunterOpensource/mjlab_research/blob/main/CONTRIBUTING.md)）。
- 实机部署见 [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy)（ROS 2，含策略模型与部署步骤）。

<div align="center"><sub>© HunterOpensource · 文档与演示资产随各仓库分发</sub></div>
