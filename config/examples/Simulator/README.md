# Marlin Simulator

Complete configurations for [MarlinSimUI](https://github.com/MarlinFirmware/MarlinSimUI), which runs Marlin on your computer with a simulated machine. Use one to try out a feature, or as a starting point for simulating your own machine.

The two files in this folder are the general-purpose simulator configuration. Each subfolder is a particular machine:

| Folder | Machine |
|---|---|
| `Bedslinger` | Cartesian, 250 × 250 × 250 mm, BLTouch |
| `Cube Cartesian` | Cartesian, 300 × 300 × 300 mm, BLTouch. Run with `--machine cube` |
| `Cube CoreXY` | CoreXY, 300 × 300 × 300 mm, BLTouch |
| `Delta` | Delta, 140 mm radius |
| `Belt Printer` | CoreXY belt printer |
| `Toolchanger` | Four tools with `MAGNETIC_SWITCHING_TOOLHEAD`, docked at the rear |
| `Plotter XY` | Cartesian, with a pen on a servo |
| `Plotter XY 4 Pens` | The same with a pen for each of `T0` to `T3` |
| `Plotter CoreXY Pen Changer` | CoreXY, 118 × 140 mm, with `PEN_CHANGER` and eight pens in a dock on the right. Needs a MarlinSimUI with the pen changer dock |
| `Plotter Hanging` | `POLARGRAPH`, based on the Polargraph example |
| `Plotter Polar` | `POLAR`, with a pen on a servo |

The plotters need MarlinSimUI v26.12.24 or later to draw with a pen. See `MarlinSimUI=` in `ini/native.ini`.

## Building

Copy the two files to the `Marlin` folder of a matching Marlin version, then build and run the environment for your system:

- Linux: `simulator_linux_release` or `simulator_linux_debug`
- macOS: `simulator_macos_release` or `simulator_macos_debug`
- Windows: `simulator_windows`

See `ini/native.ini` in Marlin for the libraries to install.

`SERIAL_PORT_2` is enabled in the machine configurations. It provides G-code over TCP (port 8099) and the simulator's agent interface (`--agent-port`).
