# TPA2005D1DGN KiCad Library

## Overview

This repository provides a KiCad symbol for the Texas Instruments **TPA2005D1DGN** Class-D audio amplifier.

The symbol is designed for:

* Clean schematic readability
* Correct electrical pin configuration
* Easy integration into embedded audio designs

---

## Features

* ✅ Verified pin mapping based on datasheet
* ✅ Proper pin types (Input, Output, Power) for ERC compliance
* ✅ Logical symbol layout for clean schematics
* ✅ Ready for direct use in KiCad projects

---

## Device Summary

* Device: TPA2005D1DGN
* Type: Filter-free Class-D audio amplifier
* Output: Bridge-tied load (BTL)
* Supply: 2.5V to 5.5V

---

## Pin Configuration

| Pin | Name | Type    | Description             |
| --- | ---- | ------- | ----------------------- |
| 1   | SHDN | Input   | Shutdown control        |
| 2   | NC   | Passive | No connect              |
| 3   | IN+  | Input   | Non-inverting input     |
| 4   | IN−  | Input   | Inverting input         |
| 5   | VO+  | Output  | Speaker output positive |
| 6   | VDD  | Power   | Supply voltage          |
| 7   | GND  | Power   | Ground                  |
| 8   | VO−  | Output  | Speaker output negative |

---

## Usage Notes

### Speaker Connection

* Use **VO+ and VO−** directly across the speaker
* Do **NOT** connect speaker to ground (BTL output)

### Input Signal

* The amplifier expects an **analog input**
* If using PWM from a microcontroller:

  * Add an **RC low-pass filter** before IN+

### Power Supply

* Place a **decoupling capacitor (e.g., 1µF–10µF)** close to VDD and GND

---

## Files Included

* `TPA2005D1DGN.kicad_sym` – KiCad symbol library file

---

## Installation

1. Open KiCad
2. Go to **Preferences → Manage Symbol Libraries**
3. Add this `.kicad_sym` file as a global or project library

---

## License

This library is released under the MIT License.

---

## Contribution

Contributions and improvements are welcome.

---

## Author

Created by Kadal Amutham

---

