# Mingda Magician X2

Printer: **Mingda Magician X2**
Board: **Langgo407 V3 (F4Z_MC ver3.0 and later)** (`BOARD_LANGGO407_V3`, STM32F407ZE)
Bed: 230 × 230 mm, Z 260 mm
Probe: Hall plate (fixed mount)
Drivers: TMC2208 (UART) on X, Y, Z, Z2, E0
Build environment: `LANGGO407ZE`

## Notes

- This is the board **ver3.0 and later**. Machines with an earlier F4Z_MC board need `BOARD_LANGGO407_V2`, which has a different probe pin.
- Two Z motors with a separate endstop each (`Z_MULTI_ENDSTOPS`), which squares the gantry at each homing.
- Z is 400 steps/mm and the X, Y and Z directions follow Mingda's source for this board.
- **Not tested on hardware.** The settings come from Mingda's own Marlin 2.0.x source (<https://github.com/stevekenney318/Mingda-X2-Pro2>). The pin assignments were cross-checked against community Klipper configurations for the same board.
- **No display.** The stock 480×320 FSMC touch screen is not supported yet. Control the printer from a host (OctoPrint, Mainsail, Pronterface) over USB.
- **Bootloader.** The `LANGGO407ZE` environment builds for a 32K bootloader (application at `0x08008000`), as in Mingda's source. Klipper ports for these machines use a 64K offset (`0x08010000`), so the offset can differ between bootloader versions. Keep a copy of the stock firmware and check before flashing.
- **Settings** are saved to the SD card (`SDCARD_EEPROM_EMULATION`). The board's W25Q64 SPI flash is not supported by Marlin.
- **Hall plate probe.** The Hall plate is a fixed probe (`FIX_MOUNTED_PROBE`, offset 0, 0, 0). It must be powered up before each probe, so `PROBE_ENABLE_DISABLE` is on with a 50 ms wake-up time. Z homes on the Z endstop; the probe is only used for leveling. Set the Z offset with `M851` (or babystepping) for your machine.
- **TMC2208 drivers** on X, Y, Z, Z2 and E0 are wired for single-wire UART. Currents are Mingda's values (X 500, Y 600, Z 600, E0 400 mA).
- **PID values** for the hotend are Mingda's; the bed uses the Marlin defaults. Run `M303` for your own heaters.
- The hotend is limited to 275°C. With the titanium heat-break, `HEATER_0_MAXTEMP` can be raised to 315.
- Input shaping, Linear Advance and power-loss recovery are not enabled.

## References

- Mingda's Marlin source: <https://github.com/stevekenney318/Mingda-X2-Pro2>
- Marlin PR: MarlinFirmware/Marlin#28994
