<div align="center">

<img src="assets/hunter-sim-logo.png" width="88" alt="HunterOpensource" />

# Hunter130

**A 25-DoF humanoid with MuJoCo simulation, policy training and ROS 2 hardware control**

[Run the simulator](https://github.com/HunterOpensource/hunter_sim#readme) · [Hunter130 model](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130/xmls) · [Pretrained policies](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy/hunter130) · [Hardware guide](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.md) · [简体中文](README.md)

| AMP walking | SuperMimic Nanquan | SuperMimic backflip |
| :---: | :---: | :---: |
| <img src="assets/walk-hunter130.gif" width="260" alt="Hunter130 walking forward in response to a velocity command" /> | <img src="assets/nanquan-hunter130.gif" width="260" alt="Hunter130 turning and striking during a Nanquan routine" /> | <img src="assets/backflip-hunter130.gif" width="260" alt="Hunter130 jumping, rotating backwards and landing on both feet" /> |

</div>

HunterOpensource provides the robot model, pretrained policies, training code and hardware controllers for Hunter130. All three clips were recorded in MuJoCo. **AMP** controls walking from a target velocity and turn rate. The **SuperMimic s2** policy, trained for 450,000 steps, tracks the Nanquan and backflip sequences while MuJoCo simulates contact, flight and landing.

## Find the right repository

| Repository | What you can do |
| --- | --- |
| [hunter_sim](https://github.com/HunterOpensource/hunter_sim) | Drive Hunter130 with a keyboard or radio, try 11 built-in motions, or stream live poses from Rebocap. |
| [amp](https://github.com/HunterOpensource/amp) | Train velocity tracking and fall recovery with AMP and PPO on flat or rough terrain. |
| [supermimic](https://github.com/HunterOpensource/supermimic) | Train a whole-body tracker on your own motions using a differentiable world model. |
| [mjlab_research](https://github.com/HunterOpensource/mjlab_research) | Customize the robot assets, simulation environments and motion loader used by SuperMimic. |
| [env_installer](https://github.com/HunterOpensource/env_installer) | Check the control computer's Ubuntu 24.04 setup and install ROS 2 Jazzy and controller dependencies. |
| [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy) | Configure motor mappings and the IMU, then run ONNX policies on the robot with ROS 2 controllers. |

## Run Hunter130 in MuJoCo

Open a terminal on an Ubuntu 24.04 desktop. The simulator includes the models and policies, so you can start without a physical robot, ROS 2 or a training environment.

```bash
git clone --depth 1 https://github.com/HunterOpensource/hunter_sim.git
cd hunter_sim
sudo apt update
sudo apt install python3-venv libgl1 libegl1 libxcb-cursor0 libxkbcommon-x11-0 fonts-noto-cjk pkexec acl
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
./run.sh
```

The simulator starts with **Hunter130**. Try these three experiments.

1. **Walk and recover from a push.** Select **键盘行走** (keyboard control). Use **W A S D** to move and **Q / E** to turn. Right-click and drag the torso, then release it and watch where Hunter130 places its next foot.
2. **Try Nanquan or a backflip.** Open **动作库** (motion library), choose **竞赛南拳 · 选段** or **后空翻**, and play it with **SuperMimic 策略跟踪** (policy tracking). After the landing, switch back to keyboard control to walk again.
3. **Compare replay with tracking.** Choose **42 式太极拳 · 开篇** (the opening of the 42-form tai chi routine). Watch **参考姿态回放** (reference replay), press **R** to reset, then try policy tracking. Compare foot contact and weight transfer between runs.

[All 11 motions and their sources](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md) · [Radio and motion capture setup](https://github.com/HunterOpensource/hunter_sim#readme)

## Train a Hunter130 policy

Use separate Python environments for AMP and SuperMimic.

### AMP locomotion and fall recovery

Follow the [AMP setup guide](https://github.com/HunterOpensource/amp#readme) to install the dependencies and apply the observation manager patch. From the `amp` directory, start flat terrain training with 256 parallel environments. Use `Hunter130-AMP-Rough` for rough terrain.

```bash
python -m scripts.train Hunter130-AMP-Flat --env.scene.num-envs=256
```

### SuperMimic whole-body tracking

Clone `supermimic` and `mjlab_research` as sibling directories. Use Python 3.13 and uv. Run this example from `supermimic` with a training NPZ file retargeted to Hunter130.

```bash
uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130 \
  --motion-file /path/to/hunter130/taichi_1.npz \
  --runner.actor-obs proprio \
  --runner.goal-frame-stride 2 \
  --runner.run-name hunter130-taichi-s2
```

This matches the simulator's s2 reference window of ten frames at `t, t+2, …, t+18`. Training requires the frame rate, joint names, joint positions and velocities, and the root pose and velocities. The simulator's playback files lack the velocity fields. See the [motion loader](https://github.com/HunterOpensource/mjlab_research/blob/main/src/mjlab/tasks/tracking/mdp/commands.py) and [SuperMimic guide](https://github.com/HunterOpensource/supermimic#readme) for data preparation.

## Test the hardware configuration in simulation

Both `hunter_sim` and `hunter_deploy` default to **Hunter130**. The simulator runs [two ONNX policies](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy/hunter130) at 50 Hz. `amp.onnx` handles walking. `mimic.onnx` handles live motion capture, motion tracking and the return to standing.

With both repositories in the same parent directory, run this command from `hunter_sim` to test the deployment repository's robot model, motor parameters and policies.

```bash
./run.sh --deploy ../hunter_deploy --robot hunter130
```

Hunter130 uses the HDV3 hardware preset by default. On the control computer, run `bash install.sh --check` from `env_installer` for an offline preflight check. Follow the [hardware guide](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.md) to confirm the hardware revision, motor mappings and IMU mounting angle, install dependencies and build the controllers.

## Models and extensions

| Model files | Body DoF | Model mass | Wrist axes |
| --- | ---: | ---: | --- |
| [Hunter130](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130/xmls) (default) | 25 | 30.88 kg | Roll |
| [Hunter130S](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130s/xmls) | 29 | 37.58 kg | Roll, pitch and yaw |

Both robots have six degrees of freedom per leg and three at the waist. Hunter130 has five per arm and Hunter130S has seven. Switch models in the top bar and play the same Nanquan clip to compare wrist motion.

- **Hunter130S** runs with `./run.sh --robot hunter130s`. [Walking demo](assets/walk-hunter130s.gif) · [Nanquan demo](assets/nanquan.gif)
- **Hunter130S with dexterous hands** runs with `./run.sh --robot hunter130s_dexhand`. Each hand has 21 finger joints. EC glove input is available only in **Rebocap 动捕** (motion capture) or radio mode **CH7**. [Hand demo](assets/dexhand.gif)

<details>
<summary>More Hunter130S simulations</summary>

[Disturbance recovery](assets/disturbance.gif) · [Replay vs. tracking](assets/pose-replay-vs-tracking.gif) · [Popping](assets/dance-popping.gif) · [Tai chi](assets/taichi.gif) · [Backflip](assets/backflip.gif)

</details>

---

Thanks to EncosTech and the mjlab, AMP and SuperMimic contributors. [Robot models and licenses](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots) · [Motion credits and licenses](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md)

Issues and pull requests are welcome in the relevant repository. When reporting a problem, please include the robot model, OS version, launch command and steps to reproduce it.
