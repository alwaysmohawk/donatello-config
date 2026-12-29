# Toolchanger tune-up, 2026-12-29

Notes from getting the StealthChanger printing again after about a year parked.
What was found, what was changed, and what is still open.

## How this config is put together

- Toolchanger plugin: `klipper-toolchanger-easy` (jwellman80), checked out at
  `~/klipper-toolchanger-easy` on `main`. Its macros are symlinked into
  `toolchanger/readonly-configs/`.
- **`homing.cfg` in the config root is included after the plugin's and overrides
  its `[homing_override]`.** The homing that actually runs is ours, not the
  plugin's. Plugin updates do not change it.
- Docks are not numbered left to right:

  | Tool | Dock X | Position |
  |------|--------|----------|
  | T0   | 5      | left     |
  | T2   | 150    | middle   |
  | T1   | 292    | right    |

- Offset calibration uses Axiscope (`[axiscope]` in `printer.cfg`). Its web page
  is on port 3000 of the printer. `[tools_calibrate]` (ball-probe calibration)
  cannot be loaded at the same time as `[axiscope]`.

## The Z offset bug (fixed)

Symptom: forever chasing first-layer height; every correction overshot.

Cause: after `G28 Z`, Klipper already applies the Tap `z_offset` of the active
`[tool_probe]`. Our `homing.cfg` then ran `_ADJUST_Z_HOME_FOR_TOOL_OFFSET`, which
added the same `z_offset` again. A configured -0.55 behaved as -1.10, and every
edit to `z_offset` moved the nozzle twice as far as intended. Evidence: gantry
level probes read about `z=-0.56` right after homing instead of about 0.

Fix:

- `homing.cfg`: the adjust macro no longer adds the probe offset.
- `toolchanger/tools/T*.cfg`: `z_offset` doubled (T0 and T1 -0.55 to -1.10,
  T2 -0.6 to -1.20) so the nozzle height did not change.
- After the fix, gantry level probes read between -0.02 and +0.01.

Second bug in the same file: `_APPLY_ACTIVE_TOOL_GCODE_OFFSETS` ran
`SET_GCODE_OFFSET` with the active tool's X/Y/Z offsets. The plugin now applies
tool offsets itself, so with T1 or T2 active they were applied twice (about 7 mm
too low in Z for T1). The macro is now empty; it is kept because `homing.cfg`
and `prime_lines.cfg` still call it.

## Which way the numbers go

- **Tap `z_offset` (in `[tool_probe Tn]`)**: closer to zero lowers the nozzle.
  -1.10 to -1.00 is 0.1 mm lower. Only T0's matters for normal printing, because
  only T0 homes.
- **`gcode_z_offset` (in `[tool Tn]`)**: more negative lowers that tool.
  It is relative to T0, so lowering T0 also lowers T1 and T2 by the same amount.
- A change of 0.01 now moves the nozzle 0.01.
- `SET_TOOL_PARAMETER T=1 PARAMETER=gcode_z_offset VALUE=...` changes a tool
  offset live, with no restart, until the next restart. Edit the file as well.
  Tap `z_offset`, macros and `printer.cfg` need a restart.

## Values at the end of the day

| Setting                  | Value  |
|--------------------------|--------|
| T0 Tap `z_offset`        | -1.00  |
| T1 Tap `z_offset`        | -1.10  |
| T2 Tap `z_offset`        | -1.20  |
| T1 `gcode_x_offset`      | -0.346 |
| T1 `gcode_y_offset`      | 0.165  |
| T1 `gcode_z_offset`      | -7.374 |
| T2 `gcode_z_offset`      | -7.819 (not recalibrated) |

T1's Z measured -7.224 on the Z switch (two runs: -7.228 and -7.219). After test
prints it was lowered by 0.2 and then raised by 0.05, giving -7.374. So on this
printer the switch reading put T1 about 0.15 mm too high. T0 was lowered 0.1 from
the fixed -1.10.

## Calibrating with Axiscope

X and Y (camera):

