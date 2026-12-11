# Main controller selection

This guide records Buduck's Pi plan and retains the upstream controller comparison. It distinguishes
vendor specifications, source-derived details, design plans, and unresolved
items using the [architecture guide's evidence labels](architecture.md).
It is not a newly measured compatibility matrix.

## 1. Selected Buduck controller: Pi Zero 2 W

Use **one of the two owned Raspberry Pi Zero 2 Ws**; retain the other as a spare.
The board has 512 MB RAM and a 65 × 30 mm footprint. Radxa remains an upstream
reference, not the current purchasing target. The sections below preserve the
reference-platform research rather than asserting it applies unchanged to Pi.

### Hardware and image plan

- Keep the existing v0.1 / V1-era chassis. Test the Pi mount, component height and
  cable clearance; micro-USB and mini-HDMI differ from Radxa's USB-C and micro-HDMI.
  Only local mounting/clearance changes may be needed.
- Start with a headless Pi-compatible OS (Raspberry Pi OS Lite is the initial
  candidate). Select OS bitness together with compatible runtime dependencies;
  do not assume Radxa packages, overlays or peripheral configuration transfer.
  This repository does not yet supply a Pi image or installation automation.
- Use the URT-2 through a micro-USB OTG adapter on the Pi's data port. During
  bring-up, supply the Pi through its power port and power the servo rail separately.
  Do not route servo power through the Pi.
- Choose one body IMU: a 3.3 V-compatible LSM6DSV16X I²C/SPI breakout with a host
  acquisition/fusion path, or the Feetech bus board with matching firmware support.
  The [0.4.0 protocol notes](imu-to-servo.md) describe the latter, not every IMU.
- Fit-check the URT-2 before considering internal mounting. Final integration may
  need a smaller half-duplex interface. A matching 40-pin footprint alone does
  not qualify the Radxa HAT: verify power, UART direction control and peripheral pins.
- A protected 2S battery needs a suitable 5 V regulator for the Pi and a correctly
  rated servo power path. See the [BOM](bom.md#battery-powered-integration).

The upstream [JoyandAI runtime](https://github.com/JoyandAI/microduck) is a source
candidate to inspect and reuse where compatible. This checkout contains models,
simulation tooling and hardware notes, not an installed robot controller.
Verify its selected version's Feetech support and Pi compatibility before deciding
which drivers need changes. The inherited Pollen Dynamixel examples are not
HD-1910 register/protocol instructions.

Changing the CPU alone does not require retraining the ONNX policies. Start with
the six existing HD-1910 models and their matching settings; verify joint order,
zeros, signs, gains, observation units and actual mechanics. Do not substitute V2
models merely because they are newer.

### Pi build acceptance checks

The goal is the **complete 50 Hz loop within 512 MB**, not just a fast inference
benchmark. No Pi hardware measurements have been made yet.

1. Boot headlessly and record OS/runtime versions, idle memory and free memory.
2. Configure one unmounted servo over USB, verify position feedback, then validate
   IDs/directions across the chain using the correct Feetech register map.
3. Read the body IMU with verified identity, axes, units, orientation and sample
   freshness. Direct I²C/SPI reads need not share a bus transaction with servos,
   but their timing must be included in the loop budget.
4. Load the matching **61-observation → 14-action** model on the Pi's CPU. Record
   process/whole-system memory, inference time, bus time and total cycle time,
   including tail latency and missed **20 ms** deadlines during sustained operation.
   Check temperature, throttling and power stability. Avoid active swapping in
   the control loop; SD capacity does not replace RAM.
5. Verify stale-sensor, lost-bus and stop behavior before supported standing,
   then attempt walking only after calibration and the timing checks pass.

Keep camera, voice, detector and optional UI services out of the initial build.
Use the laptop for development/training. Add features one at a time and remeasure;
only add cooling or replace the computer if measurements justify it. CPU locomotion
requires no NPU. The second Pi is not needed for a distributed balance loop.

### Upstream reference requirements

The documented Radxa ZERO 3W build uses 2 GB RAM, microSD and fitted headers.
Its UART/I²C/I²S, CSI, device-tree overlays, HAT and optional RKNN stack are
reference implementation choices. Audio and camera interfaces are not acceptance
requirements for the first Pi locomotion milestone.

## 2. Reference Microduck target

The cited product specification names RK3566 with an AI accelerator, **1 GB RAM /
32 GB storage**, without a board vendor. Source and device trees target
**Radxa ZERO 3W**, Armbian, and Debian Trixie user space:
`compatible = "radxa,zero-3w"`.

This is a software target, not confirmation that every production revision uses
the same retail board. See [updater design](https://github.com/pollen-robotics/microduck/blob/main/docs/design/updater-design.md).

## 3. RK3566

![RK3566 block diagram](assets/rk3566_block_diagram.png)

Image source: [Radxa ZERO 3 documentation](https://docs.radxa.com/zero/zero3).

| Feature | Chip / documented board values |
|---|---|
| CPU | Four Cortex-A55; 32 KB instruction + 32 KB data L1 per core; shared 512 KB L3 |
| Clock | ZERO 3W up to 1.6 GHz; chip-level descriptions may quote 1.8 GHz |
| GPU | Mali-G52 1-Core-2EE; OpenGL ES 3.2, Vulkan 1.1, OpenCL 2.0 |
| NPU | One core, up to 0.8 TOPS; INT8 / INT16 convolution; RKNN |
| Memory | 32-bit DDR3/DDR4/LPDDR3/LPDDR4/LPDDR4X controller; ZERO 3W 1–8 GB LPDDR4 |
| Video | 4K60 H.264/H.265/VP9 decode; 1080p H.264/H.265 encode |
| Camera | Four-lane MIPI CSI + approximately 8 MP ISP; board exposes 22-pin CSI |
| I/O | USB 3.0, GbE MAC, PCIe 2.1 ×1, UART/I²C/I²S/PWM; not all are exposed on each board |

For this robot, CPU handles the 61-value observation and 50 Hz inference;
CSI/ISP/MPP serve the camera stream; NPU serves planned perception;
UART/I²S/I²C serve the HAT.

## 4. ZERO 3W interfaces

![ZERO 3W connectors](assets/radxa_zero_3w.png)
![ZERO 3W system diagram](assets/zero-3w-interface-overview.png)

Images: [Radxa documentation](https://docs.radxa.com/zero/zero3);
the upstream diagram is labeled V1.11.

| Item | Documented specification |
|---|---|
| Size | 65 × 30 mm; Pi Zero-style mounting |
| CPU | RK3566, four A55, up to 1.6 GHz |
| RAM | 1 / 2 / 4 / 8 GB LPDDR4 |
| Storage | Optional 8–64 GB eMMC and microSD |
| Wireless | Wi-Fi 6 + Bluetooth 5.4 BLE; onboard antenna or U.FL |
| USB | USB 2.0 Type-C OTG for power/flashing; USB 3.0 Type-C host |
| Display | Micro-HDMI, up to 1080p60 |
| Camera | 22-pin, 0.5 mm pitch, four-lane CSI |
| Expansion | 40-pin, 3.3 V GPIO, UART/SPI/I²C/I²S/PWM |
| Power | 5 V / 2 A via OTG in the board specification |
| PMIC | RK817 with onboard codec |

Robot-specific routing:

- **UART2:** header → half-duplex HAT → servos and body IMU. Disable/mask the serial-getty assigned to this UART before using it for the bus.
- **I²C3 M0:** header pins 3/5 → codec and ToF. The reference overlay switches this controller away from M1 / FUSB302 USB-C PD, removing PD negotiation.
- **CSI:** IMX219 path to mediad.
- **I²S:** HAT TLV320AIC3104.
- **Wi-Fi / Bluetooth:** configd / btd, independent of the HAT.

ZERO 3E uses Ethernet instead of onboard wireless. It requires additional
Wi-Fi/Bluetooth hardware for the documented wireless workflows.

## 5. CPU policies and the NPU

### Locomotion

The reference runtime loads **ONNX** through CPU ONNX Runtime. The cited
`Cargo.toml` records ORT floor 1.23 / target 1.28.0; `policy::ensure_runtime`
checks for the dynamic library before starting inference. The upstream policy
Hub snapshot contained nine ONNX models, not RKNN files. Buduck's **HD-1910**
policy directory contains six separate adapted models.

The web simulator uses onnxruntime-web at the same 50 Hz contract.

### Detector status in the inherited snapshot

The NPU bring-up notes describe `duck-detect` dynamically loading
`librknnrt.so`, with RKNN runtime 2.3.2. Perception is intended to run near the
camera in mediad and publish features to robotd.

At that snapshot, the complete camera → detector → behavior path remained
unfinished. `duck-bench` was a separate benchmark copied to the board, not a
shipping behavior service. A raw NV12 tee existed, but the needed frame IPC path
was absent. The training repository was inaccessible and matching public RKNN
weights/datasets were not available to independently reproduce the training metrics.

Armbian left `npu@fde40000` disabled. The release preinstall hook invokes
`setup-npu.sh` to install an overlay; a **reboot** is needed to bind the driver.
Earlier packaging had included the script without calling it.

### Reported benchmark, not a new measurement

The cited bring-up document describes one ZERO 3, 2 Hz, 30 frames, three passes.

| Metric | Reported value | Qualification |
|---|---|---|
| Driver / runtime | 0.9.8 / 2.3.2 | Runtime agrees with cited Cargo metadata |
| Latency p50 / p95 | 25.7 / 58.4 ms | Inference + decode; excludes JPEG |
| Process CPU per frame | 20.7 ms | Includes CPU letterboxing 1280×720 → 320×320; NPU cost not isolated |
| SoC temperature | 63 °C | End-of-run reading |
| Detection count | Not supplied in table | Compared against manually annotated frames |

Model description: YOLO11n, 320×320, one class, about 3.9 MB INT8,
reported held-out mAP50 0.976. These are upstream self-reported results,
not independently reproducible measurements from this fork.

A separate approximately 20 KB `pet-detect` CNN uses microphone 40-band log-mel
features in its own **CPU worker**, unrelated to RKNN.

## 6. Small-board alternatives

### Zero-size SBCs

| Board | CPU | RAM | AI accelerator | CSI | Wireless |
|---|---|---|---|---|---|
| Radxa ZERO 3W | 4× A55, 1.6 GHz | 1–8 GB | 0.8 TOPS RKNN | Yes | Wi-Fi 6 / BT 5.4 |
| Pi Zero 2 W | 4× A53, 1 GHz | 512 MB | None | Yes | Wi-Fi 4 / BT 4.2 |
| Orange Pi Zero 2W | H618, 4× A53, 1.5 GHz | 1–4 GB | None | No; 24-pin expansion FPC instead | Wi-Fi 5 / BT 5.0 |
| BPI-M4 Zero | H618, 4× A53, 1.5 GHz | 2 / 4 GB | None | No; 24-pin expansion FPC | Wi-Fi 4/5 / BT 5.0 |

Pi Zero 2 W appeared in earlier runtimes and related robots, including
[Rhoban microban](https://github.com/Rhoban/microban). Its 512 MB RAM and slower
CPU make simultaneous ORT and media work a separate validation task; RKNN is
unavailable. It is the selected Buduck learning target; see the full-loop acceptance checks above.

H618 boards fit similar envelopes but lack the documented CSI/RKNN paths.
Other RK3566 Zero boards, such as Geniatech XPI-3566-ZERO, need individual pin
and device-tree checks.

### CM4-style modules

A carrier board can combine half-duplex servo hardware, codec, ToF, battery
distribution, and CSI. Mechanical compatibility with dual 100-pin CM4 connectors
does not establish complete electrical or software compatibility.

| Module | SoC | Implications |
|---|---|---|
| Raspberry Pi CM4 | BCM2711, 4× A72 | More CPU capacity; no RKNN; optional wireless/eMMC |
| Radxa CM3 | RK3566, 4× A55 | Similar software family; about 55×40 mm |
| Radxa CM3I | RK3568(J) | More interfaces; about 70×40 mm; industrial options |
| Orange Pi CM4 / Pine64 SOQuartz | Typically RK3566 | Check pins and wireless per module |
| Banana Pi BPI-CM4 | Other SoCs, e.g. A311D | Different accelerator/software stack |

The source guide favors RK3566 modules when changing the carrier while retaining
the existing perception stack.

## 7. Other SoC families

| SoC | CPU | AI | Porting considerations |
|---|---|---|---|
| RK3566 | 4× A55, typically 1.6–1.8 GHz | 0.8 TOPS RKNN | Reference family |
| RK3568 | 4× A55, commonly up to 2.0 GHz | Same general RKNN family | More PCIe/Ethernet/SATA; large development boards often need a smaller final module |
| SpacemiT K1 | 8× X60 RISC-V, commonly 1.6–2.0 GHz | Advertised 2.0 TOPS INT8 CPU extensions | Rebuild riscv64 stack; RKNN files and aarch64 binaries do not transfer directly |
| BCM2710A1 | 4× A53, 1 GHz | None | Pi Zero 2 W / Pi 3 family; less compute |
| BCM2711 | 4× A72, 1.5–1.8 GHz | None | Pi 4 / CM4; different vision acceleration path |
| BCM2712 | 4× A76, 2.4 GHz | No dedicated onboard NPU | Pi 5 / CM5; larger power/thermal budget |

K1's advertised AI acceleration is implemented through CPU extensions, not a
separate RKNN NPU. The source guide describes two four-core clusters, with AI
extensions in cluster 0, and vendor support for TFLite / ORT. Advertised TOPS
alone does not establish application speed.

Bianbu Robot is a K1-based robotics platform. Porting requires work on ORT,
device trees, media/MPP/GStreamer integration, and packaging. Source-reported
power figures are roughly 3–5 W TDP / 3.5 W typical; check the final board and
cooling before using it in the small enclosure.

Broadcom options are generally purchased as Raspberry Pi boards/modules.
RK3566/RK3568 have a broader module ecosystem. RK3588-class hardware can offer
more compute but exceeds the default power, cost, and thermal scope of this build.

## 8. Sources

- [RK3566 datasheet](https://rockchip.fr/RK3566%20datasheet%20V1.1.pdf)
- [ZERO 3 documentation](https://docs.radxa.com/zero/zero3), [product](https://www.radxa.com/products/zeros/zero3w/), [brief](https://dl.radxa.com/zero3/docs/hw/3w/radxa_zero_3w_product_brief.pdf)
- [Microduck press kit](https://pollen-robotics.com/microduck/press-kit/) and [store](https://store.pollen-robotics.com/products/microduck)
- [Runtime architecture](https://github.com/pollen-robotics/microduck/blob/main/docs/design/architecture.md), [robotd](https://github.com/pollen-robotics/microduck/blob/main/docs/design/robotd-design.md), [Cargo metadata](https://github.com/pollen-robotics/microduck/blob/main/Cargo.toml)
- [NPU bring-up](https://github.com/pollen-robotics/microduck/blob/main/docs/project/npu-bringup.md), [roadmap](https://github.com/pollen-robotics/microduck/blob/main/docs/project/roadmap.md)
- [Policy Hub](https://huggingface.co/pollen-robotics/microduck-policies), [web simulator](https://huggingface.co/spaces/pollen-robotics/microduck-simulator)
- [Pi Zero 2 W brief](https://pip-assets.raspberrypi.com/categories/584-raspberry-pi-zero-2-w/documents/RP-008359-DS-1-raspberry-pi-zero-2-w-product-brief.pdf)
- [Orange Pi Zero 2W](http://www.orangepi.org/orangepiwiki/index.php/Orange_Pi_Zero_2W), [BPI-M4 Zero](https://docs.banana-pi.org/en/BPI-M4_Zero/BananaPi_BPI-M4_Zero)
- [Compute Modules](https://www.raspberrypi.com/documentation/computers/compute-module.html), [Radxa CM3](https://docs.radxa.com/en/som/cm/cm3/getting-started/introduction)
- [K1 datasheet](https://cdn-resource.spacemit.com/file/chip/K1/K1_datasheet_en.pdf), [K1 documentation](https://github.com/spacemit-com/docs-chip/blob/main/en/key_stone/k1/k1_docs/k1_ds.md)

