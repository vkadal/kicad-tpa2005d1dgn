# WILCS02PE KiCad Library

## Overview

KiCad symbol for Microchip WILCS02PE-I/100 WiFi module.

This library provides a cleaned and verified symbol suitable for SPI-based embedded designs.

---

## Features

* Correct pin mapping based on datasheet
* SPI interface clearly labeled
* Power pins verified
* Debug UART included
* Simplified for practical schematic use

---

## Datasheet

https://ww1.microchip.com/downloads/aemDocuments/documents/WSG/ProductDocuments/DataSheets/WILCS02IC-and-WILCS02-Family-Data-Sheet-DS70005557.pdf

---

## SPI Mapping (Important)

| Module Pin | Function |
| ---------- | -------- |
| SD_CMD     | SPI_CLK  |
| SD_DATA0   | SPI_MISO |
| SD_DATA1   | SPI_CS   |
| SD_DATA2   | SPI_MOSI |

---

## Usage

- Use SPI interface pins as defined
- Ensure proper 3.3V power supply
- Add decoupling capacitors close to VDD pins

## Notes

* SDIO naming in datasheet is confusing — SPI naming is used in this symbol
* Reserved and NC pins should not be connected
* Antenna keep-out area must be respected in PCB layout
* Some pins marked bidirectional to simplify ERC

---

## Files Included

* WILCS02PE.kicad_sym

---

## Author

Kadal Amutham

---

## License

MIT License (see LICENSE file)

