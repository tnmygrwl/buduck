# Buduck bill of materials — Pi Zero 2 W build

Selected build: **one Raspberry Pi Zero 2 W (512 MB), 15 Feetech HD-1910-C001
servos, and the existing v0.1 / V1-era printed chassis**. The second owned Pi is
a spare. Radxa is an upstream reference, not a required purchase.

You can buy the parts together. The stages below describe assembly and testing,
not a requirement to shop progressively. Items marked **selection open** need an
exact module, connector, or power rating chosen before ordering; this is not yet
a fully specified shopping cart.

## Already owned and print progress

| Item | Owned | Use / remaining work |
|---|---|---|
| Feetech HD-1910-C001 servos | 15 | Retain all; configure IDs one at a time |
| Servo cables and USB board (URT-2) | Kit supplied | Check the board revision, included cables, power input, and pin order before buying adapters |
| Raspberry Pi Zero 2 W | 2 | One onboard target, one spare; no additional computer needed |
| Printed parts | All print plates except 1 and 4 reported printed | Finish those plates from the existing local 3MF; inspect completeness and fit before assembly |

The kit contains servos, cables, and the USB board only. Do not count a battery,
IMU, power supplies, bearings, or structural screws as included. Check the small
servo-supplied hardware separately.

## Electronics and setup equipment

Quantities are for one robot. Check existing supplies before buying duplicates.

