# Repurposing the Siemens QAX913 (Synco Living) Central Unit

This guide allows you to completely repurpose the QAX913 for new uses—letting the display show whatever you want, the buttons control anything in your smart home, and the panel display alarms and notifications. You only need to connect to the internal 54-pin header (+ 1 reset pin) once on the bench; after that, all future firmware updates can be installed over the air (OTA) via KNX-RF. The 868.3 MHz KNX-RF link can be accessed using LoRa/FSK transceivers, a CC1101 (868 MHz), an 868 MHz-capable SDR, or similar hardware.

![Siemens QAX913 Front Panel with LCD and 17 Button Labels](qax913_docs_images/qax913_front_panel.jpg)
*Annotated front panel layout (`192 × 80` backlit monochrome LCD running custom firmware and 17 programmable buttons).*

A technical guide to reverse engineering, dumping, and running custom bare-metal firmware with over-the-air (OTA) updates on the **Siemens QAX913** central apartment unit.

> [!CAUTION]
> **Mains Safety & Service Port Warning**
> - **Always disconnect 230 V AC mains completely** before opening the enclosure or connecting any bench wires.
> - **Never plug the bottom RJ45 port into an Ethernet switch or router.** It is a Siemens KNX TP1 service interface carrying ~16 V DC and bus signals—not Ethernet.
> - **Firmware Copyright:** Do **not** distribute the original Siemens firmware. Dump your own unit's flash locally for backup and reference.

---

## 1. Why Repurpose the QAX913?

Retired or secondhand Siemens Synco Living **QAX913** units are wall-mountable, mains-powered smart-home panels packed with capable hardware:

- **ROMless 32-bit CPU:** NEC/Renesas `µPD703103A` (`D703103AGJ`, V850E/MA1) — **no internal flash and no readout protection**. Supported by open-source `v850-elf-gcc` and Ghidra.
- **2 MB Parallel NOR Flash:** Spansion `S29AL016J55TFIR2` (TSOP-48, 1M × 16-bit) — completely unlocked, no password or encryption.
- **512 KB External SRAM:** Cypress `CY62146EV30LL-45ZSXI` — plenty of room for framebuffers and OTA staging.
- **Extra Non-Volatile Storage:** ST `95256WP` (32 KB SPI EEPROM) and Atmel `AT45DB161E` (2 MB SPI DataFlash).
- **868.3 MHz KNX-RF Radio:** TI `MSP430F149` coprocessor + Infineon `TDA5250` FSK/ASK transceiver daughterboard, talking to the main CPU over an internal UART (`UART1`, 19,200 baud `8E1`, FT1.2 cEMI framing).
- **Wired KNX TP1 Interface:** Siemens `EIB-UART` transceiver on `CE+`/`CE-` and the bottom RJ45 port.
- **User Interface:** Monochrome `192 × 80` graphic LCD (SPI `CSI1`), 17 tactile front-panel buttons, backlight control, and buzzer.
- **Onboard I/O:** Potential-free 8 A / 250 V AC relay (Schrack `V23061-A1005-A302`) and rear universal sensor/input terminals (`B`/`M`).

![QAX913 Main PCB Overview (Chip Side)](qax913_docs_images/pcb_back_overview.jpg)

### 1.1 Connection to Home Assistant or Similar
Because the QAX913 already contains an 868.3 MHz KNX-RF radio (`MSP430F149` + `TDA5250`), a **LoRa/sub-GHz FSK microcontroller or transceiver** (configured for 868.3 MHz KNX-RF) can act as a wireless bridge between a server (such as a Raspberry Pi running **Home Assistant** or any other home-automation platform) and the QAX913.

This turns a retired heating controller into a clean, wall-mounted smart-home control panel with two-way communication:
- **Control devices with the 17 buttons:** Map the left/right rockers, 4 middle buttons, and 5-way navigation cluster to toggle lights, smart plugs, scenes, heating modes, or automations in Home Assistant.
- **Display live information on the LCD:** Push room temperatures, outdoor weather, real-time power consumption, electricity prices, solar production, or status alerts directly to the `192 × 80` monochrome display—and even toggle the backlight on demand.

### 1.2 How Header A and Header B Were Mapped (So You Don't Have To)
The Spansion `S29AL016J` flash chip uses a fine-pitch **TSOP-48** package with **0.5 mm pin spacing**—24 pins packed into just 11.5 mm along each side. To avoid desoldering the chip, every single pin of the Spansion flash had to be traced to the internal plated through-hole headers (**Header A** and **Header B**).

This was done by hand-probing the tiny TSOP-48 legs with a fine sewing needle wired to a microcontroller running an automated voltage-divider / continuity sweep script. For each flash pin touched with the needle, the script swept all 54 pins of Header A (and 16 pins of Header B) and measured millivolt drops to identify direct `< 15 mV` copper connections—uncovering subtle PCB quirks along the way (such as the swapped `A11`/`A13` lines and the `74LVC1G08GW` AND gate on `WE#`).

Because this entire mapping is now verified and documented in **Section 5**, you can skip all of that tedious needle-probing and wire straight into Header A and Header B12.

![Spansion S29AL016J TSOP-48 Close-Up with 10 mm Scale Bar](qax913_docs_images/spansion_annotated_scale.png)

---

## 2. System Overview

```mermaid
flowchart LR
    PI["Raspberry Pi\n(e.g., Model A+ V1.1)\n4 wires: 3.3V, GND, SDA, SCL"] -->|"I2C (/dev/i2c-1)"| MCP["Breadboard\n3× MCP23017\n(0x20, 0x21, 0x22)\n+ Decoupling Cap"]
    MCP -->|"Header A (44 pins)\n+ Header B12 (1 pin)"| QAX["Siemens QAX913\n(Mains Disconnected)\nSpansion S29AL016J Flash"]

    HA["Home Assistant Server\n(e.g., Raspberry Pi)"] <-->|"USB / Serial / Network"| GW["LoRa / FSK MCU Bridge\n(868.3 MHz KNX-RF)"]
    GW <-->|"868.3 MHz KNX-RF\n(OTA Updates, Buttons & Display)"| QAX2["Siemens QAX913\n(Wall-Mounted, 230 V AC)\nCustom Bootloader + App"]
```

### Bench Flashing vs. Day-to-Day Operation
1. **One-Time Bench Flash:** A **Raspberry Pi** (tested with a **Raspberry Pi Model A+ V1.1**) connects over a 4-wire I2C bus to **three `MCP23017` I/O expanders** on a breadboard, which drive the QAX913's parallel flash bus directly through internal test headers.
2. **Wireless Operation & Updates:** Once a custom bootloader is flashed, disconnect all bench wires and power the QAX913 normally from 230 V AC. Any **868.3 MHz LoRa/FSK RX/TX device** (for example, an SX1301/SX127x/SX126x-based LoRa transceiver or gateway configured for FSK KNX-RF mode, or a standard KNX-RF USB transceiver) can exchange data with Home Assistant and push OTA firmware updates over the air.

---

## 3. PCB Headers Overview

Opening the QAX913 reveals the main digital section (`µPD703103A` V850E CPU, Spansion `S29AL016J` flash, Cypress `CY62146` SRAM) and three internal plated through-hole headers.

![QAX913 Digital Core: Spansion Flash, Cypress SRAM, V850E CPU, Header A & Header B](qax913_docs_images/pcb_digital_core.jpg)

### 3.1 Header A (`2×27` = 54 pins + 5 staggered pins `AT1–AT5`)
Located **under the LCD glass** on the main PCB. Backed by nine 4-element `47 kΩ` (`4702`) resistor arrays, this header breaks out the entire parallel bus of the **Spansion `S29AL016J`** flash chip, plus `3.3 V` and `GND`.

![Header A Close-Up Showing 2×27 Pins, AT1–AT5, and 4702 Resistor Arrays](qax913_docs_images/pcb_header_a.jpg)

**Pin numbering (chip side up, with the KNX-RF daughterboard to one end):**
- **`AT1–AT5`:** 5 staggered holes above Header A (`AT1` closest to the KNX-RF module). Not needed for flashing.
- **`A1–A27`:** Outer row closer to `AT1–AT5` (`A1` closest to KNX-RF → `A27` furthest).
- **`A28–A54`:** Inner row closer to the V850E CPU (`A28` directly below `A1` → `A54` directly below `A27`).

