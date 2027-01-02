# IcePick Delta

Configuration for the [IcePick Delta](https://github.com/TTN-/IcePick-Delta), a rotary delta printer by TTN on a RAMPS 1.4, using Marlin's `ROTARY_DELTA` kinematics. The values come from the Marlin 1 configuration in that repository (`Firmware/Marlin/Configuration.h`).

> **Beta:** `ROTARY_DELTA` has only been tested in the simulator, and this configuration has not been run on an IcePick Delta. Check homing and the arm directions with a hand on the power switch, then please report your results.

## Geometry

| Old setting | Value | Setting here |
|---|---|---|
| `BASE_RADIUS` | 135 | `ROTARY_DELTA_BASE_RADIUS` |
| `END_EFFECTOR_RADIUS` | 20 | `ROTARY_DELTA_EFFECTOR_RADIUS` |
| `DELTA_ARM_LENGTH` | 160 | `ROTARY_DELTA_UPPER_ARM` |
| `DELTA_DIAGONAL_ROD` | 302 | `ROTARY_DELTA_LOWER_ARM` |
| `Z_HOME_HEIGTH` + `END_EFFECTOR_TO_MOUNTPLATE` - `PULLEY_MOUNT_HEIGHT` | 245 + 190 - 63.5 = 371.5 | `ROTARY_DELTA_HEIGHT` |
| `Z_HOME_HEIGTH` | 245 | `ROTARY_DELTA_HOME_ANGLE` -0.6, `Z_MAX_POS` 245 |

The old firmware set the home position as a nozzle height of 245 mm. Here it is the arm angle at the endstops: -0.6° puts the nozzle at Z 245 with the dimensions above. All of these can be changed with `M665` and saved with `M500`.

## Check on your machine

- **Steps per degree.** The arm steppers are set in steps per degree of the large pulley: `3200 × pulley circumference / (16 teeth × 2 mm) / 360`. The values here use the pulley sizes measured by the author (452, 451, and 299 mm over 231°, plus the belt's pitch line), which gives 126.87, 126.59, and 130.75. The old formula gave 124.56, 124.84, and 120.86 for the same pulleys. Measure your own pulleys and set `M92 X Y Z`.
- **Arm order.** Arm A (X stepper) is at the front left, B (Y) at the front right, C (Z) at the back. With the old wiring the X and Y axes are turned 60° from where the old firmware had them.
- **Print height.** The arms stop near horizontal at the endstops, so the full 100 mm radius is reachable up to about Z 120. Higher up the reachable radius shrinks to a point at Z 245.
- **Feedrates.** `DEFAULT_MAX_FEEDRATE`, `DEFAULT_MAX_ACCELERATION`, jerk, and `HOMING_FEEDRATE_MM_M` for X, Y, and Z are in degrees, as in the old configuration.
