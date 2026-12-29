# RMY25223-YK206V2-Z-H11 Reverse Engineering Notes (`MS32C001`)

Hardware reverse-engineering documentation for the **`RMY25223-YK206V2-Z-H11`** display/controller PCB, powered by a Puya Semiconductor **`MS32C001`** series 32-bit ARM Cortex-M0+ microcontroller in a **QFN16** package.

> **Status:** Work in Progress — Hardware mapping mostly verified via visual trace inspection and multimeter continuity testing; software probing and display matrix mapping pending.
> **Note on Accuracy:** Several parameters in the vendor documentation contain minor revisions or typographical discrepancies. All items marked as *pending* or *unconfirmed* have not yet been verified electrically or via firmware.

---

## Table of Contents

1. [Hardware Overview](https://www.google.com/search?q=%231-hardware-overview)
2. [Documentation Discrepancies](https://www.google.com/search?q=%232-documentation-discrepancies)
3. [MCU Pinout (`QFN16 W1`)](https://www.google.com/search?q=%233-mcu-pinout-qfn16-w1)
4. [PCB-to-MCU Mapping](https://www.google.com/search?q=%234-pcb-to-mcu-mapping)
5. [Display Interface](https://www.google.com/search?q=%235-display-interface)
6. [Memory Map](https://www.google.com/search?q=%236-memory-map)
7. [Peripheral Base Addresses](https://www.google.com/search?q=%237-peripheral-base-addresses)
8. [Clock, Reset, SWD & Option Bytes](https://www.google.com/search?q=%238-clock-reset-swd--option-bytes)
9. [Electrical & Power Characteristics](https://www.google.com/search?q=%239-electrical--power-characteristics)
10. [Open Items & Next Steps](https://www.google.com/search?q=%2310-open-items--next-steps)
11. [References](https://www.google.com/search?q=%2311-references)

---

## 1. Hardware Overview

| Item | Details |
| --- | --- |
| **PCB Marking** | `RMY25223-YK206V2-Z-H11`

 |
| **MCU Marking (PCB)** | `MS32C001CW145J6PS1C` (QFN16, 4×4 pins) |
| **MCU Reference Package** | `MS32C001W14U6-C` (`QFN16 W1` pinout in datasheet)

 |
| **Core** | 32-bit ARM® Cortex®-M0+, up to 24 MHz

 |
| **Main Flash** | 18 KB (`0x0800 0000` – `0x0800 47FF`), 128 B page, 4 KB sector

 |
| **SRAM** | 1.5 KB (`0x2000 0000` – `0x2000 05FF`)

 |
| **Supply Voltage (`VCC`)** | 1.7 V – 5.5 V (Absolute max: 6.25 V)

 |
| **Programming Pads** | 4 exposed pads labeled `G`, `V`, `D`, `C` (`GND`, `VCC`, `SWDIO`, `SWCLK`)

 |
| **Display** | 8 through-hole solder pads driving a custom multi-segment LED display

 |
| **Additional Pads** | `TTX`, `TX`, `B1-`, `B1+`, `B-`, `B+`, `TB+`, `TB-`, `5V`

 |

---

## 2. Documentation Discrepancies

When working with the vendor documentation, note the following discrepancies:

* **Flash / SRAM Size:** The *MS32C001 Reference Manual v0.2* reflects an earlier base variant (listing 8 KB Flash and 3 KB SRAM in its memory map). The newer *MS32C001-C Datasheet v0.8* (2025) specifies **18 KB Flash** and **1.5 KB SRAM** (`0x2000 0000` – `0x2000 05FF`). The datasheet v0.8 is treated as the primary reference for linker scripts.


* **Peripheral End Addresses:** In the datasheet Table 4-2, the end addresses for `TIM14` (`0x4000 0050`) and `IWDG` (`0x4000 0010`) contain typographical errors. Their base addresses (`0x4000 2000` and `0x4000 3000`) are valid.


* **LPTIM Base Address:** Table 4-2 lists `LPTIM` at `0x4000 7C00` (1 KB block), which should be used instead of any summary table typo referencing `0x4000 7000` (`PWR`).


* **Package Marking (`W1` vs. `F1`):** Always reference the **`QFN16 W1`** column in datasheet Table 3-2 and Figure 3-2 (`Top view`). The **`QFN20 F1`** column applies to a different 5×4-pin package.



---

## 3. MCU Pinout (`QFN16 W1`)

Top-view orientation per *MS32C001-C Datasheet* Figure 3-2 (`MS32C001W14U6-C`):

```text
                   16     15     14     13
                   PA1    VCC    PB0    PB1
                ┌────────────────────────────┐
      1   PA3   │ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  │   PB2   12
      2   PA4   │ │  (Pin 1 chamfer)      │  │   PB3   11
      3   PA2   │ │         QFN16         │  │   PB5   10
      4   PB6   │ │    (Center pad: VSS)  │  │   PC1    9
                │ └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘  │
                └────────────────────────────┘
                   PA5    PA6    PA7    PC0
                    5      6      7      8

```

### Pin Definitions & Alternate Functions

| QFN16 Pin | Name (After Reset) | Type | Key Alternate Functions (`AF`) | Additional Functions |
| --- | --- | --- | --- | --- |
| **1** | `PA3` | I/O | `TIM1_CH2` (AF2) | `ADC_IN1` |
| **2** | `PA4` | I/O | `TIM1_CH3` (AF2), `TIM14_CH1` (AF5) | `ADC_IN2` |
| **3** | `PA2` (`SWCLK`) | I/O | `SWCLK` (AF0), `TIM1_CH4` (AF2) | Default SWCLK (internal pull-down) |
| **4** | `PB6` (`SWDIO`) | I/O | `SWDIO` (AF0) | `ADC_IN6`, default SWDIO (internal pull-up) |
| **5** | `PA5` | I/O | `TIM1_CH1` (AF2), `TIM14_CH1` (AF5) | — |
| **6** | `PA6` | I/O | `EVENTOUT` (AF7) | `ADC_IN3`, external clock input |
| **7** | `PA7` | I/O | `TIM1_CH4` (AF2), `MCO` (AF4) | `ADC_IN4` |
| **8** | `PC0` (`NRST`) | I/O | `SWDIO` (AF0), `TIM1_CH1N` (AF2), `EVENTOUT` (AF7) | `NRST`, `ADC_IN5` |
| **9** | `PC1` | I/O | — | `OSCIN` |
| **10** | `PB5` | I/O | `TIM1_CH3` (AF2), `TIM14_CH1` (AF5) | — |
| **11** | `PB3` | I/O | `TIM1_ETR` (AF2) | — |
| **12** | `PB2` | I/O | `TIM1_CH1N` (AF2), `TIM1_CH3` (AF3) | — |
| **13** | `PB1` | I/O | `TIM1_CH2N` (AF2), `TIM1_CH4` (AF3), `MCO` (AF4) | `ADC_IN0` |
| **14** | `PB0` | I/O | `TIM1_CH2` (AF2), `TIM1_CH3N` (AF3) | `ADC_IN7` |
| **15** | `VCC` | S | — | Digital power supply |
| **16** | `PA1` | I/O | `TIM1_CH2` (AF2) | — |
| **EP** | `VSS` | S | — | Ground (exposed center pad underneath package)

 |

*Reset state:* Unless otherwise specified (such as active SWD/NRST pins), all I/O ports are configured as **analog inputs** before and after reset.

---

## 4. PCB-to-MCU Mapping

Results from visual trace inspection and multimeter continuity testing on the `RMY25223-YK206V2-Z-H11` board:

| PCB Pad / Label | MCU Pin # | MCU Port | Verification Method | Status / Notes |
| --- | --- | --- | --- | --- |
| **`C`** (`SWCLK`) | **3** | `PA2` (`SWC`) | Trace + continuity | Confirmed |
| **`D`** (`SWDIO`) | **4** | `PB6` (`SWD`) | Trace + continuity | Confirmed |
| **`G`** (`GND`) | **EP** | `VSS` | No continuity to outer pins | Confirmed (underside exposed pad) |
| **`V`** (`VCC`) | **15** | `VCC` | Continuity to `1R0` resistor | Likely (pins 13–16 are conformal-coated; no continuity to pin 2) |
| **`TTX`** | **1** | `PA3` | Continuity via series resistor | Confirmed |
| **Display Pad 1** *(leftmost)* | *TBD* | *TBD* | — | **Unmapped** — candidate pins: `PB1` (13), `PB0` (14), `PA1` (16), or `PC0` (8) |
| **Display Pad 2** | **5** | `PA5` | Visual trace inspection | Mapped |
| **Display Pad 3** | **6** | `PA6` | Visual trace inspection | Mapped |
| **Display Pad 4** | **7** | `PA7` | Visual trace inspection | Mapped |
| **Display Pad 5** | **9** | `PC1` | Visual trace inspection | Mapped (skips pin 8 / `NRST`) |
| **Display Pad 6** | **10** | `PB5` | Visual trace inspection | Mapped |
| **Display Pad 7** | **11** | `PB3` | Visual trace inspection | Mapped |
| **Display Pad 8** *(rightmost)* | **12** | `PB2` | Visual trace inspection | Mapped

 |

*Note on coated region:* Pins **13, 14, 15, and 16** on the inspected PCB are covered by protective resin/coating, with an `1R0` (1 Ω) resistor and capacitor positioned directly above them. Continuity between pad `V` and the `1R0` resistor was verified.

---

## 5. Display Interface

* The display connects to the PCB via **8 through-hole solder pads** located directly above the `RMY25223-YK206V2-Z-H11` silkscreen (to the left of the separate `TX`, `B1-`, `B1+` pads).


* It features two 2-digit numeric readouts, two segmented color arcs, a droplet/indicator icon, a battery/charging icon, and auxiliary status dots/chevrons.


* **Driving topology:** Driven with 8 pins, strongly indicating a **Charlieplexing matrix**, which supports up to:

$$n \times (n - 1) = 8 \times 7 = 56 \text{ individually addressable LEDs}$$


* **Individual pin-to-LED matrix mapping:** Not yet captured (planned via firmware sweep once SWD flashing is set up).

---

## 6. Memory Map

Per *MS32C001-C Datasheet* Figure 4-1 and Table 4-1:

| Type | Address Range | Size | Area / Description |
| --- | --- | --- | --- |
| **Code** | `0x0000 0000` – `0x0000 47FF` | 18 KB | Boot alias: Main Flash or SRAM |
| **Code** | `0x0800 0000` – `0x0800 47FF` | 18 KB | Main Flash memory |
| **Code** | `0x1FFF 0000` – `0x1FFF 007F` | 128 B | Unique ID (`UID`) |
| **Code** | `0x1FFF 0080` – `0x1FFF 00FF` | 128 B | Option bytes |
| **Code** | `0x1FFF 0100` – `0x1FFF 017F` | 128 B | Factory configuration bytes (user-accessible HSI trim & Flash timing) |
| **Code** | `0x1FFF 0180` – `0x1FFF 01FF` | 128 B | Factory configuration bytes (HSI trim & power-on read verification) |
| **Code** | `0x1FFF 0280` – `0x1FFF 02FF` | 128 B | User OTP memory |
| **SRAM** | `0x2000 0000` – `0x2000 05FF` | 1.5 KB | Internal SRAM |

(Reading/writing reserved regions returns `0` and generates a response error.)

---

## 7. Peripheral Base Addresses

Per *MS32C001-C Datasheet* Table 4-2:

| Bus | Peripheral | Base Address | Block Size |
| --- | --- | --- | --- |
| **Core** | ARM Cortex-M0+ Internal (`NVIC`/`SysTick`/`SCB`) | `0xE000 0000` | — |
| **IOPORT** | `GPIOA` | `0x5000 0000` | 1 KB |
| **IOPORT** | `GPIOB` | `0x5000 0400` | 1 KB |
| **IOPORT** | `GPIOC` | `0x5000 0800` | 1 KB |
| **AHB** | `Flash` interface | `0x4002 2000` | 1 KB |
| **AHB** | `EXTI` | `0x4002 1800` | 1 KB |
| **AHB** | `RCC` | `0x4002 1000` | 1 KB |
| **APB** | `DBG` | `0x4001 5800` | 1 KB |
| **APB** | `TIM1` | `0x4001 2C00` | 1 KB |
| **APB** | `ADC` | `0x4001 2400` | 1 KB |
| **APB** | `SYSCFG` | `0x4001 0000` | 1 KB |
| **APB** | `LPTIM` | `0x4000 7C00` | 1 KB |
| **APB** | `PWR` | `0x4000 7000` | 1 KB |
| **APB** | `IWDG` | `0x4000 3000` | 1 KB |
| **APB** | `TIM14` | `0x4000 2000` | 1 KB |

---

## 8. Clock, Reset, SWD & Option Bytes

* **Default Clock:** Internal **24 MHz HSI** RC oscillator (software prescalers `/1` to `/128`).
* **Low-Speed Clocks:** Internal **LSI** (32.768 kHz RC) and external **LSE** (`PC1-OSCIN`, `PB7-OSCOUT` on 20-pin packages).
* **Factory Trim Addresses:** `HSI 24 MHz` at `0x1FFF 0100`; `LSI 32.768 kHz` at `0x1FFF 0144`.
* **SWD & NRST Remapping (`FLASH_OPTR` at `0x1FFF 0080`):**
* `NRST_MODE=0, SWD_MODE=x`: `PC0` = `NRST`, `PB6` = `SWDIO`, `PA2` = `SWCLK` *(default)*
* `NRST_MODE=1, SWD_MODE=0`: `PC0` = `GPIO`, `PB6` = `SWDIO`, `PA2` = `SWCLK`
* `NRST_MODE=1, SWD_MODE=1`: `PC0` = `SWDIO`, `PB6` = `GPIO`, `PA2` = `SWCLK`




* **Flash / Option Byte Unlock Keys:**
* `FLASH_KEYR`: `0x4567 0123`, `0xCDEF 89AB`
* `FLASH_OPTKEYR`: `0x0819 2A3B`, `0x4C5D 6E7F`



---

## 9. Electrical & Power Characteristics

### Operating Current (Typical)

| Mode | Clock | Conditions | Typical Current |
| --- | --- | --- | --- |
| **Run** | HSI 24 MHz | While(1) from Flash, peripheral clocks ON / OFF | 1.10 mA / 0.90 mA |
| **Run** | LSI 32.768 kHz | Flash sleep DISABLE / ENABLE | 160 µA / 108 µA |
| **Sleep** | HSI 24 MHz | Peripheral clocks ON / OFF, Flash sleep DISABLE | 0.80 mA / 0.50 mA |
| **Sleep** | LSI 32.768 kHz | Flash sleep ENABLE, peripheral clocks ON / OFF | 85.3 µA / 84.8 µA |
| **Stop (MR)** | — | `VCC` = 1.7–5.5 V | 75.3 µA |
| **Stop (LPR)** | LSI ON | `VCC` = 1.7–5.5 V, `IWDG` / `LPTIM` active | 1.70 µA |
| **Stop (LPR)** | LSI OFF | `VCC` = 1.7–5.5 V, no peripheral clocks | 1.50 µA

 |

### Low-Power Wakeup Time (Typical)

* **Sleep wakeup:** `0.6 µs`
* **Stop wakeup (MR → Flash, 24 MHz HSI):** `6.4 µs`
* **Stop wakeup (LPR → Flash, 24 MHz HSI):** `10.6 µs`



### IWDG Timeout Range (LSI Clock)

| Prescaler | `PR[2:0]` | Min Overflow (ms) | Max Overflow (ms) |
| --- | --- | --- | --- |
| `/4` | `0` | 0.122 | 499.712 |
| `/8` | `1` | 0.244 | 999.424 |
| `/16` | `2` | 0.488 | 1998.848 |
| `/32` | `3` | 0.976 | 3997.696 |
| `/64` | `4` | 1.952 | 7995.392 |
| `/128` | `5` | 3.904 | 15990.784 |
| `/256` | `6` or `7` | 7.808 | 31981.568

 |

---

## 10. Open Items & Next Steps

* [ ] **Connect SWD via ESP32:** Wire `G` (`GND`), `V` (`3.3V`), `D` (`SWDIO` / `PA2`-paired `PB6`), and `C` (`SWCLK` / `PA2`) using an ESP32-based SWD bridge/bit-banger.
* [ ] **Check Flash Readout Protection (RDP) / Option Bytes:** Verify whether the chip is locked before attempting readout or full-chip erase.
* [ ] **Identify Display Pad 1:** Run a GPIO toggle test across candidate pins (`PB1`, `PB0`, `PA1`, and `PC0`) against `K2`–`K8` to resolve the final unmapped display pin without scraping conformal coating.
* [ ] **Document Charlieplexing Matrix:** Sweep all $8 \times 7$ anode/cathode pairs and map each lit segment, digit, arc bar, and icon.
* [ ] **Trace Auxiliary Pads:** Document functions of `TTX`, `TX`, `B1-`, `B1+`, `TB+`, `TB-`, and secondary ICs on the PCB.
* [ ] **Add GPIO Register Map:** Extract `MODER`, `OTYPER`, `PUPDR`, `ODR`, `BSRR`, and `AFRL` definitions from the full Reference Manual.

---

## 11. References

1. Puya Semiconductor, *MS32C001-C Datasheet v0.8* (2025) — Pin definitions (`QFN16 W1`), memory map, peripheral base addresses, electrical & low-power characteristics.
2. Puya Semiconductor, *MS32C001 Reference Manual v0.2* — Clock tree, reset/BOR, Flash/Option byte unlock sequences, initial architecture overview.
3. Physical inspection, high-resolution photography, and continuity measurements of PCB `RMY25223-YK206V2-Z-H11`.
