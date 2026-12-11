# Buduck

**A personal MicroDuck build for learning and fun, based on OpenMicroDuck.**

This fork uses English documentation and controls. Start with the [build documentation](docs/README.md), [printing guide](docs/structure.md), or [Motion Lab](motion-lab/README.md).

---

## What is this

OpenMicroDuck is a community reproduction of a bipedal robot platform: a 25 cm, sub-1 kg duckling with 15 degrees of freedom that walks, turns its head, makes sounds, and can run reinforcement-learning policies.

The hardware and software come from [JoyandAI/OpenMicroDuck](https://github.com/JoyandAI/OpenMicroDuck), based on MicroDuck from Pollen Robotics / Hugging Face. Upstream credit and license terms are in [NOTICE.md](NOTICE.md).

## Current progress

BAM actuator parameters for the Feetech HD-1910 follow the M6 parameters that Luwu Intelligence calibrated on the STS3215. They are already updated in the simulation RL project [microduck_rl](https://github.com/JoyandAI/microduck_rl/tree/develop/vendor/bam/bam/params/hd1910).

Base-model weights are released in the [policies](policies/) directory. The six ONNX files are deployable policies for the HD-1910. Observations are `[1,61]` and actions are `[1,14]`, with normalization baked into the graph. Deployment parameters and slot assignment are in [policies/README.md](policies/README.md).

| Model | File | What it does |
| --- | --- | --- |
| Walk | `OpenMD_walk.onnx` | Walks from a velocity command (`openmd_velocity`, iteration 9999). Used when the stick commands a nonzero speed. |
| Stand | `OpenMD_stand.onnx` | Stands when the commanded speed is zero (`openmd_velstand`, iteration 17500). |
| Ground pick | `OpenMD_ground_pick.onnx` | Bends down to pick something off the floor (iteration 3000; ankle gain 0.37 is baked into the graph). |
| Right kick | `OpenMD_kick_right.onnx` | Kicks with the right foot. Duration 0.5 s. |
| Roll | `OpenMD_roulade.onnx` | One forward roll. Duration 1 s. |
| Sit / stand | `OpenMD_sitstand.onnx` | Sit down and stand up; action scale is fixed at 1.0 in robotd 0.13.3. |

### Pi build target

Buduck now targets **one Raspberry Pi Zero 2 W with 512 MB RAM**, using the
existing HD-1910 servos, URT-2 USB adapter, and v0.1 / V1-era printed chassis.
Two Pis are already owned; the second is a spare. Making the control loop work
within 512 MB is part of this learning project, not a performance claim.

We will flash a Pi-compatible OS and adapt the runtime. Upstream's prebuilt
**Radxa images cannot boot this Pi**. No ready-to-flash Buduck Pi image or
hardware-qualified Pi runtime is provided yet. See the
[controller plan and acceptance checks](docs/main_controller.md#pi-build-acceptance-checks).

## BOM

The authoritative parts list is **[docs/bom.md](docs/bom.md)**. It records owned
hardware, remaining purchases, fastener quantities, battery integration, and
optional accessories. Parts can be bought together; testing still proceeds from
one servo to the assembled robot.

- **Reuse:** 15 HD-1910 servos, supplied cables and URT-2, one owned Pi Zero 2 W,
  and the existing printed parts. Plates 1 and 4 remain to print.
- **Setup:** microSD, Pi micro-USB power, micro-USB OTG adapter and USB data cable,
  an ordinary regulated 7.5 V servo adapter, a multimeter, bearings and screws.
- **Before balance control:** select and integrate one body IMU.
- **Untethered operation:** matching 2S battery and charger, 5 V Pi regulator,
  power protection/harness, and a bus-interface arrangement that fits.
- **Optional:** camera, audio, ToF, display cable and adjustable bench supply.
  A Radxa board and its HAT are not required purchases.

The boards have similar footprints, but Pi mounting and connector clearance still
need a fit check. The controller change does not require replacing the leg or
body geometry. See [printing notes](docs/structure.md).

Useful upstream BOM corrections and IMU documentation were incorporated from
[`b88bdd57`](https://github.com/JoyandAI/OpenMicroDuck/commit/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc).
The [update notes](docs/upstream-updates.md) explain the selections; newer V2 CAD,
metal parts, images and policies are a separate hardware revision.

## Architecture

The software follows the same loop as MicroDuck: offline PPO produces an ONNX, the board runs it at **50 Hz**, and the contract is **61-D observation → 14-D action**. The hardware uses alternative components documented by OpenMicroDuck. Changing the servo means retraining; the official ONNX is not a drop-in gait.

The diagram below is the inherited Radxa/HAT reference, not the selected Pi wiring.

![OpenMicroDuck hardware modules (planned)](docs/diagrams/hw-openmicroduck.svg)

Part selection, servo wiring, processes, and the control loop are in **[docs/README.md](docs/README.md)** ([architecture](docs/architecture.md) · [main controller](docs/main_controller.md) · [servos](docs/servo.md)).

## Working on this fork

```bash
git clone https://github.com/tnmygrwl/buduck.git
cd buduck
cd motion-lab
./setup.sh
./run.sh
```

Open http://127.0.0.1:18765. Simulation runs on the CPU and does not need the motor kit.

For printing, open [cad/openmicroduck.3mf](cad/openmicroduck.3mf) in Bambu Studio.
Use [cad/openmicroduck-assembly-opt.stl](cad/openmicroduck-assembly-opt.stl) as the
assembly reference and [cad/parts/](cad/parts/) for individual parts. See the
[structural notes](docs/structure.md) before choosing battery and shell variants.

Version differences and remaining upstream discrepancies are listed in [docs/bom.md](docs/bom.md#unresolved-upstream-differences);
verify them against the selected CAD and actual components before ordering.

## Licenses

| Content | License |
| --- | --- |
| Software | Apache-2.0 |
| Hardware and drawings derived from Microduck models | CC-BY-NC-SA-4.0 |

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). This replaces the conflicting license summary inherited from the upstream README; it does not relicense the project.

## Acknowledgements

This project is inspired by MicroDuck from Hugging Face / Pollen Robotics and reuses their publicly available training ecosystem. Once again, our thanks to the MicroDuck team for their pioneering work and open spirit — without them, this project would not exist. OpenMicroDuck is an independent community open-source project with no affiliation to Hugging Face or Pollen Robotics.
