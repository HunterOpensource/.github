<div align="center">

<img src="assets/hunter-sim-logo.png" width="108" alt="HunterOpensource" />

# HunterOpensource

**Hunter130 系列人形机器人 · 桌面仿真、运动控制训练与 ROS 2 实机部署**

[快速体验](https://github.com/HunterOpensource/hunter_sim#readme) · [机器人模型](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots) · [实机指南](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md) · [English](https://github.com/HunterOpensource/.github/blob/main/profile/README.en.md)

| AMP 行走 | SuperMimic 后空翻 | 灵巧手遥操 |
| :---: | :---: | :---: |
| <img src="assets/walk-hunter130s.gif" width="270" alt="Hunter130S 跟随速度指令行走" /> | <img src="assets/backflip.gif" width="270" alt="机器人在 MuJoCo 中完成后空翻并恢复站姿" /> | <img src="assets/dexhand.gif" width="270" alt="Hunter130S 灵巧手仿真" /> |

</div>

HunterOpensource 围绕 Hunter130 系列人形机器人，开放了三款机型的机械模型、训练代码、预训练策略和 ROS 2 控制器。你可以先在 MuJoCo 里体验行走和全身动作跟踪，再用自己的动作数据训练策略，最后在桌面仿真中验证准备部署到实机的模型和策略。

这套工具支持两类控制任务。给出前进速度和转向指令时，**AMP** 让机器人自己决定怎样迈步。给出一段太极拳或实时动捕轨迹时，**SuperMimic** 让机器人跟随身体各部位的目标姿态，同时保持平衡。

## 第一次使用

在 Ubuntu 24.04 桌面上运行 **[hunter_sim](https://github.com/HunterOpensource/hunter_sim)**。仓库自带模型、ONNX 策略和 11 段示例动作，无需安装 ROS 2、连接实机或训练策略。

```bash
git clone --depth 1 https://github.com/HunterOpensource/hunter_sim.git
cd hunter_sim
sudo apt update
sudo apt install python3-venv libgl1 libegl1 libxcb-cursor0 libxkbcommon-x11-0 fonts-noto-cjk pkexec acl
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
./run.sh
```

### 试试这三个实验

1. **观察行走抗扰动。** 默认启动 Hunter130S。选择「键盘行走」，用 **W A S D** 移动、**Q / E** 转向。行走时按住鼠标右键拖动躯干，松开后观察机器人如何调整落脚点。
2. **对比参考动作与策略跟踪。** 在「动作库」中选择「42 式太极拳 · 开篇」，先用「参考姿态回放」查看目标轨迹。按 **R** 复位，再切到「SuperMimic 策略跟踪」。此时策略控制关节，MuJoCo 计算接触和位移，可以对比两次播放时的脚步和重心变化。
3. **比较不同机型的手腕动作。** 在窗口顶部切换 25 自由度版和 29 自由度版，播放同一段南拳。观察增加腕部俯仰和偏航两个自由度后，机器人如何调整手掌朝向。

有动捕设备时，可以通过 Rebocap 的 VMC 数据实时驱动机身。灵巧手版还可通过 TCP 或 UDP 接收 EC 手套数据，在行走和跟随动作的同时控制手指。

[回放与跟踪对比](assets/pose-replay-vs-tracking.gif) · [行走抗扰动](assets/disturbance.gif) · [震感舞](assets/dance-popping.gif) · [南拳](assets/nanquan.gif) · [太极](assets/taichi.gif)

## 按任务选择仓库

| 想做什么 | 从这里开始 |
| --- | --- |
| 运行仿真、接入遥控器、Rebocap 动捕或 EC 手套 | [hunter_sim](https://github.com/HunterOpensource/hunter_sim) · MuJoCo 桌面应用 |
| 训练速度跟踪与跌倒起身 | [amp](https://github.com/HunterOpensource/amp/blob/main/README_zh.md) · AMP + PPO，支持平地和崎岖地形 |
| 训练全身动作跟踪 | [supermimic](https://github.com/HunterOpensource/supermimic) · 用可微世界模型学习跟踪参考动作 |
| 修改仿真环境、机器人资产或动作加载器 | [mjlab_research](https://github.com/HunterOpensource/mjlab_research) · SuperMimic 使用的 mjlab 研究分支 |
| 准备实机控制电脑 | [env_installer](https://github.com/HunterOpensource/env_installer/blob/main/README.zh-CN.md) · Ubuntu 24.04 和 ROS 2 Jazzy 依赖预检与安装 |
| 配置硬件、编译控制器并部署策略 | [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md) · 电机、IMU、遥控器与策略配置 |

## 选择机型

在仿真窗口顶部切换机型，或用 `./run.sh --robot hunter130_25dof` 指定启动型号。下表链接指向各机型的 MJCF、URDF、网格和电机参数。

| 型号 | 机身自由度 | 模型质量 | 机械配置 |
| --- | ---: | ---: | --- |
| [`hunter130_25dof`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130_25dof/xmls) | 25 | 30.88 kg | Hunter130 原厂版，手腕仅支持滚转 |
| [`hunter130_29dof`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130_29dof/xmls) | 29 | 31.99 kg | Hunter130 机身与上臂，接入 Hunter130S 前臂 |
| [`hunter130s`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130s/xmls) | 29 | 37.58 kg | Hunter130S 整机，每侧手腕有三个自由度 |

三款机型每条腿都有 6 个自由度，腰部有 3 个自由度。25 自由度版每条手臂有 5 个自由度，另外两款每条手臂有 7 个。**两款 29 自由度机型的质量、连杆尺寸和惯量不同**，选择模型时请同时选择对应的策略和动作数据。

各机型目录中的 `.xml` 是 MuJoCo 使用的 MJCF 模型，`.urdf` 描述 ROS 侧的连杆与关节，`motors.json` 按关节记录刚度、阻尼、力矩上限和动作缩放系数。

用 `./run.sh --robot hunter130s_dexhand` 可启动**灵巧手仿真**。机身沿用 Hunter130S 的策略，左右手各有 21 个独立位置伺服关节。

[25 自由度版行走](assets/walk-hunter130-25dof.gif) · [29 自由度版行走](assets/walk-hunter130-29dof.gif)

## 训练自己的策略

两条训练路线都支持三款机型，建议分别创建 Python 环境。下面以 Hunter130S 为例。

### AMP 行走与跌倒恢复

每款机型有 18 段 50 Hz 参考动作，其中 17 段覆盖行走、慢跑和转向，另 1 段演示跌倒后起身。训练时，PPO 根据速度跟踪等任务奖励更新策略，AMP 判别器根据参考动作评价运动风格。

按 [AMP 中文指南](https://github.com/HunterOpensource/amp/blob/main/README_zh.md) 安装指定版本的 mjlab 并应用观测管理器补丁后，在 `amp` 目录用 256 个并行环境启动平地训练。将任务名末尾的 `Flat` 换成 `Rough` 可训练崎岖地形。

```bash
python -m scripts.train Hunter130S-AMP-Flat --env.scene.num-envs=256
```

### SuperMimic 全身动作跟踪

SuperMimic 使用可微世界模型训练跟踪策略。`GenCoord` 用根节点和关节状态表示身体运动，`MaxCoord` 则使用各刚体的状态。桌面仿真里的实时动捕和动作库采用 `GenCoord` 策略。

将 `supermimic` 和 `mjlab_research` 克隆到同一父目录，使用 Python 3.13 和 uv。在 `supermimic` 目录运行以下示例，把路径换成已适配 Hunter130S 的训练用 NPZ 文件。

```bash
uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130S \
  --motion-file /path/to/hunter130s/taichi_1.npz \
  --runner.run-name hunter130s-taichi
```

训练数据需要包含帧率、关节名称、关节位置与速度，以及根节点位姿和速度。仿真动作库的播放文件缺少训练所需的速度字段。多段动作和 W&B 数据源的用法见 [SuperMimic 指南](https://github.com/HunterOpensource/supermimic#readme)，完整字段见[动作加载器](https://github.com/HunterOpensource/mjlab_research/blob/main/src/mjlab/tasks/tracking/mdp/commands.py)。

## 从仿真验证到实机部署

桌面仿真通过 ONNX Runtime 以 50 Hz 运行机身策略，每 20 毫秒更新一次关节目标。在[仿真策略目录](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy)中，每款机型都有以下三个文件。

| 策略文件 | 使用场景 | 输入指令或参考动作 |
| --- | --- | --- |
| `amp.onnx` | 键盘或 iBUS 遥控器行走 | 前进、横移和转向速度 |
| `mimic.onnx` | Rebocap 实时动捕 | 经校准的人体动作序列 |
| `skills.onnx` | 动作库跟踪与回站 | 已适配当前机型的舞蹈、武术和后空翻轨迹 |

**验证部署资源**时，注意仿真默认使用 Hunter130S，实机部署默认使用 Hunter130 25 自由度版。如果两个仓库位于同一父目录，在 `hunter_sim` 目录运行以下命令，即可用部署仓库的模型和策略仿真 25 自由度版。

```bash
./run.sh --deploy ../hunter_deploy --robot hunter130_25dof
```

实机控制电脑使用 Ubuntu 24.04 和 ROS 2 Jazzy。可先在 `env_installer` 目录运行 `bash install.sh --check` 离线预检，再按[实机指南](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.zh-CN.md)安装依赖并编译控制器。25 自由度版默认使用 HDV3 硬件配置，Hunter130S 有独立预设，29 自由度混装版需通过 `hardware:=` 指定实际电机映射。

---

模型来源与许可见[各机型说明](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots)。感谢 EncosTech、mjlab、AMP 和 SuperMimic 的贡献者。演示动作的来源与使用条件见[动作库说明](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md)。

欢迎在对应仓库提交 Issue 或 Pull Request。反馈问题时请附上机型、系统版本、启动命令和复现步骤。
