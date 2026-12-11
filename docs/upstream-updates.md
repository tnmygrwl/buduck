# Selected upstream updates for the Pi build

Reviewed on **2026-12-11** against JoyandAI/OpenMicroDuck main at
[`b88bdd57cca4826153606ff5c8fd36d08d3ab9fc`](https://github.com/JoyandAI/OpenMicroDuck/commit/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc).
The previous upstream base of this fork is
[`379e191`](https://github.com/JoyandAI/OpenMicroDuck/commit/379e191), followed by
Buduck's English documentation/tooling commit `325feb0`.

This is a selective documentation update, **not a full upstream merge**. It
preserves the already printed chassis, English docs, existing six HD-1910 models,
deployment settings and Motion Lab. No CAD, model weights, runtime or firmware
were replaced. No Pi image has been built and no robot hardware has been tested.

## Incorporated

| Upstream information | Buduck use |
|---|---|
| [Makerobots V1](https://www.makerobots.cn/tutorial/openmicroduck/v1.0/bring-up/bom) and [V2](https://www.makerobots.cn/tutorial/openmicroduck/v2.0/bring-up/bom) distinguish bearing quantities by chassis | Keep 3 × 6700K and 1 × ET2216 for the [original print project](https://github.com/JoyandAI/OpenMicroDuck/blob/d496f88c05d03e1748bc3602dda638e4d03b4673/docs/bom.md). V2 increases the ET2216 count to 11 |
| Insulation between controller, camera and HAT | Add insulation and mechanical clearance checks for our actual Pi layout |
| Fan, heatsink and more specific audio dimensions | Record as optional/reference items, with V2 and HAT dependencies visible |
| `imu_to_servo` 0.4.0 protocol | Add [English integration notes](imu-to-servo.md), including identity checks, Feetech-only frames, freshness and timing |
| Separate hardware, runtime and training repositories | Link the runtime as a reuse candidate; keep Pi portability and version matching explicit |

## Kept separate from this build

| Upstream change | Reason |
|---|---|
| V2 CAD and replacement `cad/openmicroduck.3mf` | Different head, camera orientation, feet, mounts and plate layout; the existing print project is already in use |
| V2 aluminum trunk and upper-leg reinforcement | Different construction, not a required consequence of selecting a Pi |
| V2 screw counts (81 M2×5 and 49 M2×8; no M2×6 row) | Keep the existing chassis counts of 56/14/46 for M2×5/6/8 and 11 M2.5×6 |
| Revised V1 `yaw2roll` meshes and roller parts | Earlier geometry also changed upstream; do not silently replace parts halfway through this print set |
| Radxa images, HAT PCB and IMU board design files | Reference material remains linked; none establishes Pi electrical or software compatibility |
| New V2 policy manifest and models in the training repository | Structure, calibration and normalization assumptions differ; preserve current models and settings until a deliberate migration is validated |

The Pi's 512 MB limit is an intentional learning constraint. The controller plan
requires measuring inference **plus** servo/IMU I/O and fault handling within the
20 ms loop, rather than assuming a bootable image means a walking robot.

## Source references

- [Pinned upstream detailed BOM](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/docs/bom.md)
- [Pinned English README: images, runtime, policies and supplier references](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/README_en.md)
- [Pinned structural changes](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/docs/structure.md)
- [Pinned IMU protocol](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/imu_to_servo-dev-0.4.0.md)
- [Pinned hardware design files](https://github.com/JoyandAI/OpenMicroDuck/tree/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/hardware_spec/hardware)
- [Runtime source candidate](https://github.com/JoyandAI/microduck)
- [Training and newer policy source](https://github.com/JoyandAI/microduck_rl/tree/develop)
- [Pi Zero 2 W specifications](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
- [Pi OS setup reference](https://www.raspberrypi.com/documentation/computers/getting-started.html)

Adapted documentation retains upstream attribution and license terms in
[NOTICE.md](../NOTICE.md). Supplier links are references, not verified local stock.
