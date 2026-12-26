<div align="center">

<img src="assets/hunter-sim-logo.png" width="88" alt="HunterOpensource" />

# Hunter130

**25 自由度人形机器人 · MuJoCo 仿真 · 运动策略训练 · ROS 2 实机部署**

[运行仿真](https://github.com/HunterOpensource/hunter_sim#readme) · [Hunter130 模型](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130/xmls) · [预训练策略](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy/hunter130) · [实机指南](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md) · [English](https://github.com/HunterOpensource/.github/blob/main/profile/README.en.md)

| AMP 行走 | SuperMimic 南拳 | SuperMimic 后空翻 |
| :---: | :---: | :---: |
| <img src="assets/walk-hunter130.gif" width="260" alt="Hunter130 按速度指令向前行走" /> | <img src="assets/nanquan-hunter130.gif" width="260" alt="Hunter130 跟随竞赛南拳轨迹转身出拳" /> | <img src="assets/backflip-hunter130.gif" width="260" alt="Hunter130 起跳、后空翻并落地站稳" /> |

</div>

HunterOpensource 提供 Hunter130 的机器人模型、预训练策略、训练代码和实机控制器。上面三段动图都在 MuJoCo 中录制。**AMP** 根据速度和转向指令控制 Hunter130 行走。南拳和后空翻由训练到 450,000 步的 **SuperMimic s2** 策略跟踪，MuJoCo 模拟脚底接触、腾空和落地。

## 从哪个仓库开始

| 仓库 | 可以做什么 |
| --- | --- |
| [hunter_sim](https://github.com/HunterOpensource/hunter_sim) | 在桌面上用键盘或遥控器操控 Hunter130，体验 11 段示例动作，或通过 Rebocap 实时动捕。 |
| [amp](https://github.com/HunterOpensource/amp/blob/main/README_zh.md) | 用 AMP 和 PPO 训练速度跟踪与跌倒起身，支持平地和崎岖地形。 |
| [supermimic](https://github.com/HunterOpensource/supermimic) | 用自己的动作轨迹和可微世界模型训练全身动作跟踪策略。 |
| [mjlab_research](https://github.com/HunterOpensource/mjlab_research) | 修改 SuperMimic 使用的机器人资产、仿真环境和动作加载器。 |
| [env_installer](https://github.com/HunterOpensource/env_installer/blob/main/README.zh-CN.md) | 在实机控制电脑上检查 Ubuntu 24.04 环境，安装 ROS 2 Jazzy 和控制器依赖。 |
| [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md) | 核对电机映射和 IMU 配置，通过 ROS 2 控制器在实机上运行 ONNX 策略。 |

## 第一次运行 Hunter130

在 Ubuntu 24.04 桌面上打开终端。仿真自带模型和策略，无需连接实机、安装 ROS 2 或自行训练。

```bash
git clone --depth 1 https://github.com/HunterOpensource/hunter_sim.git
cd hunter_sim
sudo apt update
sudo apt install python3-venv libgl1 libegl1 libxcb-cursor0 libxkbcommon-x11-0 fonts-noto-cjk pkexec acl
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
./run.sh
```

仿真默认加载 **Hunter130**。可以从这三个操作开始。

1. **行走与抗扰动**　选择「键盘行走」，用 **W A S D** 移动、**Q / E** 转向。行走时按住鼠标右键拖动躯干，松开后观察下一步落脚点。
2. **南拳与后空翻**　打开「动作库」，选择「竞赛南拳 · 选段」或「后空翻」，使用「SuperMimic 策略跟踪」播放。后空翻落地站稳后，可切回「键盘行走」继续操控。
3. **对比回放与跟踪**　选择「42 式太极拳 · 开篇」，先看「参考姿态回放」，按 **R** 复位后再用策略跟踪。观察两次播放时脚底接触和重心转移的差异。

[全部 11 段动作及来源](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md) · [遥控器与动捕设置](https://github.com/HunterOpensource/hunter_sim#readme)

## 训练 Hunter130

AMP 和 SuperMimic 使用不同的训练环境，建议分别创建 Python 环境。

### AMP 行走与跌倒恢复

按 [AMP 安装指南](https://github.com/HunterOpensource/amp/blob/main/README_zh.md) 安装依赖并应用观测管理器补丁。在 `amp` 目录运行以下命令，用 256 个并行环境训练平地行走。将任务名改为 `Hunter130-AMP-Rough` 可训练崎岖地形。

```bash
python -m scripts.train Hunter130-AMP-Flat --env.scene.num-envs=256
```

### SuperMimic 全身动作跟踪

将 `supermimic` 和 `mjlab_research` 克隆到同一父目录，使用 Python 3.13 和 uv。在 `supermimic` 目录运行以下示例，将路径换成已适配 Hunter130 的训练用 NPZ 文件。

```bash
uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130 \
  --motion-file /path/to/hunter130/taichi_1.npz \
  --runner.actor-obs proprio \
  --runner.goal-frame-stride 2 \
  --runner.run-name hunter130-taichi-s2
```

示例使用与仿真一致的 s2 参考窗口，每次读取 `t, t+2, …, t+18` 共 10 帧。训练数据需要帧率、关节名称、关节位置与速度、根节点位姿与速度。仿真动作库的播放文件缺少速度字段，准备数据时请参阅[动作加载器](https://github.com/HunterOpensource/mjlab_research/blob/main/src/mjlab/tasks/tracking/mdp/commands.py)和 [SuperMimic 指南](https://github.com/HunterOpensource/supermimic#readme)。

## 在仿真中验证实机配置

`hunter_sim` 和 `hunter_deploy` 均默认使用 **Hunter130**。桌面仿真以 50 Hz 运行[两份 ONNX 策略](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy/hunter130)。`amp.onnx` 负责行走，`mimic.onnx` 负责实时动捕、动作库跟踪和回站。

将两个仓库放在同一父目录，在 `hunter_sim` 中运行以下命令，用部署仓库的机器人模型、电机参数和策略进行仿真。

```bash
./run.sh --deploy ../hunter_deploy --robot hunter130
```

Hunter130 实机默认使用 HDV3 配置。在控制电脑的 `env_installer` 目录运行 `bash install.sh --check` 进行离线预检，再按[实机指南](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md)核对硬件版本、电机映射和 IMU 安装角，安装依赖并编译控制器。

## 机型与扩展

| 机型与模型文件 | 机身自由度 | 模型质量 | 手腕自由度 |
| --- | ---: | ---: | --- |
| [Hunter130](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130/xmls)（默认） | 25 | 30.88 kg | 滚转 |
| [Hunter130S](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130s/xmls) | 29 | 37.58 kg | 滚转、俯仰、偏航 |

两款机型每条腿有 6 个自由度，腰部有 3 个自由度。Hunter130 每条手臂有 5 个自由度，Hunter130S 有 7 个。在仿真窗口顶部切换机型，播放相同的南拳片段，即可比较两款机型的手腕动作。

- **Hunter130S**　运行 `./run.sh --robot hunter130s`。[行走演示](assets/walk-hunter130s.gif) · [南拳演示](assets/nanquan.gif)
- **Hunter130S · 灵巧手**　运行 `./run.sh --robot hunter130s_dexhand`。每只手有 21 个手指关节。仅在「Rebocap 动捕」或遥控器 CH7 模式下接收 EC 手套数据。[灵巧手演示](assets/dexhand.gif)

<details>
<summary>更多 Hunter130S 仿真演示</summary>

[行走抗扰动](assets/disturbance.gif) · [回放与跟踪对比](assets/pose-replay-vs-tracking.gif) · [震感舞](assets/dance-popping.gif) · [太极拳](assets/taichi.gif) · [后空翻](assets/backflip.gif)

</details>

---

感谢 EncosTech、mjlab、AMP 和 SuperMimic 的贡献者。[机器人模型与许可](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots) · [演示动作与许可](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md)

欢迎在对应仓库提交 Issue 或 Pull Request。反馈问题时请附上机型、系统版本、启动命令和复现步骤。
