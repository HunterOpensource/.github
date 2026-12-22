<div align="center">

<img src="assets/hunter-sim-logo.png" width="108" alt="HunterOpensource" />

# HunterOpensource

**Desktop simulation, policy training and ROS 2 deployment for Hunter130 humanoids**

[Simulator](https://github.com/HunterOpensource/hunter_sim) · [Robot models](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots) · [Hardware guide](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.md) · [简体中文](README.md)

| AMP walking | SuperMimic backflip | Hand teleoperation |
| :---: | :---: | :---: |
| <img src="assets/walk-hunter130s.gif" width="270" alt="Hunter130S following a velocity command" /> | <img src="assets/backflip.gif" width="270" alt="A simulated backflip and landing in MuJoCo" /> | <img src="assets/dexhand.gif" width="270" alt="Hunter130S with dexterous hands" /> |

</div>

HunterOpensource brings together robot models, training code, pretrained policies and ROS 2 controllers for three Hunter130 humanoids. Start with walking and whole-body motion tracking in MuJoCo, train a policy on your own clips, then test the models and policies you plan to deploy on hardware.

The two training projects take different inputs. Give **AMP** a target speed and turn rate, and the robot chooses where to step. Give **SuperMimic** a tai chi sequence or a live motion capture stream, and the robot follows the target poses while balancing.

## Run your first simulation

On an Ubuntu 24.04 desktop, [hunter_sim](https://github.com/HunterOpensource/hunter_sim) includes the robot models, ONNX policies and 11 example motions. You can run them without ROS 2, a physical robot or a training environment.

```bash
git clone --depth 1 https://github.com/HunterOpensource/hunter_sim.git
cd hunter_sim
sudo apt update
sudo apt install python3-venv libgl1 libegl1 libxcb-cursor0 libxkbcommon-x11-0 fonts-noto-cjk pkexec acl
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
./run.sh
```

### Three things to try

1. **Disturb the robot as it walks.** The simulator starts with Hunter130S. Select **键盘行走** (keyboard control), use **W A S D** to move and **Q / E** to turn. Right-click and drag the torso, then release it and watch how the robot adjusts its next step.
2. **Compare replay with policy tracking.** In **动作库** (motion library), choose the opening of the 42-form tai chi routine. Use **参考姿态回放** to see the target poses. Press **R** to reset, then try **SuperMimic 策略跟踪**. The policy now controls the joints while MuJoCo computes contacts and motion. Compare foot placement and weight shifts between runs.
3. **Compare wrist motion.** Use the top bar to switch between the 25 DoF and 29 DoF Hunter130 models. Play the same Nanquan clip on both and watch how wrist pitch and yaw affect palm orientation.

With a Rebocap tracker, you can drive the body in real time over VMC. The dexterous hand variant also accepts EC glove data over TCP or UDP, so you can move the fingers while walking or tracking a motion.

[Compare both modes](assets/pose-replay-vs-tracking.gif) · [Disturbance recovery](assets/disturbance.gif) · [Popping](assets/dance-popping.gif) · [Nanquan](assets/nanquan.gif) · [Tai chi](assets/taichi.gif)

## Choose a repository

| Goal | Repository |
| --- | --- |
| Simulate a robot with a keyboard, radio, Rebocap tracker or EC gloves | [hunter_sim](https://github.com/HunterOpensource/hunter_sim) · MuJoCo desktop app |
| Train velocity tracking and fall recovery on flat or rough terrain | [amp](https://github.com/HunterOpensource/amp) · AMP and PPO |
| Train a whole-body motion tracker | [supermimic](https://github.com/HunterOpensource/supermimic) · Differentiable world model |
| Customize environments, robot assets or motion loading | [mjlab_research](https://github.com/HunterOpensource/mjlab_research) · Research branch used by SuperMimic |
| Prepare a robot control computer | [env_installer](https://github.com/HunterOpensource/env_installer) · Ubuntu 24.04 and ROS 2 Jazzy dependencies |
| Configure hardware, build controllers and deploy policies | [hunter_deploy](https://github.com/HunterOpensource/hunter_deploy) · Motors, IMU, radio and policy configuration |

## Choose a robot

Switch robots in the top bar or launch a model directly with `./run.sh --robot hunter130_25dof`. Each model link opens its MJCF, URDF, meshes and motor parameters.

| Model | Body DoF | Model mass | Configuration |
| --- | ---: | ---: | --- |
| [`hunter130_25dof`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130_25dof/xmls) | 25 | 30.88 kg | Original Hunter130 with roll-only wrists |
| [`hunter130_29dof`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130_29dof/xmls) | 29 | 31.99 kg | Hunter130 body and upper arms with Hunter130S forearms |
| [`hunter130s`](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots/hunter130s/xmls) | 29 | 37.58 kg | Hunter130S with three axes per wrist |

All three robots have six degrees of freedom per leg and three at the waist. The 25 DoF model has five per arm, and the other two have seven. **The two 29 DoF robots differ in mass, link dimensions and inertia.** Use the policies and motion files for the exact model you select.

Each directory contains a MuJoCo model (`.xml`), a ROS robot description (`.urdf`) and a `motors.json` file with per-joint stiffness, damping, torque limits and action scales.

For **dexterous hands**, run `./run.sh --robot hunter130s_dexhand`. The simulator reuses the Hunter130S body policy and controls 21 finger joints per hand with position servos.

[25 DoF walking](assets/walk-hunter130-25dof.gif) · [29 DoF walking](assets/walk-hunter130-29dof.gif)

## Train your own policy

Both training projects support all three robots. Use a separate Python environment for each project. The examples below use Hunter130S.

### AMP locomotion and fall recovery

Each robot has 18 reference clips at 50 Hz. Seventeen cover walking, jogging and turning, and one shows how to get up after a fall. PPO updates the policy using task rewards such as velocity tracking, while the AMP discriminator evaluates motion style against the clips.

Follow the [AMP setup guide](https://github.com/HunterOpensource/amp#readme) to install the pinned mjlab version and apply the observation manager patch. From `amp`, start flat terrain training with 256 parallel environments. Replace `Flat` with `Rough` for uneven terrain.

```bash
python -m scripts.train Hunter130S-AMP-Flat --env.scene.num-envs=256
```

### SuperMimic whole-body motion tracking

SuperMimic trains a tracking policy with a differentiable world model. `GenCoord` represents the robot using root and joint states. `MaxCoord` uses the state of each rigid body. The desktop simulator uses `GenCoord` policies for live motion capture and the motion library.

Clone `supermimic` and `mjlab_research` as siblings and use Python 3.13 with uv. From `supermimic`, replace the example path with a training NPZ retargeted to Hunter130S.

```bash
uv run src/supermimic/scripts/train.py SuperMimic-GenCoord-Hunter130S \
  --motion-file /path/to/hunter130s/taichi_1.npz \
  --runner.run-name hunter130s-taichi
```

Training clips need the frame rate, joint names, joint positions and velocities, plus the root pose and velocities. The simulator’s playback files lack the velocity fields. See the [SuperMimic guide](https://github.com/HunterOpensource/supermimic#readme) for multiple clips and W&B sources, and the [motion loader](https://github.com/HunterOpensource/mjlab_research/blob/main/src/mjlab/tasks/tracking/mdp/commands.py) for the full field list.

## Test in simulation and deploy to hardware

The simulator runs body policies through ONNX Runtime at 50 Hz, updating joint targets every 20 milliseconds. Each robot has three files in the [simulator policy directory](https://github.com/HunterOpensource/hunter_sim/tree/main/assets/hunter_deploy/src/ec_controller/config/policy).

| Policy file | Mode | Command or reference |
| --- | --- | --- |
| `amp.onnx` | Keyboard or iBUS radio control | Forward and lateral speeds and turn rate |
| `mimic.onnx` | Live Rebocap tracking | Calibrated human motion stream |
| `skills.onnx` | Motion library and return to standing | Dance, martial arts and backflip clips retargeted to the selected robot |

**Deployment.** The simulator defaults to Hunter130S, while hardware deployment defaults to the 25 DoF Hunter130. With the two repositories side by side, run this command from `hunter_sim` to simulate the 25 DoF model with the deployment repository’s policies.

```bash
./run.sh --deploy ../hunter_deploy --robot hunter130_25dof
```

The control computer uses Ubuntu 24.04 and ROS 2 Jazzy. Run `bash install.sh --check` from `env_installer` for an offline check, then follow the [hardware guide](https://github.com/HunterOpensource/hunter_deploy/blob/main/README.md) to install dependencies and build the controllers. The 25 DoF robot defaults to HDV3, Hunter130S has its own preset, and the hybrid 29 DoF model requires an explicit motor mapping via `hardware:=`.

---

Thanks to EncosTech and the mjlab, AMP and SuperMimic contributors. See the [model directories](https://github.com/HunterOpensource/hunter_deploy/tree/main/src/ec_description/robots) and [motion credits](https://github.com/HunterOpensource/hunter_sim/blob/main/assets/dances/README.md) for sources and licenses.

Issues and pull requests are welcome in the relevant repository. When reporting a problem, include your robot model, OS version, launch command and steps to reproduce it.
