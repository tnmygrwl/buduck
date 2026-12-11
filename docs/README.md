# Buduck build documentation

Buduck uses the OpenMicroDuck hardware and software as a learning project.
The current build uses **one Pi Zero 2 W (512 MB)**, **15 Feetech HD-1910-C001
servos**, a **URT-2** USB adapter, and the existing **v0.1 / V1-era prints**.

| Topic | What to read |
|---|---|
| Print the chassis | [Printing and structural changes](structure.md) |
| Buy bearings, screws, and electronics | [BOM and unresolved discrepancies](bom.md) |
| Understand the software and wiring | [Architecture](architecture.md) |
| Choose and configure the onboard computer | [Main controller](main_controller.md) |
| Check servo specifications, pin order, and IDs | [Servos](servo.md) |
| Integrate the optional bus IMU | [Feetech imu_to_servo 0.4.0](imu-to-servo.md) |
| Understand selected upstream updates | [Upstream update record](upstream-updates.md) |
| Try the policies without hardware | [Motion Lab](../motion-lab/README.md) |
| Inspect the released HD-1910 models | [Policies](../policies/README.md) |
| Find upstream projects and technical sources | [References](reference.md) |

## Build sequence

1. Inventory the servos, cables, and URT-2. Confirm cable pin order and power requirements.
2. Configure one unmounted servo at a time, assign its joint ID, and verify feedback.
3. Check the already printed parts against the inventory and actual servo fit; finish plates 1 and 4 from the existing local print project.
4. Assemble and verify home positions, joint directions, and IMU orientation.
5. Validate the complete Pi control loop against the [512 MB / 20 ms criteria](main_controller.md#pi-build-acceptance-checks), then bring up supported standing before walking.

These are test/assembly stages; parts can be purchased together. Exact IMU and
battery/power selections still need to be completed in the [BOM](bom.md).

The prearranged print project is [`cad/openmicroduck.3mf`](../cad/openmicroduck.3mf);
the individual parts are in [`cad/parts/`](../cad/parts/).
There are alternative shells and battery mounts: use the [printing guide](structure.md)
to distinguish them from the base part list.

## System overview

The training/deployment contract is **61 observations → 14 actions at 50 Hz**.
The mouth is the fifteenth servo and is controlled outside the locomotion policy.
Training uses MuJoCo / PPO offboard; onboard locomotion uses CPU ONNX Runtime.
Camera and ToF data feed higher-level behavior rather than the standard walking policy.

The selected controller is a **Pi Zero 2 W**, with compatibility and performance
work still required. The inherited diagram below describes the **Radxa/HAT
reference**, not verified Pi wiring; see the [controller guide](main_controller.md).

![Planned OpenMicroDuck hardware](diagrams/hw-openmicroduck.svg)

## Joint IDs

| Group | ID → joint |
|---|---|
| Right leg | 10 → right_hip_yaw; 11 → right_hip_roll; 12 → right_hip_pitch; 13 → right_knee; 14 → right_ankle |
| Left leg | 20 → left_hip_yaw; 21 → left_hip_roll; 22 → left_hip_pitch; 23 → left_knee; 24 → left_ankle |
| Neck / head / mouth | 30 → neck_pitch; 31 → head_pitch; 32 → head_yaw; 33 → head_roll; 34 → mouth |
| Body IMU | 200 |

In the upstream HAT arrangement, the HAT connects to mouth ID 34 and to the head chain
33 → 32 → 31 → 30. The neck connection branches to the left leg, right leg,
and body IMU. All share a half-duplex TTL bus; the target baud rate is **1 Mbps**.

![Servo wiring](assets/servos_connection.png)

**HD-1910 pin order differs from Dynamixel.** See [servo.md](servo.md) before wiring.
For Pi bring-up, the external URT-2 is the bus entry point. The body bus IMU's
firmware and frame format must match the host driver; see [IMU notes](imu-to-servo.md).

## Reading the inherited engineering notes

These guides translate the upstream snapshot; they are not a new hardware qualification.

| Evidence label | Meaning |
|---|---|
| Official | Vendor specifications or upstream software/design documentation |
| Source-derived | Inferred from device trees, code, register maps, or board scripts; not a production BOM |
| Planned | OpenMicroDuck design intent, not yet a validated compatibility matrix |
| Unresolved | Conflicting documentation or unspecified production parts |

Check the detailed guide for each interface. Current source and the actual
hardware take precedence over historical prices and planning notes.