1. Home, gantry level, T0 on the shuttle. Centre T0's nozzle on the crosshair
   and click "Capture current position".
2. Click T1, centre its nozzle, then click the small grey **X** and **Y**
   buttons in the T1 row. Nothing is calculated until those are clicked.
3. Copy only X and Y into `T1.cfg`. The Copy link also includes "New Z", which
   is 0.0 unless a Z calibration has run. Pasting it wipes `gcode_z_offset`.

Z (switch on pin `PF4`, a Mellow MultiHead Zero, removable, last mounted at
X52.5 Y3.9 with the top of the ball near Z5.5):

1. Check the switch is mounted. Home and gantry level with T0, nozzles at 150 C
   and clean.
2. For each tool, with plain G-code moves: `G0 Z20`, then
   `G0 X52.5 Y3.9`, then `G0 Z7.6` (about 2 mm above the ball), then
   `PROBE_ZSWITCH`, then `G0 Z20`.
3. T1 offset = T1 trigger height minus T0 trigger height. Axiscope shows it in
   the T1 row.

Traps:

- **Never use `MOVE_TO_ZSWITCH` with T1 or T2.** It travels sideways at a height
  that ends up about 7 mm too low for a tool with a Z offset, and drives the
  nozzle into the side of the switch. This happened once; it lost steps.
  Height first, then sideways.
- After a failed `PROBE_ZSWITCH` ("No trigger"), re-home before trying again.
  A second attempt with no active tool crashes Klipper.
- A full `G28` taps Z wherever the toolhead is before it homes X and Y. If the
  toolhead is over the switch, use `G28 X Y` and then `G28 Z`.
- "Calibrate all Z-offsets" picks up every tool, including a broken one.
- A tool whose OptoTap is dead cannot be picked up: Klipper reports
  "All probes triggered" and shuts down.

## Other changes made today

- `prime_lines.cfg`: prime lines now run front to back along the left edge at
  X2, one line per tool, between Y55 and Y280 (they used to run along the front).
  About 22 mm of filament per tool; raise `variable_pre_prime` for more.
- `[axiscope]` Z switch position updated to X52.5 Y3.9 Z6.
- Plugin checkout moved from a stale local branch (`pr16-fix`) to `main`.
- Originals of every file changed are in `backups-20261229-z-offset/`.

## Still open

- **T2 (middle dock): OptoTap sensor is dead.** Unusable until fixed. It failed
  around the time a short blew the mains fuse, so check the board input and
  cable as well as the sensor. Its offsets have not been recalibrated.
- **T1 heater is slow near 230 C** (about a minute for the last 22 C at full
  power) and has tripped "not heating at expected rate" twice.
- **`PRINT_START` loads a saved mesh** (`BED_MESH_PROFILE LOAD=default`, saved
  2026-11-29) instead of probing a fresh one, and homes Z as soon as the bed
  reaches temperature with no heat soak. Both can look like a Z offset problem.
- **Shuttle seating repeatability is untested.** Test: `PROBE_ACCURACY` with T0,
  swap to T1 and back, repeat. Averages moving more than about 0.02 mm between
  pickups means seating is a factor.
- **Slicer standby temperature is backwards.** OrcaSlicer ooze prevention is on
  with a standby delta of +10, so parked tools run 10 C hotter. Use a negative
  delta (or a per-filament idle temperature) and a longer preheat time than 20 s.
- Klipper itself is well behind upstream; the plugin README asks for 0.13.0-707
  or newer and the printer is on 0.13.0-700.
- Mains fuse: the original was 8 A. A 10 A fast-blow is fitted for now; replace
  with 8 A slow-blow (marked `T8AL250V`).
- Ball-probe calibration with `[tools_calibrate]` was drafted and dropped in
  favour of Axiscope. If revisited: `spread` must exceed the ball's radius at
  the probing depth plus a margin (about 4.5 for a 10 mm ball at `lower_z: 1.0`)
  and still fit inside the Y travel at the probe's position, and
  `final_lift_z` must exceed the Z difference between tools (about 7.4 mm).
