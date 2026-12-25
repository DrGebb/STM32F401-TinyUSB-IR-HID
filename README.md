# IR Remote → USB HID Keyboard

[![License](https://img.shields.io/github/license/DrGebb/STM32F401-TinyUSB-IR-HID?style=flat-square)](LICENSE)

STM32 firmware for controlling a PC with an NEC infrared remote via USB HID. Remote commands are translated into keyboard key presses, media controls, or key sequences.

The project demonstrates low-level driver development, RTOS integration, and USB device stack implementation in a complete hardware-software project.

## What it does

- Decodes the **NEC IR protocol** (standard and extended addressing, repeat frames for held buttons).
- Presents itself to the PC as a **composite USB HID device** (keyboard + consumer control).
- Maps each remote button to an action through a **table-driven keymap**:
  - single keys and shortcuts (Enter, arrows, Alt+F4, Ctrl+W, Space)
  - media keys (volume up/down, mute, power)
  - timed **key sequences** (e.g. `F5 → wait → F → wait → Space`)
  - held buttons auto-repeat only where it makes sense (volume, arrows)

## Stack

| Layer | Details |
|---|---|
| Drivers | Register-level / LL (no HAL for the IR path) |
| IR capture | TIM3 channel 3 input capture on PB0, hardware input filter, falling-edge timing |
| RTOS | Keil RTX5 (CMSIS-RTOS2), custom TinyUSB OSAL on top of it |
| USB | TinyUSB device stack, HID keyboard and consumer-control interfaces |

## Toolchain & Environment

* **Environment:** VS Code + Keil Studio Pack
* **Toolchain:** Keil MDK v6 (Arm Compiler 6)
* **Build System:** CMSIS-Toolbox (`csolution` / `cbuild`)
* **Target MCU:** STM32F401RCT6 (LQFP64, 256 KB Flash, 64 KB RAM)

Footprint: ~18 KB code, ~1.4 KB RO data (including RTOS and USB stack).

## How it works

```
IR receiver ─► TIM3 input capture ISR ─► NEC state machine ─► thread flag
                                                                   │
       USB host ◄─ TinyUSB HID reports ◄─ action executor ◄─ keymap lookup
```

- **`ir_nec.c/h`** – interrupt-driven decoder. Measures the interval between falling edges, validates the frame (command/inverted-command check), recovers from noise by treating a bad edge as a possible new leader, and reports `NEW` / `REPEAT` events. No polling: the ISR wakes the task through a callback.
- **`remote_actions.c/h`** – the keymap and the action executor. Actions are arrays of steps (`KEY`, `CONSUMER`, `WAIT`), so adding a button is one table row, not new code. USB readiness is checked with timeouts, so nothing hangs if the host disconnects.
- **`rtos.c`** – tasks: USB stack task and the IR/HID task.
- **`usb_descriptors.c`, `tusb_config.h`** – composite HID descriptors and TinyUSB configuration.

## Adding a button

```c
static const Step_t s_mute[] = { CONSUMER(USAGE_MUTE) };
...
MAP(MUTE_BTN_BELOW, 0, s_mute),   // IR command, repeatable?, action
```

## Status

Working on hardware: all buttons, key sequences, media keys and hold-to-repeat verified on a PC.

---

## License

Copyright (c) 2026 DrGebb

The original code in this repository (NEC IR decoder, keymap / action engine, RTX5 tasks, custom TinyUSB OSAL, USB descriptors, build configuration, and documentation) is released under the **MIT License** — see [**LICENSE**](LICENSE).

### Third-party components

| **Component** | **Source** | **License** |
|---|---|---|
| TinyUSB device stack | Vendored in `f401USB/USB_STM32/src/` | MIT (Ha Thach, tinyusb.org) |
| CMSIS-Core | `ARM::CMSIS@6.2.0` | Apache-2.0 |
| Keil RTX5 RTOS | `ARM::CMSIS-RTX@5.9.0` | Apache-2.0 |
| STM32F4xx device headers & startup | `Keil::STM32F4xx_DFP@2.17.1` | Per-pack license (ST) |

Vendored TinyUSB sources retain their upstream MIT license headers. When redistributing, keep those headers intact; a copy of the upstream TinyUSB `LICENSE` file kept alongside the vendored tree is appreciated.

## License

Copyright (c) 2026 DrGebb

My original code in this repository (NEC IR decoder, keymap / action engine, RTX5 tasks, CMSIS-RTOS2 OSAL for TinyUSB, build configuration, and documentation) is released under the **MIT License**, see [**LICENSE**](LICENSE).

### Third-party components

Third-party files remain under the licenses stated in their headers and are not relicensed:

| Component | Source | License |
|---|---|---|
| TinyUSB device stack | Vendored in `f401USB/USB_STM32/` | MIT (Ha Thach and contributors) |
| `dwc2_type.h` | Shipped with TinyUSB | BSD-3-Clause (STMicroelectronics) |
| USB descriptors and `tusb_config.h` | Adapted from TinyUSB examples | MIT, original notices retained |
| RTX5 and device configuration files | `f401USB/RTE/` | See file headers (Apache-2.0 / STMicroelectronics) |

CMSIS Packs (`ARM::CMSIS`, `ARM::CMSIS-RTX`, `Keil::STM32F4xx_DFP`) are not included and are downloaded at build time under their own licenses.

### Toolchain notice

Built with Keil MDK v6 (CMSIS-Toolbox, Arm Compiler 6) under the MDK-Community (non-commercial) license. Commercial use of the Arm tools requires a paid license (MDK Essential / Professional), see [**Keil MDK**](https://www.keil.arm.com/keil-mdk).

No prebuilt firmware is distributed. This notice covers the build tools only and does not affect the license of the code in this repository.