**Key electrical findings on Header A:**
- **42 pins** map directly to the Spansion `S29AL016J` (`DQ0–DQ15`, `A0–A19`, `RESET#`, `CE#`, `RY/BY#`, `OE#`, and the two inputs to the `WE#` gate).
- **`3.3 V` rail:** Verified on **`A25`** and **`A53`** (either or both can power the board during bench flashing).
- **`GND` rail:** Verified on **`A50`**.
- **Do NOT tie `A26` to GND:** `A26` is an active signal line (~1.8 V–3.3 V), not ground. Leave `A26`, `A27`, `A51`, and `A54` unconnected.
- **Three critical PCB quirks:**
  1. **Crossed address lines:** **`A11` (`A42`) and `A13` (`A41`) are swapped** relative to the otherwise sequential pin order. Account for this in software bit-swizzling or wiring.
  2. **Gated `WE#` signal:** Spansion `WE#` (Pin 11) is driven through a `74LVC1G08GW` single 2-input AND gate (marked `VE` on the PCB): `WE# = A47 AND A52`. To write or erase the flash, **`A52` must be held HIGH** while **`A47` pulses LOW**.
  3. **Independent `RESET#`:** `A20` is **Spansion `RESET#`** only—it does **not** reset the V850E CPU.

### 3.2 Header B (`2×8` = 16 pins)
Located near the edge of the LCD, next to the main crystal and V850E CPU.

![Header B Annotated (Chip Side, Rotated 180°)](qax913_docs_images/header_b_annotated.png)

**Pin numbering (LCD-side up, with the LCD at the upper-right of Header B):**
- **Right column (top → bottom):** `B1` through `B8` (`B1` closest to LCD).
- **Left column (top → bottom):** `B9` through `B16`.

| Pin | Function / Behavior | Notes |
| :---: | :--- | :--- |
| **`B3`**, **`B15`** | **`GND`** | Alternative ground taps (`B15` is solid GND). |
| **`B4`** | **`3.3 V`** | Alternative 3.3 V power tap. |
| **`B12`** | **`V850E RESET#`** (pull-up ~7–10 kΩ) | **Essential:** Must be held **LOW** during flash access to keep the V850E CPU in reset and its bus tri-stated. |
| `B1, B2, B5, B6, B8–B10, B13, B14, B16` | NEC V850E N-Wire / MCU I/O | Proprietary NEC N-Wire debug interface (not usable with open-source JTAG/SPI tools). Potential spare GPIOs under custom firmware. |
| `B7`, `B11` | `NC` | Not connected. |

> [!TIP]
> **Only ONE wire is needed on Header B:** Because `3.3 V` (`A25`/`A53`) and `GND` (`A50`) are already on Header A, **`B12` (`V850E RESET#`)** is the only pin you need to tap on Header B.

### 3.3 Side Header `SH` (`8+9` = 17 pins)
Located along the far right edge of the PCB, wired directly to the **TI `MSP430F149`** RF coprocessor next to the `TDA5250` 868.3 MHz daughterboard and RJ45 service port. This header exposes the MSP430's standard 4-wire JTAG / BSL interface, which can be accessed with open-source tools (`mspdebug`, `msp430-elf-gcc`) if you ever wish to inspect or customize the radio coprocessor itself. For most repurposing projects, keeping the stock `MSP430F149` firmware untouched is ideal—it already handles low-level KNX-RF framing over `UART1`.

![RF Section Close-Up: RJ45 Port, MSP430F149, TDA5250 Daughterboard, and Side Header SH](qax913_docs_images/pcb_rf_and_sh.jpg)

---

## 4. Breadboard Setup & Wiring

### 4.1 Bill of Materials
- **Host controller:** Raspberry Pi (e.g., **Model A+ V1.1** or any 40-pin Raspberry Pi with `/dev/i2c-1` enabled).
- **I/O Expanders:** 3 × **Microchip `MCP23017`** (DIP-28) I2C 16-bit GPIO expanders.
- **Decoupling Capacitors:**
  - **Recommended:** A **`1 µF` to `10 µF`** ceramic (or electrolytic) bulk capacitor across the breadboard `3.3 V` and `GND` rails to prevent voltage sag during flash erase/program pulses. For best electrical noise immunity (per the `MCP23017` datasheet), optionally place a **`0.1 µF` (`100 nF`)** ceramic bypass capacitor right next to each `MCP23017`'s `VDD`/`VSS` pins as well.
  - **Alternatives if you don't have a `1 µF–10 µF` capacitor:** Connect **4–5 × `0.1 µF` (`100 nF`)** ceramic capacitors in parallel across the `3.3 V` and `GND` rails (`0.4–0.5 µF` total). Two `0.47 µF` capacitors in parallel also work well.
- **Breadboard & jumper wires** (plus pin headers or press-fit pins for Header A and a single jumper for `B12`).

> [!NOTE]
> **Why a Raspberry Pi instead of a small ESP32 board?**
> Small microcontroller boards such as an **ESP32** (e.g., XIAO ESP32-C3) typically cannot supply enough current on their onboard `3.3 V` regulator to power the QAX913 board cleanly, causing voltage drops that prevent reliable access to the Spansion flash. A Raspberry Pi's `3.3 V` rail powers both the three `MCP23017` chips and the QAX913 logic reliably.

### 4.2 Pure 4-Wire Raspberry Pi Connection
Because `A52` (`VE` enable) and `B12` (`V850E RESET#`) are both controlled by spare pins on `MCP0`, the Raspberry Pi only needs **4 wires** to the breadboard:

| Raspberry Pi 40-Pin Header | Signal | Breadboard Destination |
| :--- | :--- | :--- |
| **Pin 1** | `3.3 V` | Breadboard `+` (`3.3 V`) rail |
| **Pin 3** (GPIO2) | `I2C1 SDA` | `MCP0`, `MCP1`, `MCP2` **Pin 13 (`SDA`)** |
| **Pin 5** (GPIO3) | `I2C1 SCL` | `MCP0`, `MCP1`, `MCP2` **Pin 12 (`SCL`)** |
| **Pin 6** | `GND` | Breadboard `-` (`GND`) rail |

> [!NOTE]
> - **I2C Pull-Ups:** The Raspberry Pi already has onboard `1.8 kΩ` pull-up resistors on GPIO2 (`SDA`) and GPIO3 (`SCL`), so external I2C pull-ups are not required when using a Pi directly.
> - **Enable I2C:** Enable `/dev/i2c-1` via `sudo raspi-config` → *Interface Options* → *I2C*. For faster dumps/flashing, set 400 kHz in `/boot/config.txt` (or `/boot/firmware/config.txt`):
>   ```ini
>   dtparam=i2c_arm=on,i2c_arm_baudrate=400000
>   ```

