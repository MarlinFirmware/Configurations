# Kingroon KP5L stock hardware

These examples target the KP5L with the **MKS Robin Nano V1 pin map**, TMC2208 standalone drivers and a portrait MKS Robin TFT24 (240 × 320). Check the hardware revision before selecting a configuration. The KP5L-DIY example targets different hardware.

| Folder | Z homing | Bed adjustment |
| --- | --- | --- |
| Z-min | Normally open switch on PA11, active LOW | Manual tramming at the corners and center |
| BLTouch | BLTouch signal on Z-min, active HIGH | Bilinear 4 × 4 mesh, enabled after G28 when valid |

Copy both headers from the same folder. Use the `mks_robin_nano_v1v2` environment. The menus start in English with Russian as a second language. The machine volume is 310 × 310 × 330 mm and the steps/mm are X160 Y160 Z800 E798.

## Before homing

- Back up settings and verify motor directions, endstops, thermistors and the correct bootloader filename for your board. Check cold temperature readings before heating.
- **Z-min** has only been compile-tested. With the nozzle safely above the bed, verify that M119 reports z_min as open, TRIGGERED and open as you press and release the switch. Check that it trips before nozzle contact. An open wire can prevent homing from stopping. Remove probe and mesh commands from start G-code.
- **BLTouch** assumes the probe is 30 mm to the right of the nozzle with no Y offset. Verify the wiring, probe operation and mount geometry. Calibrate the Z offset for your own machine. Generate a mesh with G29 after homing and save with M500. Check leveling with M420 V.
- Supervise the first homing and keep the power switch within reach. Stop if any direction or endstop is incorrect.

Adapted from the KP5L configuration by woxem and earlier work by Igor Samatov. The [2.1.3 community builds](https://github.com/kosfango/kingroon-kp5l-marlin) include additional source changes and are separate from these development branch examples.
