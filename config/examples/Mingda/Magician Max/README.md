# Mingda Magician Max

Printer: **Mingda Magician Max**
Board: **Langgo407 V1 (BC.DZ.PC000007)** (`BOARD_LANGGO407_V1`, STM32F407ZE)
Bed: 320 × 320 mm, Z 400 mm
Probe: Hall plate (fixed mount)
Drivers: TMC2208 (UART) on X, Y, Z, Z2, E0
Build environment: `LANGGO407ZE`

## Notes

- Two Z motors share a single Z endstop (`Z2` is wired to the extra stepper socket).
- The bed size is from a community Klipper configuration for the Max (<https://github.com/peekpt/Mingda-Magician-Max-Klipper-GD32>) and from the 320 × 320 × 400 size in Mingda's source. That repository describes a GD32 chip version; this example is built for the STM32F407 and has not been checked on a GD32 board.
- **Not tested on hardware.** The settings come from Mingda's own Marlin 2.0.x source (<https://github.com/stevekenney318/Mingda-X2-Pro2>). The pin assignments were cross-checked against community Klipper configurations for the same board.
- **No display.** The stock 480×320 FSMC touch screen is not supported yet. Control the printer from a host (OctoPrint, Mainsail, Pronterface) over USB.
- **Bootloader.** The `LANGGO407ZE` environment builds for a 32K bootloader (application at `0x08008000`), as in Mingda's source. Klipper ports for these machines use a 64K offset (`0x08010000`), so the offset can differ between bootloader versions. Keep a copy of the stock firmware and check before flashing.
- **Settings** are saved to the SD card (`SDCARD_EEPROM_EMULATION`). The board's W25Q64 SPI flash is not supported by Marlin.
- **Hall plate probe.** The Hall plate is a fixed probe (`FIX_MOUNTED_PROBE`, offset 0, 0, 0). It must be powered up before each probe, so `PROBE_ENABLE_DISABLE` is on with a 50 ms wake-up time. Z homes on the Z endstop; the probe is only used for leveling. Set the Z offset with `M851` (or babystepping) for your machine.
- **TMC2208 drivers** on X, Y, Z, Z2 and E0 are wired for single-wire UART. Currents are Mingda's values (X 500, Y 700, Z 600, E0 400 mA).
- **PID values** for the hotend are Mingda's; the bed uses the Marlin defaults. Run `M303` for your own heaters.
- The hotend is limited to 275°C. With the titanium heat-break, `HEATER_0_MAXTEMP` can be raised to 315.
- Input shaping, Linear Advance and power-loss recovery are not enabled.

## References

- Mingda's Marlin source: <https://github.com/stevekenney318/Mingda-X2-Pro2>
- Marlin PR: MarlinFirmware/Marlin#28994