### 4.3 MCP23017 Power, Reset & I2C Address Strapping
On **all three** `MCP23017` (DIP-28) chips:
- **Pin 9 (`VDD`)** → `3.3 V` rail
- **Pin 10 (`VSS`)** → `GND` rail
- **Pin 18 (`RESET#`)** → `3.3 V` rail *(must be tied HIGH!)*
- **Pin 12 (`SCL`)** → Pi Pin 5 (`GPIO3`)
- **Pin 13 (`SDA`)** → Pi Pin 3 (`GPIO2`)
- Place your **`1 µF–10 µF`** decoupling capacitor across the breadboard `3.3 V` and `GND` rails (optionally adding a `0.1 µF` ceramic near each chip's `VDD`/`VSS` pins).

Set the unique I2C addresses via **Pins 15 (`A0`), 16 (`A1`), 17 (`A2`)**:

| Chip | I2C Address | `A2` (Pin 17) | `A1` (Pin 16) | `A0` (Pin 15) | Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`MCP0`** | **`0x20`** | `GND` | `GND` | `GND` | Upper address (`A16–A19`) + Flash/CPU Control |
| **`MCP1`** | **`0x21`** | `GND` | `GND` | `3.3 V` | Lower address (`A0–A15`) |
| **`MCP2`** | **`0x22`** | `GND` | `3.3 V` | `GND` | 16-bit Data Bus (`DQ0–DQ15`) |

Verify with `i2cdetect -y 1` on the Raspberry Pi—you should see `20`, `21`, and `22` respond cleanly.

---

## 5. Complete Header-to-MCP23017 Pinout

### 5.1 Power & Ground (Breadboard Rails ↔ QAX913)
| Breadboard Rail | QAX913 Header Pin | Notes |
| :--- | :---: | :--- |
| **`3.3 V` (`+` rail)** | **`A25`** and/or **`A53`** | Verified 3.3 V logic rail on Header A |
| **`GND` (`-` rail)** | **`A50`** | Verified GND on Header A |

### 5.2 `MCP2` (`0x22`) — 16-Bit Data Bus (`DQ0–DQ15`)
| Spansion `S29AL016J` | Header A | `MCP2` Port | `MCP2` DIP-28 Pin | | Spansion `S29AL016J` | Header A | `MCP2` Port | `MCP2` DIP-28 Pin |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| `DQ0` (Pin 29) | `A1` | `GPB0` | Pin 1 | | `DQ1` (Pin 31) | `A28` | `GPA7` | Pin 28 |
| `DQ2` (Pin 33) | `A2` | `GPB1` | Pin 2 | | `DQ3` (Pin 35) | `A29` | `GPA6` | Pin 27 |
| `DQ4` (Pin 38) | `A3` | `GPB2` | Pin 3 | | `DQ5` (Pin 40) | `A30` | `GPA5` | Pin 26 |
| `DQ6` (Pin 42) | `A4` | `GPB3` | Pin 4 | | `DQ7` (Pin 44) | `A31` | `GPA4` | Pin 25 |
| `DQ8` (Pin 30) | `A5` | `GPB4` | Pin 5 | | `DQ9` (Pin 32) | `A32` | `GPA3` | Pin 24 |
| `DQ10` (Pin 34) | `A6` | `GPB5` | Pin 6 | | `DQ11` (Pin 36) | `A33` | `GPA2` | Pin 23 |
| `DQ12` (Pin 39) | `A7` | `GPB6` | Pin 7 | | `DQ13` (Pin 41) | `A34` | `GPA1` | Pin 22 |
| `DQ14` (Pin 43) | `A8` | `GPB7` | Pin 8 | | `DQ15` (Pin 45) | `A35` | `GPA0` | Pin 21 |

### 5.3 `MCP1` (`0x21`) — Address Bus (`A0–A15`)
| Spansion `S29AL016J` | Header A | `MCP1` Port | `MCP1` DIP-28 Pin | | Spansion `S29AL016J` | Header A | `MCP1` Port | `MCP1` DIP-28 Pin |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| `A0` (Pin 25) | `A9` | `GPB0` | Pin 1 | | `A1` (Pin 24) | `A36` | `GPA7` | Pin 28 |
| `A2` (Pin 23) | `A10` | `GPB1` | Pin 2 | | `A3` (Pin 22) | `A37` | `GPA6` | Pin 27 |
| `A4` (Pin 21) | `A11` | `GPB2` | Pin 3 | | `A5` (Pin 20) | `A38` | `GPA5` | Pin 26 |
| `A6` (Pin 19) | `A12` | `GPB3` | Pin 4 | | `A7` (Pin 18) | `A39` | `GPA4` | Pin 25 |
| `A8` (Pin 8) | `A13` | `GPB4` | Pin 5 | | `A9` (Pin 7) | `A40` | `GPA3` | Pin 24 |
| `A10` (Pin 6) | `A14` | `GPB5` | Pin 6 | | **`A13` (Pin 3)** *(swapped!)* | **`A41`** | `GPA2` | Pin 23 |
| `A12` (Pin 4) | `A15` | `GPB6` | Pin 7 | | **`A11` (Pin 5)** *(swapped!)* | **`A42`** | `GPA1` | Pin 22 |
| `A14` (Pin 2) | `A16` | `GPB7` | Pin 8 | | `A15` (Pin 1) | `A43` | `GPA0` | Pin 21 |

### 5.4 `MCP0` (`0x20`) — Upper Address (`A16–A19`) & Control Lines
| Signal | QAX913 Header Pin | `MCP0` Port | `MCP0` DIP-28 Pin | Direction / Behavior |
| :--- | :---: | :---: | :---: | :--- |
| `A16` (Spansion Pin 48) | `A17` | `GPB0` | Pin 1 | Output |
| `A19` (Spansion Pin 9) | `A18` | `GPB1` | Pin 2 | Output |
| `A18` (Spansion Pin 16) | `A19` | `GPB2` | Pin 3 | Output |
| Flash `RESET#` (Spansion Pin 12) | `A20` | `GPB3` | Pin 4 | Output (HIGH during ops) |
| Flash `CE#` (Spansion Pin 26) | `A21` | `GPB4` | Pin 5 | Output (active LOW) |
| `A17` (Spansion Pin 17) | `A44` | `GPA7` | Pin 28 | Output |
| Flash `RY/BY#` (Spansion Pin 15) | `A46` | `GPA5` | Pin 26 | Input (LOW = busy, HIGH = ready) |
| Flash `WE_B#` (`VE` Pin 1) | `A47` | `GPA4` | Pin 25 | Output (pulse LOW to write) |
| Flash `OE#` (Spansion Pin 28) | `A49` | `GPA2` | Pin 23 | Output (active LOW to read) |
| **`V850E RESET#`** | **`B12`** *(Header B)* | `GPA1` | Pin 22 | Output (**LOW** to hold CPU in reset) |
| **`VE` Pin 2 (`WE_A#` enable)** | **`A52`** | `GPA0` | Pin 21 | Output (**HIGH** during flash ops) |

### 5.5 Verifying the Connection Before Dumping or Flashing
When `B12` is held LOW and `A52` is held HIGH, issuing the standard Spansion **Autoselect** sequence (`0x555 ← 0xAA`, `0x2AA ← 0x55`, `0x555 ← 0x90`) should return:
- **Manufacturer ID (`0x0000`):** `0x0001` (Spansion / AMD)
- **Device ID (`0x0001`):** `0x2249` (`S29AL016J` Bottom-Boot)
- **Sector Protect (`0x0002`):** `0x0000` (unprotected)

Always dump the full **2 MB (`0x000000–0x1FFFFF`)** flash at least twice and confirm matching SHA-256 checksums before erasing any sector.

### 5.6 Complete Bench Wiring Example (Raspberry Pi → Breadboard → QAX913)
The photo below shows a complete working one-time bench setup using a **Raspberry Pi Model A+ V1.1** connected over just **4 wires** (`3.3 V`, `GND`, `SDA`, `SCL`) to the breadboard holding the **3 × `MCP23017`** expanders and **5 × `0.1 µF` parallel decoupling capacitors**, wired into **Header A** (`2×27` pin header, 44 active wires) plus the single **Header B12** (`V850E RESET#`) wire:

![Complete Bench Wiring: Raspberry Pi Model A+ V1.1 to 3x MCP23017 Breadboard and QAX913 Header A + B12](qax913_docs_images/pi_bench_wiring_annotated.jpg)

Once your custom OTA bootloader is flashed and verified in Sector 0, unplug the Header A and Header B12 jumpers, reassemble the QAX913, and reconnect 230 V AC mains—all future firmware updates happen wirelessly over 868.3 MHz KNX-RF.

---

## 6. Front-Panel Layout & 17-Button Map

The QAX913 has **17 tactile front-panel buttons** arranged around its `192 × 80` monochrome LCD: two double-rockers on each side, a 4-button row directly below the display, and a 5-button orange navigation cluster at the bottom.

![QAX913 Front PCB Showing LCD and 17 Tactile Buttons](qax913_docs_images/pcb_front_buttons.jpg)

```text
  [ L1 ]       +-------------------------+       [ R1 ]
  [ L2 ]       |      192 x 80 LCD       |       [ R2 ]
               +-------------------------+
  [ L3 ]       (M1)   (M2)   (M3)   (M4)         [ R3 ]
  [ L4 ]                 [N_UP]                  [ R4 ]
                    [N_ESC]  [N_OK]   [N_INFO]
                        [N_DOWN]
```

### Hardware Scanning Details
- **Keys `1–16`:** Scanned via a **`4 × 4` active-LOW matrix** driven on `PCD.0–PCD.3` (`0xFFFFF012` bits 0..3) and read on `P0.4–P0.7` (`0xFFFFF400` bits 4..7): `hw_key = row * 4 + col + 1`.
- **Key `17` (`N_INFO`):** Wired to a dedicated active-LOW GPIO pin on **`P2.5`** (`0xFFFFF404` bit 5).

| # | Name | Physical Location on QAX913 | Hardware Matrix / `hw_key` |
| :-: | :--- | :--- | :---: |
| **1** | `L1` | Left upper rocker — **Top** | **`hw_key = 3`** (`row 0, col 2`) |
| **2** | `L2` | Left upper rocker — **Bottom** | **`hw_key = 7`** (`row 1, col 2`) |
| **3** | `L3` | Left lower rocker — **Top** | **`hw_key = 11`** (`row 2, col 2`) |
| **4** | `L4` | Left lower rocker — **Bottom** | **`hw_key = 15`** (`row 3, col 2`) |
| **5** | `M1` | Middle row (4 round buttons under LCD) — **1st / Left** | **`hw_key = 16`** (`row 3, col 3`) |
| **6** | `M2` | Middle row — **2nd** | **`hw_key = 12`** (`row 2, col 3`) |
| **7** | `M3` | Middle row — **3rd** | **`hw_key = 8`** (`row 1, col 3`) |
| **8** | `M4` | Middle row — **4th / Right** | **`hw_key = 4`** (`row 0, col 3`) |
| **9** | `N_UP` | Bottom orange cluster — **Up** | **`hw_key = 13`** (`row 3, col 0`) |
| **10** | `N_ESC` | Bottom orange cluster — **Left / ESC** | **`hw_key = 9`** (`row 2, col 0`) |
| **11** | `N_OK` | Bottom orange cluster — **Center / OK** | **`hw_key = 1`** (`row 0, col 0`) |
| **12** | `N_DOWN` | Bottom orange cluster — **Down** | **`hw_key = 5`** (`row 1, col 0`) |
| **13** | `N_INFO` | Bottom orange cluster — **Right / Info (`i`)** | **`hw_key = 17`** (`P2.5` GPIO) |
| **14** | `R1` | Right upper rocker — **Top** | **`hw_key = 2`** (`row 0, col 1`) |
| **15** | `R2` | Right upper rocker — **Bottom** | **`hw_key = 6`** (`row 1, col 1`) |
| **16** | `R3` | Right lower rocker — **Top** | **`hw_key = 10`** (`row 2, col 1`) |
| **17** | `R4` | Right lower rocker — **Bottom** | **`hw_key = 14`** (`row 3, col 1`) |

---

## 7. Firmware Architecture & Building Your Own

### 7.1 Do Not Share Stock Firmware — Use Your Own Dump as a Reference
The stock Siemens firmware is proprietary and must not be redistributed. However, once you have dumped the 2 MB image from your own unit, you have everything needed to write **100% clean-room custom C firmware** compiled with **`v850-elf-gcc`**. Modern AI coding assistants paired with a disassembler (such as Ghidra or `v850-elf-objdump`) can rapidly analyze your local dump to verify clock registers, bus chip-select timings, LCD init bytes, and peripheral mappings without copying any Siemens code.

### 7.2 Key Hardware Facts for Custom V850E Firmware
- **Memory Map (from cold-boot bus initialization):**
  - `0x00000000 – 0x001FFFFF` (`CS0`, 16-bit): Spansion `S29AL016J` 2 MB NOR Flash (Bottom-Boot sectors: `SA0=16 KB`, `SA1=8 KB`, `SA2=8 KB`, `SA3=32 KB`, `SA4–SA34=64 KB` each).
  - `0x00400000 – 0x0047FFFF` (`CS2`, 16-bit): Cypress `CY62146` 512 KB SRAM.
  - `0xFFFFF000 – 0xFFFFFFFF`: V850E/MA1 Special Function Registers (SFRs) & internal RAM.
- **External Hardware Watchdog (Critical!):** The PCB includes an external watchdog timer that resets the V850E unless toggled periodically on **`P0.3` (`0xFFFFF400` bit 3)**. Pet `P0.3` in your main loop, long delays, and inside SRAM-resident flash routines!
- **Graphic LCD (`CSI1` SPI @ `0xFFFFF910`):**
  - `CS# = P1.1` (active LOW), `A0 (D/C) = P0.1` (`0` = cmd, `1` = data), `RESET# = P1.2` (active LOW).
  - Monochrome graphic display organized as **`192` columns × `10` vertical 8-pixel pages** (`1,920` bytes total = `192 × 80` pixels). With a compact `5 × 7` font (6 px pitch), this gives **10 rows × 32 characters** of crisp text plus inverted header bars and horizontal dividers.
- **Hardware Timer & Backlight (`TM0` @ `0xFFFFF600`, `P1.0`):**
  - `TM0` (16-bit timer, `TMC0 = 0xF3`, `PRM0 = 0x00`) ticks at **`1.2288 MHz`** (`19.6608 MHz / 16` → **`1,229` ticks = `1.000 ms`**, wrapping every `53.33 ms`), ideal for a lightweight `millis()` clock for backlight auto-off, ADC settling delays, and UI view timeouts. Because it wraps every `53.33 ms`, poll `millis()` inside long blocking loops (such as `lcd_flush()` and UART waits) so wraps are never missed.
  - The LCD backlight is driven on **`P1.0`** (active LOW when configured as GPIO with `PWMC1 = 0x35`, `PMC1.0 = 0`, `PM1.0 = 0`: `P1.0 = 0` turns the backlight ON, `P1.0 = 1` turns it OFF).
- **868.3 MHz KNX-RF Link (`UART1` @ `0xFFFFFA20`):**
  - Connects directly to the `MSP430F149` + `TDA5250` radio at **19,200 baud, `8E1`** using standard **FT1.2 cEMI** frames (`0x68 L L 0x68 C <cEMI> CS 0x16`, acknowledged with `0xE5`).
  - **Preventing `UART1` RX lockups (Critical!):** The V850E/MA1 `UART1` has only a 1-byte `RXB1` buffer, and flushing the `1,920`-byte LCD over SPI takes ~15–20 ms (enough for ~30 bytes to arrive at 19,200 baud). If an overrun, framing, or parity error sets `UAR1SIC` (`INTSER1` bit 7), `UART1` RX stalls until explicitly cleared. Poll `UART1` into a 256-byte software RX ring buffer via an idle hook inside `lcd_csi1_send()` (e.g., every 16 SPI bytes, `~0.25 ms`), and whenever `UAR1SIC & 0x80` is set, read `ASIS1` + `RXB1` and clear both `UAR1SIC` and `UAR1RIC`.
  - Each KNX-RF frame (~30–36 bytes at 16.384 kbps Manchester) occupies ~`32–35 ms` of airtime. Even with a 30 s dashboard push plus a 1-minute local sensor report, total channel occupancy stays around **~0.25%**—well below the ETSI 1% 868 MHz duty-cycle limit.
- **External `B`/`M` Universal Resistance & Temperature Input (`P5.0–P5.2` Mux → `ANI1` ADC):**
  - The rear `B`/`M` (`B9`/`M`) terminal is measured through a 3-phase self-calibrating analog bridge driven on **`P5.0`, `P5.1`, `P5.2`** feeding V850E 10-bit ADC channel **`ANI1`**:
    - `P5.1` HIGH → onboard reference resistor **`R_ref1 = 1,100.0 Ω`** (`0.1%`, typical `ADC ≈ 244`)
    - `P5.2` HIGH → onboard reference resistor **`R_ref2 = 1,300.0 Ω`** (`0.1%`, typical `ADC ≈ 511`)
    - `P5.0` HIGH → external sensor on `B`/`M` (`bm`)
    - Exact sensor resistance (canceling supply voltage, op-amp offset, and gain drift):
      $$R_{\text{sensor}}(\Omega) = 1100.0 + 200.0 \times \frac{A_{\text{bm}} - A_{1}}{A_{2} - A_{1}}$$
      In integer firmware, compute in deci-Ohms (`0.1 Ω`): `r_dohm = 11000 + 2000 * (bm - r1) / (r2 - r1)`.
  - **Supported probes & precision linearization:**
    - **Siemens `LG-Ni1000` (native stock hardware target):** `1,000.0 Ω` at `0 °C`, `1,100.0 Ω` at `22.00 °C`, `1,300.0 Ω` at `62.83 °C` (`~5 Ω/°C`, `~6.7 ADC counts/°C`).
    - **Siemens `NTC 1k` (e.g., QAC34 / QAC910 probe):** Official curve (`CE1N2705` / `CE1N1811`) is **`R25 = 1,000 Ω`**, **`B25/85 = 3419 K`**. Because `NTC 1k` changes `~45 Ω/°C` around room temperature and the bridge spans `200 Ω` across `~268` ADC counts (`~1.34 counts/Ω`), a bare `NTC 1k` yields **`~60 ADC counts/°C`** (`~0.017 °C/LSB` raw resolution).
      - **Use a lookup table, not a linear fit:** `NTC 1k` curvature shifts `dT/du` from `-5.69 K` at `27 °C` to `-3.76 K` at `18 °C` (`~0.9 °C` error) and `-2.89 K` at `12.5 °C` (`~3.8 °C` error). A 21-entry `1 °C`-step deci-Ohm LUT (`9..29 °C`, 42 bytes of flash—covering 100% of the hardware `0..1023` ADC range with margin) with linear interpolation cuts chord error to **`< 0.004 °C`**:
        ```c
        /* Siemens NTC 1k (R25=1000.0 Ohm, B25/85=3419 K), 9..29 C in 0.1 Ohm */
        static const uint16_t ntc1k_dohm_9_29[21] = {
            19161, 18358, 17594, 16867, 16175, 15516, 14888, /*  9..15 C */
            14289, 13719, 13175, 12656, 12160, 11688, 11236, /* 16..22 C */
            10805, 10393, 10000,  9624,  9264,  8920,  8592  /* 23..29 C */
        };
        ```
      - **Usable hardware window & outdoor pad:** The op-amp stage spans `~918–1,682 Ω` (`ADC 0–1023`), giving **`+12.0 °C .. +27.1 °C`** for a bare `NTC 1k` (ideal for indoor room temperature). For outdoor sensing below `+12 °C`, add a passive two-resistor pad (`820 Ω` in series with `NTC 1k || 820 Ω`, `0.1%` resistors) to map `-30 °C .. +50 °C` cleanly into `1,037–1,594 Ω`.
  - **Four firmware best practices for high-precision readings:**
    1. **RC settling time (`4,500 ms` per phase):** The analog input filter has a long RC time constant; stock firmware waits `450 × 10 ms = 4,500 ms` after switching `P5.0–P5.2` before converting. Short delays (e.g., `18 ms` or even a few hundred milliseconds) leave the filter unsettled and introduce bias.
    2. **Backlight interference guard:** Turning ON the LCD backlight (`P1.0`) shifts the analog reference rail (`r1` jumps sharply, causing large false temperature spikes). Always defer `B`/`M` ADC sampling while the backlight is ON (or an alarm is flashing) and reject samples whose `r1`/`r2` counts fall outside normal bounds.
    3. **Oversampling with sub-LSB retention:** Average **`15 × 4 = 60` ADC conversions per phase** (matching stock firmware, keeping the raw `0..61,380` sum) and accumulate e.g. `6 × 10 s` samples (`360` conversions/min) before computing `(bm - r1) / (r2 - r1)` rather than truncating to 10-bit integers, pushing internal resolution down to `~0.003 °C` (`~0.2 Ω` minute-to-minute stability on real hardware). Remember to poll `UART1` RX and `millis()` inside the 15-burst loop.
    4. **IIR smoothing on `r1` and `r2`:** Because the onboard `1,100 Ω` and `1,300 Ω` resistors only drift slowly with ambient PCB temperature, apply a gentle IIR filter across cycles (e.g., `α = 0.25`) to `r1` and `r2` to eliminate denominator jitter in `(r2 - r1)`.
- **Power Consumption:** On 230 V AC mains, total continuous draw with custom polling firmware is only **~0.6–0.9 W** (~0.45 W PSU overhead + ~0.10 W V850E + ~0.05 W radio). Auto-dimming the LCD backlight after 30 s already captures almost all practical power savings.

### 7.3 Designing a Permanent KNX-RF OTA Bootloader
Flashing via Header A is great for initial bring-up, but the real superpower of a repurposed QAX913 is a **permanent ~6 KB OTA bootloader** in the bottom flash sectors (`0x000000–0x00FFFF`) that lets you reflash the application slot (`0x010000+`) wirelessly in seconds—even after the unit is mounted on the wall.

**Recommended Bootloader Design:**
1. **Protected Flash Split:**
   - `0x000000 – 0x00FFFF` (64 KB, `SA0–SA3`): **Permanent Bootloader** — hard-guarded in software so the self-flasher refuses to erase or write below `0x010000`.
   - `0x010000 – 0x1FFFFF`: **Application Slot** — starts with a small 16-byte header (`magic`, `size`, `CRC-32`, `reserved`).
2. **Cold-Boot Recovery vs. Authenticated Runtime Entry:**
   - At power-on, the bootloader briefly listens on `UART1` (KNX-RF) for a private `HELLO` passphrase so you can always recover the unit after a power cycle; if no OTA request arrives and the application header's magic + IEEE CRC-32 are valid, it jumps straight into the application.
   - While the application is running normally, **do not rely on a static plaintext passphrase over the air**—instead, require a **cryptographically authenticated OTA trigger** (see **Section 9**). When verified, the application writes a magic token into SRAM (e.g., `0x0047FFF0`) and jumps to `0x00000000`, which tells the bootloader to enter OTA mode immediately without waiting for a power cycle.
3. **SRAM Staging & Safe Self-Flashing:**
   - Stream firmware chunks over KNX-RF (`BEGIN` → `DATA` chunks → `COMMIT`) into a staging buffer in the 512 KB Cypress SRAM (e.g., `0x00410000`), replying with chunk ACKs so lost packets are retried cleanly.
   - Verify the **IEEE CRC-32** of the complete image in SRAM *before* touching flash.
   - Execute the Spansion `S29AL016J` sector-erase and word-program routines from **SRAM (`.ramfunc`)**, because the NOR flash cannot be read for instruction fetches while it is busy erasing/programming—and remember to **toggle `P0.3` (watchdog) inline** inside the SRAM polling loops!
4. **Host-Side Transmitter & Throughput Optimization:**
   - Any **LoRa / sub-GHz FSK RX/TX device** capable of 868.3 MHz FSK (KNX-RF) or a KNX-RF USB transceiver can run a small Python uploader script to send the authenticated OTA trigger, stream the binary, wait for ACKs, and trigger reboot into the new firmware. Run the uploader directly on the RF gateway host (rather than over a fragile SSH port-forward) for unattended multi-minute transfers.
   - **Auto-probing the radio APDU ceiling & safe pacing:** The stock `MSP430F149` KNX-RF coprocessor rejects APDUs above ~24–26 bytes. Rather than hard-coding `16 B/frame` (~`32 B/s`), probe downward (`48 → 24 → 22 → 20 → 18 → 16` B/frame) on the first chunk to negotiate **`20 B/frame`** (`~50 B/s`, ~7 minutes for a ~22 KB firmware image). Keep a **`~60 ms`** inter-frame delay after receiving `ACK_DATA` (so any duplicate bootloader ACK frame clears the half-duplex radio) and **`~450 ms`** on 128-byte LCD-flush boundaries (`(offset & 0x7F) == 0`). If a rare RF collision ever corrupts an SRAM byte, the pre-flash IEEE CRC-32 check rejects `COMMIT` (`0xE4`), leaves NOR flash untouched, and keeps the QAX913 in OTA mode for an immediate retry without power-cycling.

---

## 8. Bidirectional KNX-RF Data Protocol & Multi-View Display

Keeping the stock `MSP430F149` + `TDA5250` radio firmware untouched makes bidirectional communication straightforward: the V850E simply exchanges standard **FT1.2 cEMI** frames over `UART1` (19,200 baud, `8E1`), and the radio handles 868.3 MHz KNX-RF modulation, CRC, and framing automatically.

### 8.1 Custom Payload Framing Over Stock KNX-RF
To coexist cleanly with any neighboring KNX-RF devices on 868.3 MHz without interfering with standard group addresses, encapsulate custom application messages inside standard KNX-RF `L_Data.req` / `L_Data.ind` group-write frames using a dedicated private group address and a **custom prefix byte** (for example, `0xEC <cmd_type> <payload...>`):

- **Keep payloads compact (~2 to 18 bytes):** Short payloads fit cleanly inside a single KNX-RF frame, minimizing airtime and packet loss.
- **Scale values to compact integers:** Send temperatures as little-endian `int16_t` in tenths of a degree (`21.5 °C` → `215`), power in tenths of a kW, currency rates in hundredths, and valve openings or percentages as `uint8_t` (`0–100`). This keeps packets tiny and eliminates floating-point code on the bare-metal V850E.

### 8.2 Host → QAX913: Live Telemetry & Multi-View Display Protocol
The `192 × 80` monochrome LCD (`10` pages × `32` characters) is large enough to act as both an always-on glanceable dashboard and an interactive multi-page controller:

1. **Main Dashboard View (Periodic Push):**
   - Split telemetry across two small packets pushed periodically (e.g., every 30 seconds) and immediately after any button-triggered state change:
     - **Packet A (`0xEC 0x10`):** Up to 7 scaled `int16_t` temperatures (e.g., outdoor temperature + 6 room/zone temperatures).
     - **Packet B (`0xEC 0x11`):** Power consumption (`kW`), energy price/cost rate, heating flow/return temperatures, and a bitfield of binary states (e.g., lights or smart plugs ON/OFF).
   - The QAX913 caches these values in SRAM and redraws the dashboard whenever the main view is active.
2. **Interactive Secondary Views (On-Demand Overlays):**
   - Pressing a button on the QAX913 notifies the host bridge, which fetches live state from Home Assistant (or another automation server) and pushes back a dedicated view packet:
     - **Zone / Room Detail View (`0xEC 0x14`):** Shows target setpoint, measured temperature, current heating mode, and radiator/zone valve percentage(s). A **first press** opens the detail view; a **second press** of the same button while the view is active toggles the mode (e.g., Comfort ↔ Eco/Precomfort) and refreshes the screen.
     - **Device / Valve List View (`0xEC 0x15`):** Packs multiple `uint8_t` percentages (e.g., up to 11 radiator valve openings or sensor levels) into a single frame and renders a two-column overview table. Pressing the same button again sends an explicit **Return to Main (`0xEC 0x17`)** packet.
     - **Desync-Proof Two-Press Confirm / Toggle Flows (`0xEC 0x16` & `0xEC 0x1E`):** For state-changing actions—such as starting/scheduling a smart appliance or toggling a heating guard—show immediate local feedback (*"Connecting..."*) on the LCD (`< 30 ms`) before transmitting RF, display live status plus any consumable/maintenance alerts (e.g., low rinse aid or salt) and a *"Press again to confirm"* prompt, and have the QAX913 transmit a **distinct virtual confirm key ID** on the second press only while that view is still open. This guarantees pressing local `ESC` or switching buttons can never desynchronize the host bridge and trigger an unintended action.
     - **Generic Alarm / Notification Banner (`0xEC 0x1C` / `0x1D`):** Reserve a dedicated row (e.g., Page 7) on the main dashboard for an inverted 30-character alert banner (split across two frames when >14 chars) with optional 500 ms backlight flashing and local dismissal via `N_INFO` (`key=17`, which also notifies the host to arm a re-reminder if the condition persists).
     - **Graphical Charts, Forecasts & Historical Timelines (Multi-Packet + `0xEC 0x25` ACK):** Richer views—such as 48-hour electricity price bar charts, weather forecasts (temperature, wind, or split-band cloud/rain), or multi-hour temperature timelines—require 5 or more consecutive packets (header + data chunks). Because 868.3 MHz is a shared channel, fire-and-forget multi-packet transfers can stall if even one chunk is lost to an RF collision. Have the QAX913 reply to each chunk with a lightweight **4-byte ACK (`0xEC 0x25 <typ> <seq>`)** and let the host retry unacknowledged chunks (e.g., up to 4 attempts), making multi-packet graphics just as reliable as OTA flashing.
3. **Zero-Latency Local Menus, Auto-Return & Backlight Control:**
   - Use the 4-button navigation cluster (`N_UP=13`, `N_DOWN=5`, `N_OK=1`, `N_ESC=9`) to drive an **on-device menu tree** with zero RF latency while browsing. Only send an authenticated request to the host bridge when the user presses **`N_OK`** on an item (keeping background RF and database load at zero), and let **`N_ESC`** step back one level—or exit straight to the main dashboard and turn the backlight off.
   - Every secondary view sets an expiration timestamp using the `TM0` 1 ms clock (for example, **60 seconds** for room/device views, **30 seconds** for menus/timelines, and **15 seconds** for action confirmations). When the timer expires, the QAX913 automatically returns to the main dashboard.
   - Any button press or incoming interactive view wakes the backlight via **`P1.0`** (`LOW`) and resets a **30-second** auto-off timer (`P1.0 HIGH`), keeping the panel dark at night and bright when interacted with. A dedicated key such as `N_INFO` can wake the backlight without triggering any action.

### 8.3 QAX913 → Host: Button Events, Local Sensors & Authenticated OTA Handoff
- **Button Events (`0xEC 0x22`):** Whenever the 17-key scanner detects a rising-edge press, the QAX913 immediately wakes the backlight and transmits an authenticated button packet containing the hardware key ID (`1–17`, or a virtual menu-item ID), a monotonic counter, and a 64-bit MAC.
- **Local Sensor Telemetry (`0xEC 0x24`):** If an external thermistor is wired to the rear `B`/`M` terminals, the QAX913 can periodically report calibrated temperature (`0.01 °C` `int16_t`), resistance (`0.1 Ω` `uint16_t`), and 10-bit `r1`/`r2`/`bm` diagnostics (e.g., a 1-minute average of `6 × 10 s` × `60` conversions whenever the backlight is OFF) in a single 16-byte frame for logging in a time-series database or Home Assistant.
- **Chunk Acknowledgments (`0xEC 0x25`):** Sent back to the host bridge as each chunk of a multi-packet chart, forecast, or interactive view is received, enabling automatic retransmission of dropped KNX-RF frames.
- **Boot Announcement (`0xEC 0x21`):** On startup (and retried every 5 seconds until paired), the QAX913 broadcasts an `ALIVE` packet so the host bridge immediately issues a fresh session seed and pushes the latest dashboard snapshot.
- **Authenticated OTA Handoff (`0xEC 0x09`):** When the host sends a valid signed OTA trigger, the QAX913 lights the backlight, displays an *"Updating..."* banner on the LCD, writes the SRAM magic value (`0x0047FFF0`), and jumps to `0x00000000` to hand off cleanly to the permanent bootloader.

---

## 9. Hardening 868.3 MHz RF Security (Authentication & Replay Protection)

### 9.1 Why Plain RF Commands and Static Passphrases Are Not Enough
Sub-GHz 868.3 MHz RF is an open broadcast medium. Anyone within radio range using an inexpensive SDR or FSK transceiver can passively record and retransmit packets:
- **Plain button packets** can be forged or replayed to toggle lights, heating zones, or appliances.
- **Static OTA passphrases** sent to a running application can be recorded once and replayed later to force the wall unit into bootloader mode or deny service.

Because the QAX913's `µPD703103A` (V850E) is a bare-metal 32-bit MCU with no hardware crypto engine, the security layer needs to be **tiny, deterministic, and resistant to both forgery and replay** while fitting inside short KNX-RF payloads.

### 9.2 Cryptographic Primitives: 128-Bit PSK & SipHash-2-4
A strong, practical choice for bare-metal V850E + Python host bridges is **SipHash-2-4** with a **128-bit Pre-Shared Key (PSK)**:
- **Compact & fast on V850E:** Reference SipHash-2-4 takes ~60 lines of freestanding C with **zero lookup tables** and outputs a **64-bit (8-byte) MAC**—small enough to fit inside a single 15-byte KNX-RF button packet alongside the key ID and counter.
- **Constant-time verification:** Verify MACs in constant time on both sides—using a bitwise XOR accumulator over all 8 bytes on the V850E and `hmac.compare_digest()` in Python on the host.
- **Private key hygiene:** Generate a random 16-byte PSK locally (e.g., `openssl rand -hex 16`), store it in an ignored `0600` C header at compile time and a `0600` key file on the host bridge, and never commit or publish it.

### 9.3 Session Handshake, Monotonic Counters & Source Filtering
To prevent replay attacks across both normal operation and power cycles, combine four layers of defense:

```mermaid
sequenceDiagram
    participant QAX as QAX913 (V850E)
    participant BR as Automation Bridge (868.3 MHz)

    Note over QAX: Power-on / Reset (sec_ready = 0)
    QAX->>BR: ALIVE (0xEC 0x21)
    Note over BR: Generate random 32-bit session_id and increment persisted host_ctr
    BR->>QAX: SESSION_SEED (0xEC 0x13, session_id, host_ctr, MAC)
    Note over QAX: Verify SipHash-2-4 MAC, store session_id & host_ctr, reset btn_ctr = 0

    Note over QAX: User presses front-panel button
    QAX->>BR: BTN (0xEC 0x22, key, ++btn_ctr, MAC)
    Note over BR: Check source SN allowlist, verify MAC & btn_ctr > last_btn_ctr, run action

    Note over BR: Admin initiates wireless firmware update
    BR->>QAX: OTA_TRIGGER (0xEC 0x09, ++host_ctr, MAC)
    Note over QAX: Verify MAC & host_ctr > sec_host_ctr, write SRAM magic & jump to 0x00000000
```

1. **Source Hardware Serial Filtering:** Every KNX-RF telegram includes the transmitter's 6-byte hardware serial number. The bridge strictly allowlists your QAX913's serial number and drops frames from any other device before further processing.
2. **Per-Boot Random `session_id`:** Because the QAX913 does not need to wear out flash/EEPROM on every button press, its `btn_ctr` lives in RAM and starts at `0` on boot. To prevent an attacker from replaying button presses captured from a *previous* boot, the bridge issues a fresh cryptographically random 32-bit `session_id` inside a signed `SESSION_SEED` packet whenever the QAX913 boots (`ALIVE`).
3. **Strict Monotonic `btn_ctr` (QAX913 → Host):** Each button press increments `btn_ctr` and signs `"BTN" || session_id || key || btn_ctr`. The bridge persists `last_btn_ctr` and drops any packet with `btn_ctr <= last_btn_ctr` or an invalid MAC.
4. **Persisted Monotonic `host_ctr` (Host → QAX913):** For host-initiated privileged commands (`SESSION_SEED` and `OTA_TRIGGER`), the bridge increments a 32-bit `host_ctr` saved atomically to disk (e.g., a `0600` JSON state file). The QAX913 rejects any `OTA_TRIGGER` (or re-seed) whose `host_ctr <= sec_host_ctr`, preventing replay of old session seeds or OTA triggers even if the bridge restarts.

### 9.4 Packet Formats & Verification Summary

| Direction | Command | Payload Layout (Little-Endian) | SipHash-2-4 MAC Input | Replay / Forgery Rule |
| :--- | :--- | :--- | :--- | :--- |
| QAX → Host | `ALIVE` | `0xEC 0x21 <ver> 0x00 0x00` | *(unauthenticated trigger)* | Bridge checks source SN allowlist; replies with new signed `SESSION_SEED` |
| Host → QAX | `SESSION_SEED` | `0xEC 0x13 <session_id:4B> <host_ctr:4B> <mac:8B>` | `"SEED" \|\| session_id \|\| host_ctr` | QAX verifies MAC; if already paired, requires `host_ctr > sec_host_ctr` |
| QAX → Host | `BTN` | `0xEC 0x22 <key:1B> <btn_ctr:4B> <mac:8B>` | `"BTN" \|\| session_id \|\| key \|\| btn_ctr` | Bridge verifies source SN, constant-time MAC, and `btn_ctr > last_btn_ctr` |
| Host → QAX | `OTA_TRIGGER` | `0xEC 0x09 <host_ctr:4B> <mac:8B>` | `"OTA" \|\| session_id \|\| host_ctr` | QAX requires `sec_ready`, constant-time MAC, and `host_ctr > sec_host_ctr` |

> [!TIP]
> **Display telemetry packets (`0x10`, `0x11`, `0x14`–`0x17`, multi-packet charts)** only update the local LCD and cannot actuate relays or enter OTA mode. Keeping them unauthenticated maximizes payload space for compact updates, while every state-changing action (buttons and OTA) is strictly authenticated and replay-protected.

---

## 10. Prototyping & Verification: Web Simulator & HIL Testing

Because wireless 868.3 MHz KNX-RF OTA flashing takes several minutes per firmware image—and because a wall-mounted unit controls real home-automation devices—it pays to adopt a **two-stage verification workflow** before deploying any final firmware version:

```mermaid
flowchart LR
    SIM["1. Web Simulator\n(Browser, Read-Only)\n192x80 Canvas + 17 Buttons"] -->|"UI & Layout Verified"| HIL["2. HIL Debug Build\n(-DQAX_SELFTEST=1)\nReal QAX913 + --debug-dummy Bridge"]
    HIL -->|"0xEC 0x2F Pass Bitmask\n(100% PASS)"| PROD["3. Production Build\n(Same C Source, No Selftest)\nOTA Flash + Live Bridge"]
```

### 10.1 Stage 1 — Browser-Based Pixel-Accurate Web Simulator
Before compiling and flashing UI changes onto the V850E, prototype them in a lightweight **local web-based QAX913 simulator** (e.g., a single-file Python HTTP server + HTML5 `<canvas>`):

- **Pixel-Accurate `192 × 80` Renderer:** Port the exact `font5x7` bitmap table and screen-drawing logic from your C firmware onto a `192 × 80` canvas overlaid inside a photo of the QAX913 front bezel. Every character width, inverted header bar, bar chart, and line graph renders pixel-for-pixel identically to the physical LCD.
- **Interactive 17-Button Faceplate & Backlight:** Map clickable hotspots over all 17 buttons (`L1–L4`, `M1–M4`, `R1–R4`, `N_UP/DOWN/OK/ESC/INFO`) and simulate the warm-green backlight with its 30-second auto-dim timer so you can test multi-level menus, second-press toggles, and timeout returns in seconds.
- **Strictly Read-Only Against Live Data:** Feed the simulator real sensor values via read-only `GET /api/states` calls to Home Assistant (or sample fixtures) so temperatures, valve percentages, and price charts look authentic, while **disabling all state-changing `POST` endpoints**. Clicking buttons only simulates toggles, appliance confirmations, and view changes locally in the browser—making it 100% safe to experiment without affecting your home.

### 10.2 Stage 2 — Automated Hardware-in-the-Loop (HIL) Testing on the Real QAX913
A browser simulator accelerates UI design, but it cannot catch real embedded hardware issues: 868.3 MHz RF collisions, `MSP430F149` frame limits, `UART1` stalls, hardware watchdog (`P0.3`) resets, `TM0` timer races, or backlight-induced ADC noise. Before promoting a firmware release to production, run an automated **Hardware-in-the-Loop (HIL)** cycle on the actual QAX913:

1. **Single-Source Debug vs. Production Builds:**
   - Build two binaries from the **exact same C source file**:
     - **Debug Edition (`-DQAX_SELFTEST=1`):** Includes an autonomous on-device test runner (`selftest_tick()`).
     - **Production Edition (default):** Identical code with the self-test stripped out.
2. **Safe Dummy-Bridge Mode (`--debug-dummy`):**
   - Temporarily pause the live automation bridge service and start the same bridge script in `--debug-dummy` mode.
   - In this mode, the bridge still exercises the **real 868.3 MHz RF transceiver**, real SipHash-2-4 `ALIVE` → `SESSION_SEED` pairing, real `0xEC 0x25` chunk ACK/retries, and read-only live sensor snapshots—but **never executes any real smart-home mutations** (light toggles, heating setpoint changes, or appliance starts are logged and return simulated confirmation packets).
3. **Autonomous Self-Test & Pass Gate:**
   - Flash the **Debug Edition** via hands-free KNX-RF OTA.
   - Immediately after `SESSION_SEED` pairing, the QAX913 autonomously steps through every button and every view—main dashboard, multi-packet charts/forecasts, room detail + simulated toggles, valve/device lists, action confirmations, and local menu requests—while verifying that all expected packets arrive, every screen renders cleanly without a watchdog reset, and any dropped RF chunks recover via `0xEC 0x25` retries.
   - Upon completion (~20–30 seconds), the QAX913 transmits a compact summary report (e.g., `0xEC 0x2F` containing a pass bitmask such as `0x7FFF` for 15/15 passing tests—including multi-step preview→confirm flows and alarm set/dismiss—total RX packet count, and error flags).
4. **Promote to Production:**
   - Only when the HIL cycle reports **100% PASS** do you OTA-flash the **Production Edition** and restart the live bridge service. This guarantees that every view, button, timer, and RF retry path has been proven on real silicon before unattended daily use.

---

## 11. Other QAX913 Connections & Repurposing Ideas

Beyond the display, keypad, and 868.3 MHz radio, the QAX913's rear terminal block makes it a versatile wall controller for custom automation:

| Terminal(s) | Original Purpose | Hardware Behind It | Repurposing Ideas |
| :--- | :--- | :--- | :--- |
| **`B` Terminals** (`B9`/`B1`/`B2` & `M` ground) | Universal / external temperature sensor inputs (e.g., outdoor or flow sensor) | Connected to the V850E ADC / analog input circuitry (`ADM0`/`ADCR` + `P5.0–P5.2` 3-step self-calibrating mux on `ANI1` with `1,100 Ω` / `1,300 Ω` refs) | - **External temperature probes** (`LG-Ni1000` natively, or `NTC 1k` with `B25/85 = 3419 K` LUT for `+12..+27 °C` indoor / `820 Ω` two-resistor pad for outdoor — use `4,500 ms` mux settle time and backlight-OFF guard; see **Section 7.2**)<br>- **Dry-contact binary inputs** (door/window reed switches, wall push-buttons, water-leak sensors, presence contacts)<br>- **Analog resistive sensors** (LDR ambient light sensor, potentiometer)<br>- **Pulse counters** (flow or utility meter pulses) |
| **Relay Output** (`Q13`/`Q14` or `Q11`/`Q14`) | Heating / DHW / switching group relay | Schrack `V23061-A1005-A302` potential-free relay (12 V DC coil, **8 A / 250 V AC**) | Direct local switching of a circulation pump, zone valve, electric towel warmer, ventilation fan, or lighting load—controlled from the front buttons or wirelessly via KNX-RF. |
| **`CE+` / `CE-`** | Wired KNX TP1 bus | Siemens `EIB-UART` transceiver + EPCOS chokes (`UART0`) | Integrate the custom firmware directly into a wired KNX TP1 installation alongside or instead of 868.3 MHz RF. |
| **Bottom RJ45 Port** | Siemens `OCI700.1`/`OCI702` service interface | `Pin 1: CE+`, `Pin 2: CE-`, `Pin 5: ~16 V`, `Pin 7: Tool ID`, `Pin 8: GND` | Wired KNX TP1 commissioning/logging via a proper TPUART / NCN5120 / KNX USB adapter (**never** plug into Ethernet!). |
| **`L` / `N`** | 230 V AC mains supply | Isolated `PT-04SI-R3` power sub-board (`30 V`, `12 V`, `3.3 V`) | Clean, built-in isolated power supply for permanent wall mounting—no external wall wart required. |
| **Onboard SPI Flash & EEPROM** | Stock config & logging | ST `95256WP` (32 KB) + Atmel `AT45DB161E` (2 MB) on `CSI2` | Store custom fonts, icons, calibration curves, schedules, or local historical telemetry logs. |

---

## 12. Quick Troubleshooting Checklist

- **`i2cdetect` misses an `MCP23017`:** Check `RESET#` (Pin 18) is tied to `3.3 V`, verify `A0/A1/A2` strapping, and confirm `SDA`/`SCL` are not swapped.
- **Autoselect returns `0x0090` or floating `0xFFFF`/`0x0000`:** Ensure `A25`/`A53` (`3.3 V`) and `A50` (`GND`) have solid contact on Header A, and `B12` (`V850E RESET#`) is solidly connected to `MCP0` Pin 22 (`GPA1`).
- **Reads work, but erase/program fails:** Confirm **`A52`** (`VE` Pin 2) is wired to `MCP0` Pin 21 (`GPA0`) and driven HIGH during write commands, and check `3.3 V` rail stability with your decoupling capacitor (`1 µF–10 µF` or parallel `0.1 µF` ceramics).
- **Some address/data bits look wrong:** Double-check for loose unsoldered Header A pins and verify that **`A11` (`A42`)** and **`A13` (`A41`)** are mapped in their swapped positions.
- **Custom firmware resets every ~1–2 seconds on 230 V mains:** You forgot to pet the external hardware watchdog on **`P0.3`**!
- **Button presses are dropped with invalid MAC / replay errors:** Confirm both the QAX913 firmware and host bridge share the exact same 16-byte PSK, verify the QAX913's hardware serial number is allowlisted on the bridge, and check that `ALIVE` → `SESSION_SEED` completed cleanly after the last reboot.
- **Authenticated OTA trigger is ignored:** Verify the bridge has an active `session_id` matching the running QAX913 and that `host_ctr` is strictly greater than the last value accepted by the unit (if the host state file was deleted, power-cycle the QAX913 so it re-pairs via `ALIVE`).
- **QAX913 stops receiving dashboard updates overnight (`UART1` RX lockup):** Ensure your firmware clears V850E `UAR1SIC` (`INTSER1`) overrun/framing errors (`ASIS1` + `RXB1` + clear bit 7) and polls `UART1` RX into a software ring buffer inside `lcd_csi1_send()` (see **Section 7.2**).
- **OTA upload finishes transfer but fails `COMMIT` with `0xE4` (CRC mismatch):** The bootloader's pre-flash SRAM CRC-32 check caught a rare RF bit error before touching NOR flash and kept the unit safely in OTA mode—simply re-run the upload without power-cycling, keep inter-frame pacing ≥ `60 ms` (`450 ms` on 128-byte LCD-flush boundaries), and run the uploader locally on the RF gateway host.
- **Multi-packet charts or forecasts stall on "Loading...":** Add per-chunk `0xEC 0x25 <typ> <seq>` acknowledgments and host retries (see **Section 8.2**) so occasional 868.3 MHz RF collisions recover automatically.
- **External `B`/`M` thermistor readings jump sharply or freeze:** Wait `4,500 ms` per `P5.0–P5.2` mux step for RC settling, defer ADC sampling whenever the LCD backlight (`P1.0`) is ON or an alarm is flashing, discard samples whose internal `r1`/`r2` (`1,100 Ω` / `1,300 Ω`) reference counts fall outside normal bounds, and use the `B25/85 = 3419 K` deci-Ohm LUT (`9..29 °C`, not a linear fit) with `60×` sub-LSB oversampling and `r1`/`r2` IIR smoothing for `NTC 1k` probes.

---

## License & Disclaimer

- **License:** This documentation and its original photos/diagrams are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
- **Trademark & Non-Affiliation Disclaimer:** *Siemens* and *Synco Living* are trademarks of Siemens AG. This is an independent community hardware documentation project and is not affiliated with, endorsed by, or supported by Siemens AG.