| Item | Specification / selection | Qty | Status and purpose |
|---|---|---|---|
| Controller | Raspberry Pi Zero 2 W, 512 MB | 1 | Owned; 65 × 30 mm board. Fit and full control-loop timing remain to be tested |
| Storage | MicroSD, 32–64 GB, A1 or better | 1 | Check owned stock; our practical choice, not a requirement to replace a suitable existing card |
| Pi power supply | Reliable regulated 5 V micro-USB supply; official 12.5 W supply or equivalent | 1 | Separate Pi power during setup; upstream USB-C PD adapter is not the Pi connector |
| USB host adapter | Micro-USB OTG male to USB-A female | 1 | Connect to the Pi's **USB data** port |
| USB data cable | USB-A to USB-C for the URT-2 | 1 | Check kit contents; must carry data, not just charge |
| Servo power adapter | Regulated **7.5 V DC, at least 3 A**, matching the actual adapter input; upstream specifies 5.5 × 2.1 mm barrel | 1 | For one-servo configuration and unloaded checks. Verify polarity; not a qualified supply for all 15 loaded motors |
| Servo adapter lead | Match actual URT-2 and supplied servo cable connectors | If needed | Upstream calls this PH2.0-to-5264 3P but also uses AMP naming; inspect before ordering. HD-1910 pin order is 1 Signal / 2 Vcc / 3 GND |
| Body IMU | LSM6DSV16X breakout supporting **3.3 V logic** over I²C/SPI, or compatible Feetech `imu_to_servo` board | 1 total | **Selection open.** Choose one initial path; direct I²C/SPI needs orientation/fusion integration, bus board needs firmware-matched decoding. See [controller guide](main_controller.md#pi-build-acceptance-checks) |
| GPIO header and IMU leads | 2 × 20, 2.54 mm header if absent; leads matching the selected breakout | If needed | Required for a GPIO-connected IMU, not for USB-only servo experiments |
| Digital multimeter | DC voltage and continuity | 1 | Check power voltage, polarity, and wiring |
| Hand tools | Small Phillips screwdriver; flush cutters/deburring tools | 1 set | Check screw-head fit; soldering tools only if fitting a header or making leads |
| Electrical insulation | Polyimide tape/sheet, heat-shrink, strain relief and standoffs | As needed | Adopt upstream's insulation between closely stacked boards; cut to actual Pi layout and leave cooling clearance |
| MicroSD reader | Compatible with the development laptop | 1 if needed | Flash and back up the Pi image |
| Display cable | **Mini-HDMI** to HDMI | Optional | Headless setup needs no display; Radxa's micro-HDMI cable does not fit |
| Adjustable benchtop supply | Current-limited supply within the servo voltage range | Optional | Debugging convenience only; an ordinary regulated adapter is sufficient for initial setup |

Do not power the servos from the Pi's USB or GPIO 5 V rail. The URT-2 connects
the data path to a separately powered servo bus. Confirm its board-specific
power routing before connecting both USB and external power.

Use a Pi-compatible OS image; the Radxa image is not usable on the Pi. The
[controller guide](main_controller.md) records the 512 MB goal and what must be
validated before walking. Camera, audio, and ToF are not required for that first goal.

## Fasteners and bearings for the existing prints

These screw counts are retained from the fork's **v0.1 / V1-era** detailed BOM.
Order a few spares if convenient, and confirm screw engagement against the actual
printed part and servo horn. The newer V2 counts belong to different geometry.

| Part | Specification | Planning quantity | Notes |
|---|---|---|---|
| M2 self-tapping screws | M2 × 5 mm, Phillips, flat tip | 56 | Existing chassis count |
| M2 self-tapping screws | M2 × 6 mm, Phillips, flat tip | 14 | Existing chassis count; do not delete because V2 omits them |
| M2 self-tapping screws | M2 × 8 mm, Phillips, flat tip | 46 | Existing chassis count |
| M2.5 self-tapping screws | M2.5 × 6 mm, Phillips, flat tip | 11 | Head structure; not M2.5 × 8 mm |
| M2 low-profile self-tapping screws | Servo-supplied type | 4 | Verify these are present in the kit |
| 6700K bearings | 10 × 15 × 3 mm | 3 | One per ankle and one for the jaw |
| ET2216 bearings | 16 × 22 × 4 mm | 1 | For the retained V1-era chassis. The V2 chassis takes 11 |

Plan for **four bearings total**. Dimensions here are bore × outside diameter × width.
Makerobots lists the outside diameter first. Its [V1 parts list](https://www.makerobots.cn/tutorial/openmicroduck/v1.0/bring-up/bom)
agrees with the [BOM shipped with our print project](https://github.com/JoyandAI/OpenMicroDuck/blob/d496f88c05d03e1748bc3602dda638e4d03b4673/docs/bom.md).
Use the [V1 assembly guide](https://www.makerobots.cn/tutorial/openmicroduck/v1.0/bring-up/assembly)
for mechanical placement and check the seats on the prints before fitting the bearings.

### Printed parts

PLA is recommended; TPU-95 is an option for foot pads.
This is the retained v0.1 / V1-era base list. Alternative battery holders and shells are
described in [structure.md](structure.md).

| Part | Qty | Notes |
|---|---|---|
| ankle_left                | 1    | -    |
| ankle_right               | 1    | -    |
| banana_pcb_locker         | 1    | -    |
| bottom_head_shell         | 1    | -    |
| face_part                 | 1    | -    |
| foot_left                 | 1    | -    |
| foot_right                | 1    | -    |
| hip_l                     | 1    | -    |
| hip_l1                    | 1    | -    |
| jaw                       | 1    | -    |
| jaw_soft                  | 1    | -    |
| left_shell                | 1    | -    |
| leg                       | 1    | -    |
| leg2                      | 1    | -    |
| motor_support             | 1    | -    |
| neck                      | 1    | -    |
| neck1                     | 1    | -    |
| neck_pitch                | 1    | -    |
| noenoeil                  | 1    | -    |
| power_support             | 1    | -    |
| right_shell               | 1    | -    |
| soft_mouth_top            | 1    | -    |
| sole_left                 | 1    | -    |
| sole_right                | 1    | -    |
| top_head_shell            | 1    | -    |
| trunk_base                | 1    | -    |
| upper_leg_left            | 1    | -    |
| upper_leg_right           | 1    | -    |
| upper_leg_rigidity_plate  | 1    | -    |
| upper_leg_rigidity_plate1 | 1    | -    |
| yaw2roll                  | 1    | -    |
| yaw2roll1                 | 1    | -    |
| yaw_roll_motion           | 1    | -    |

## Battery-powered integration

These parts are needed for untethered operation. The ordinary wall adapters above
let software and assembly work start before final battery wiring is settled.

| Item | Specification / selection | Qty | Status and constraints |
|---|---|---|---|
| Battery pack | Protected 2S Li-ion, 7.4 V nominal / **8.4 V fully charged**, sized for the selected printed holder | 1 | **Selection open.** Upstream uses 18650, 3400–3500 mAh, 2C; verify dimensions and actual simultaneous/peak current needs |
| Charger | Charger explicitly compatible with the chosen 2S Li-ion pack and its protection/balancing arrangement | 1 | Select with the battery; the Pi micro-USB supply is not a battery charger |
| Pi regulator | Regulated 5 V output; input range covers the whole 2S operating range, including 8.4 V full charge | 1 | **Selection open.** Size for Pi plus attached peripherals, verify transients and enclosure clearance; do not connect 2S directly to Pi power |
| Power harness | Rated wire, matching connectors, switch, fuse/protection and accessible motor-power disconnect | 1 set | Choose with the pack/current budget. Match polarity at both ends; connector names alone do not establish compatibility |
| Servo bus interface | Reuse URT-2 for external/tethered bring-up; compact compatible interface for final enclosure if necessary | 1 | URT-2 fit inside the body is unverified. Do not assume the Radxa Zero Robot HAT is Pi-compatible |
| Controller/IMU mounting | Insulated supports and cable retention | As needed | Try existing mounts first; only revise local mounting/port clearance if the fit check requires it |

The bus IMU and a direct I²C/SPI IMU are **alternatives**, not two mandatory
purchases. Direct I²C/SPI is possible with a host driver and timing/axis validation;
upstream's combined servo/IMU read is one implementation, not a Pi hardware rule.

## Optional features and upstream-only parts

| Item | Reference | Decision for this build |
|---|---|---|
| Camera | IMX219, with the correct Pi Zero camera ribbon and a fitting lens/module | Optional after locomotion; confirm camera-end connector and shell clearance |
| Audio | Upstream specifies a 3525 cavity speaker, 32 × 25 × 6.8 mm, 4 Ω / 3 W; microphone depends on HAT revision | Optional; Pi needs a compatible audio interface/amplifier. Speaker label and HAT connector descriptions still conflict across upstream docs |
| Cooling | Upstream V2 adds a 2006 fan (20 × 20 × 6.5 mm) and small heatsinks | Not mandatory for this Pi BOM; measure temperatures first. V2 fan requires its matching head geometry |
| Foot grip | TPU soles or silicone/rubber pads | Use the existing sole geometry; upstream's 30 mm × 87 mm × 1 mm adhesive pads target V2 feet |
| Radxa ZERO 3W and Zero Robot HAT | Upstream reference controller and integration board | Not selected; no Radxa purchase needed |
| V2 metal parts / roller hardware | 1 mm aluminum trunk and upper-leg stiffeners; skate parts | Not part of the existing printed build |

## Unresolved upstream differences

Reviewed against upstream commit
[`b88bdd57`](https://github.com/JoyandAI/OpenMicroDuck/commit/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc)
on 2026-12-11. See [upstream update notes](upstream-updates.md) for the exact
sources and why the V2 CAD and models were not substituted.

| Item | Evidence / difference | Decision |
|---|---|---|
| ET2216 quantity | The [V2 parts list](https://www.makerobots.cn/tutorial/openmicroduck/v2.0/bring-up/bom) distinguishes 1 for V1 from 11 for V2 | Use 1 for this print project |
| Fasteners | Old: M2×5/6/8 = 56/14/46; V2: M2×5/8 = 81/49 | Retain old counts with old prints; do not mix versions |
| Servo adapter | README 7.5 V / 6 A; detailed BOM 7.5 V / 3 A | ≥3 A for single-servo setup; establish full robot current budget separately |
| Camera | README IMX219 8 MP; detailed guide still says 5 MP | Buy by exact module compatibility, not the conflicting resolution description |
| Battery | 3500 mAh vs 3400 mAh | Holder dimensions, protection, current rating and connectors determine selection |
| Storage | Current README 32 GB A1+; detailed BOM 64 GB A2 | 32–64 GB A1+ is our starting choice; retain a suitable existing card |
| Audio | HAT microphone vs separate 6 mm mic; connector naming varies | No audio purchase required until its interface is selected |

Upstream supplier links and CNY prices remain available in the
[pinned upstream README](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/README_en.md#bom).
They are reference information, not confirmed US stock or delivery promises.

Pi specifications and setup references:
[Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/),
[Raspberry Pi getting started](https://www.raspberrypi.com/documentation/computers/getting-started.html).
