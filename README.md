# CH32V00x KiCAD Library

KiCAD symbol and footprint library for the CH32V00x series microcontrollers.

## Overview

The CH32V00x is a low-power, cost-effective RISC-V microcontroller series from WCH (Nanjing Qinheng Microelectronics). This library provides KiCAD symbols and footprints to help you integrate these MCUs into your PCB designs.

## Features

- **Architecture**: 32-bit RISC-V core
- **Low Power**: Optimized for battery-powered applications
- **Cost-Effective**: Budget-friendly alternative to ARM Cortex-M0 MCUs
- **Peripherals**: GPIO, UART, SPI, I2C, ADC, timers, and more

## Installation

### Option 1: Manual Installation

1. Clone or download this repository
2. In KiCAD, go to **Preferences > Manage Symbol Libraries**
3. Add the path to `ch32_library.kicad_sym`
4. For footprints, go to **Preferences > Manage Footprint Libraries** and add the appropriate paths

### Option 2: Direct Path

Add this library path to your KiCAD project:
```
/home/sage/Documents/KiCAD Files/CH32_LIBs/ch32_library.kicad_sym
```

## Supported Devices

This library includes symbols and footprints for the CH32V00x family of microcontrollers.

## Usage

1. Open your KiCAD schematic
2. Press 'A' to add a symbol
3. Search for "CH32V"
4. Select the appropriate variant for your design

## Contributing

Contributions are welcome! If you find any issues or want to add support for additional CH32 variants, please submit a pull request.

## Resources

- [WCH Official Website](http://www.wch-ic.com/)
- [CH32V00x Datasheet](http://www.wch-ic.com/products/CH32V003.html)
- [MounRiver Studio IDE](http://www.mounriver.com/)

## License

This library is provided as-is for use in your KiCAD projects.

## Author

Maintained by the community for open-source hardware development.