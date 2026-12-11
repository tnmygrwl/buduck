# Feetech bus IMU reference — imu_to_servo 0.4.0

Adapted into English from JoyandAI's
[firmware 0.4.0 development notes](https://github.com/JoyandAI/OpenMicroDuck/blob/b88bdd57cca4826153606ff5c8fd36d08d3ab9fc/imu_to_servo-dev-0.4.0.md).
This is an integration reference, not a driver implementation or a claim that
the board has been purchased/tested. It applies only to the identified 0.4.0
application. Use the original document for the full register map, writes, ID
changes and firmware-upgrade procedure.

The board is one possible **body IMU** for the Pi build. A direct I²C/SPI breakout
is another route with different host acquisition/fusion work; see the [BOM](bom.md).

## Interface and identification

- Default ID **200**, **1 Mbps, 8N1**, half-duplex TTL.
- Feetech frames: `FF FF ID LEN INSTR PARAMS CHK`. Dynamixel Protocol 2.0 frames
  beginning `FF FF FD 00` are not supported, even when reading address 124.
- `LEN = parameter_count + 2`; checksum is the low eight bits of the complement
  of the sum of ID, LEN, instruction/error and parameters. Multi-byte data is
  little-endian. There is no byte stuffing.
- A USB adapter may echo the transmitted request; the parser must distinguish
  that echo from a device response.

Before any writes or interpretation as attitude, identify the board with
**unicast reads**, not ID 200 or PING alone:

1. Read address 0, length 8. For 0.4.0, expect
   `00 04 00 44 4D <ID> 00 00`, including the queried ID. Model bytes `44 4D`
   mean model `0x4D44`; a real servo's registers are not this IMU map.
2. Read address 0, length 9. The application adds `01` as the ninth byte.
   The bootloader shares the eight-byte identity but cannot answer reads longer
   than eight bytes. A timeout is not healthy application evidence; rule out
   communication failures and bootloader state before accepting IMU data.
3. Read address **56, length 15** for the sample and status. Validate packet
   length, checksum, identity and freshness before feeding the control loop.

Patch value `1` at address **7** identifies **0.4.1**, not 0.4.0; do not silently decode an unverified
version using this map. Do not broadcast PING on a mixed servo/IMU bus because
multiple responses can collide. Do not send test position writes to an unidentified node.

## Sample format

The firmware samples at **120 Hz** and reports raw chip axes. The host handles
mounting rotation and conversion into the policy's coordinate frame and units.

| Address | Format | Meaning |
|---|---|---|
| 56–61 | Three signed little-endian int16 values | Gyroscope X/Y/Z; 0.0175 degrees/s per count |
| 62–67 | Three IEEE binary16 values | Quaternion x/y/z; reconstruct nonnegative `w = sqrt(max(0, 1 - x² - y² - z²))` |
| 68 | u8 | Sample counter, wraps at 255 |
| 69 | u8 | Status flags |
| 70 | u8 | Reserved zero |
| 124–135 | 12 bytes | Alias of 56–67, without sample counter/status |
| 136–141 | Three signed little-endian int16 values | Acceleration X/Y/Z; 0.000122 g per count, outside the 15-byte block |

Status byte 69 flags:

| Mask | Meaning |
|---|---|
| `0x01` | Fusion not ready or quaternion xyz all zero, per firmware definition |
| `0x02` | Communication/configuration failure or stale data |
| `0x04` | Unexpected IMU chip identity |
| `0x08` | More than four new samples between reads of the block |

When fusion is unavailable, communication fails, or the sample is over 100 ms
old, the first twelve bytes are all zero. This is **not** an upright robot.
The upstream convention retains the last valid host sample, but the host must
also track its age and stop balance control when stale; retaining a value does
not make it fresh. The valid identity orientation uses IEEE negative zero
(`0x8000`) for quaternion x, so inspect the raw bytes before numeric conversion.

## Control-loop implications

- Prefer the complete 15-byte block so the host can inspect counter and status.
  Do not infer freshness from an apparently plausible quaternion alone.
- For a combined Feetech SYNC READ, the IMU and servo requests must use the same
  address and length. The upstream arrangement uses address 56, length 15 and
  puts the IMU **first** in the ID list. Decode each node using its own register map.
- The board's possible 25 ms sync-response timeout exceeds our whole 20 ms
  control period. Do not use it as an acceptable normal cycle time. Measure bus
  latency and implement explicit host deadlines and fault behavior.
- The published frame inter-byte limit is 500 µs; send each request continuously
  and finish receiving its response before starting the next request.

Firmware flashing and ID changes are separate maintenance operations with motors
inactive and other bus masters stopped. Do not apply servo firmware tools or
XL330 register writes to this board. These details come from the pinned upstream
document and still require verification against the actual purchased firmware.
