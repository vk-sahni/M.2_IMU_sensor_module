# M.2 RP2350 IMU Sensor Module

A KiCad hardware design for a compact M.2 Key A sensor module built around the Raspberry Pi RP2350B. The board combines an ICM-42688-P 6-axis motion sensor and a BME280 environmental sensor, with UAV and ArduPilot integration as the intended use case.

> **Project status:** Work in progress. The repository contains KiCad design files only; it does not include firmware or establish plug-and-play ArduPilot compatibility. The layout is fully routed and passes KiCad DRC with no errors, but ERC has not been re-run and no board has been built or tested. Do not use it for flight.

## GitHub repository description

> KiCad design for an M.2 Key A RP2350B sensor module featuring an ICM-42688-P IMU and BME280, intended for UAV and ArduPilot integration experiments.

## Design overview

- **MCU:** RP2350B
- **IMU:** ICM-42688-P (accelerometer and gyroscope; no magnetometer), I2C address 0x68, interrupt on GPIO6
- **Environmental sensor:** BME280 (pressure, temperature, and humidity)
- **Memory:** W25Q128JVSIQ QSPI flash and APS6404L PSRAM
- **Removable storage:** MicroSD card socket
- **Host connection:** M.2 Key A edge connector
- **Other interfaces:** USB 2.0 through the M.2 connector, SWD test points, and a power LED
- **Power:** 3.3 V from the M.2 slot, with ferrite-filtered rails for each sensor
- **Board:** 30 x 30 mm, 4 layers, 0.8 mm thick

The M.2 connector schematic maps 3.3 V power and sensor I2C signals, including separate `SDA`/`SCL` and `MPU_SDA`/`MPU_SCL` nets. Check the full schematic and target host pinout before connecting the module; M.2 is a connector format, not a guarantee of electrical or firmware compatibility.

## ArduPilot integration

This is a hardware design intended for UAV sensor and ArduPilot integration experiments. ArduPilot supports sensor communications over protocols such as I2C, SPI, UART, and CAN, but a sensor board still needs a compatible driver/backend, wiring, and configuration. This repository does not contain that firmware integration or demonstrate that an ArduPilot flight controller can detect these sensors through this M.2 connection.

Before attempting integration, verify the M.2 host pinout and voltage levels, determine which controller owns each bus, and confirm that the target ArduPilot firmware supports the required sensors and connection arrangement. See the official [ArduPilot sensor-driver documentation](https://ardupilot.org/dev/docs/code-overview-sensor-drivers.html).

## Repository contents

- `PCIe_Pie.kicad_pro` — KiCad project settings
- `PCIe_Pie.kicad_sch` and the other `*.kicad_sch` files — top-level and hierarchical schematics
- `PCIe_Pie.kicad_pcb` — PCB layout
- `PCIe_Pie.kicad_dru` — custom design rule for the M.2 edge fingers
- `lib/` — project symbol (ICM-42688-P) and footprint (2016 inductor)
- `packages3D/` — 3D models used by footprints
- `sym-lib-table`, `fp-lib-table` — KiCad library table configuration

## Open the design

1. Install KiCad.
2. Open `PCIe_Pie.kicad_pro`.
3. Review the complete schematic hierarchy and PCB, including the project-local footprint and 3D model libraries.

## Validation status

KiCad DRC reports no errors and no unconnected items; the remaining warnings are silkscreen and library-copy notices. ERC still needs to be run on the current schematic. The SW1/SW2 buttons are 1.9 mm tall, above the 1.5 mm M.2 component height limit, so check clearance or choose a lower part before fabrication. No fabrication outputs, assembled-board test results, sensor calibration results, or flight-test results are included in this repository.

## Safety

Treat the design as experimental. Verify the schematic, PCB rules, power rails, connector orientation, and signal levels before powering hardware. Bench-test and validate the complete sensor/firmware path before any UAV flight; do not rely on this module as a flight-critical sensor without appropriate testing and failsafes.

## References

- [ArduPilot sensor drivers and supported communication protocols](https://ardupilot.org/dev/docs/code-overview-sensor-drivers.html)
- [ICM-42688-P product page and datasheet](https://invensense.tdk.com/products/motion-tracking/6-axis/icm-42688-p/)
