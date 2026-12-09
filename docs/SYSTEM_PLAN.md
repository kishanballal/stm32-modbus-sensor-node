# System plan: industrial sensor node + power fault black box

This file is the single source of truth shared by two projects:

| Project | Repo | Short name |
|---|---|---|
| STM32 FreeRTOS Industrial Sensor Node (Modbus RTU + Bootloader) | [stm32-modbus-sensor-node](https://github.com/kishanballal/stm32-modbus-sensor-node) | **Node** |
| Adaptive power fault black box | [stm_fault_detector](https://github.com/kishanballal/stm_fault_detector) | **Black box** |

Status: **draft, nothing built yet.** No hardware has been bought and a concepts-first learning
course is running before any build. Every value below marked *proposed* can still change, but
only by editing this file first.

## The sync rule

1. Before starting any milestone in either project, read this file.
2. If your work touches a shared item (pins, flash layout, Modbus registers, task priorities,
   shared headers, the fault record format), change this file **first**, in its own commit or PR,
   then write code against it.
3. Add a line to the [change log](#change-log) for every change.
4. A value in code that disagrees with this file is a bug in the code, not in the plan.

## 1. Combined system goal

One product-style firmware image on one Nucleo-F401RE:

- It reads a BME280 (temperature, pressure, humidity) and serves the readings as a
  **Modbus RTU slave over RS-485**.
- It acts as a **black box**: it watches its own supply, detects brown-outs, resets, watchdog
  trips and CPU faults, and records each event, with the context around it, into **W25Q SPI flash**
  so the record survives power loss.
- A PC running Python **pymodbus** reads both sensor data and the fault log over the same bus.
- A **bootloader** can update the application from an image stored in the same W25Q flash, with
  CRC check and fallback.

Real-world analogue: an industrial transmitter or a drive's event log (Schneider, Honeywell and
Bosch products all keep a non-volatile fault history readable over the fieldbus).

## 2. How the black box fits

The black box is **a feature of the node**, not a second board. It is a set of modules that the
node firmware links in.

```
           +-------------------- STM32F401RE (FreeRTOS) ---------------------+
 BME280 --I2C--> sensor task --queue--> data model <-- Modbus task <--UART/RS-485--> PC (pymodbus)
                                            ^
 supply --ADC/PVD--> power monitor --+      |
 HardFault / IWDG / reset cause -----+--> fault logger task --mutex--> W25Q driver --SPI--> W25Q flash
                                                                          ^
                                                   bootloader (reads image slot) ----------+
```

"Adaptive" (proposed meaning, confirm in the black box project): the monitor samples the supply
slowly when it is healthy and faster when it drifts toward the threshold, so it can capture the
moments before a brown-out without wasting CPU and flash wear in normal running.

If the black box project decides on something different (a separate MCU, a different sensor,
a different storage), it must update this section first.

## 3. Ownership

| Area | Owner | Notes |
|---|---|---|
| Toolchain, build system, CI, repo layout | Node | Black box modules build inside the node's build |
| GPIO, UART (DMA + IRQ), I2C, SPI register-level drivers | Node | Black box uses them, does not fork them |
| BME280 driver, sensor task | Node | |
| W25Q low-level driver (read, program, erase, JEDEC ID) | Node | |
| Flash partition map (section 5) | Shared | Change here first |
| Modbus RTU slave, register map (section 6) | Node | Black box owns the content of the fault register block |
| FreeRTOS task and priority design (section 7) | Node | Black box tasks are listed there |
| Supply monitoring (ADC, PVD), brown-out detection, adaptive sampling | Black box | |
| Reset-cause capture, HardFault handler context dump | Black box | |
| Fault record format and fault log ring buffer in W25Q | Black box | |
| Independent watchdog policy | Node | Black box logs IWDG resets |
| Linker script, memory map, bootloader | Node | Must leave the RAM area in section 8 untouched |
| MISRA-C (cppcheck) and Unity tests | Both | Same config, same CI job |

Code layout (proposed): black box code lives in this repo under `app/blackbox/` once building
starts, and `stm_fault_detector` holds its design notes, experiments and any PC-side analysis
tools. Revisit if the black box project prefers its own repo as a git submodule.

## 4. Pin map (proposed)

Board: Nucleo-F401RE. Note that **PA5 is the on-board LED LD2**, so SPI1 on PA5/PA6/PA7 is avoided.

| Function | Peripheral | Pin | Nucleo header | Owner |
|---|---|---|---|---|
| Debug console / printf | USART2 TX / RX | PA2 / PA3 | ST-LINK virtual COM port | Node |
| RS-485 (MAX485) TX / RX | USART1 TX / RX | PA9 / PA10 | D8 / D2 | Node |
| RS-485 driver enable (DE + /RE tied) | GPIO out | PA8 | D7 | Node |
| BME280 SCL / SDA | I2C1 | PB8 / PB9 | D15 / D14 | Node |
| W25Q SCK / MISO / MOSI | SPI2 | PB13 / PB14 / PB15 | Morpho CN10 | Node |
| W25Q chip select | GPIO out | PB12 | Morpho CN10 | Node |
| Status LED | GPIO out | PA5 | LD2 | Node |
| User button | GPIO in / EXTI | PC13 | B1 | Node |
| Supply voltage sense (divider) | ADC1_IN0 | PA0 | A0 | Black box |
| Brown-out early warning | PVD (internal, EXTI line 16) | none | none | Black box |
| Spare debug toggle for logic analyser | GPIO out | PB0 | A3 | Both |

## 5. W25Q flash layout (proposed)

Assumes a **W25Q64 (8 MiB, 4 KiB sectors, 64 KiB blocks)**. If a different part is bought,
update this table.

| Start | End | Size | Region | Owner |
|---|---|---|---|---|
| 0x000000 | 0x001FFF | 8 KiB | Config, two copies (A/B, 4 KiB each, with CRC and sequence number) | Node |
| 0x002000 | 0x00FFFF | 56 KiB | Reserved | none |
| 0x010000 | 0x08FFFF | 512 KiB | Firmware update image slot (header + image + CRC32) | Node (bootloader) |
| 0x090000 | 0x0FFFFF | 448 KiB | Reserved for a second image slot | none |
| 0x100000 | 0x1FFFFF | 1 MiB | Fault / power event log (ring buffer of fixed-size records) | Black box |
| 0x200000 | 0x5FFFFF | 4 MiB | Sensor data log (ring buffer) | Node |
| 0x600000 | 0x7FFFFF | 2 MiB | Reserved | none |

Fault record (placeholder, 32 bytes so 128 fit in one 4 KiB sector):
`magic(2) | seq(4) | uptime_ms(4) | event_code(2) | reset_cause(1) | vdd_mv(2) | pc(4) | lr(4) | cfsr(4) | extra(3) | crc16(2)`.
Final layout is owned by the black box project.

## 6. Modbus register map (placeholders)

Slave address 1 by default, 19200 baud, 8E1 (Modbus RTU default parity). All values are 16-bit
registers. Addresses are zero-based protocol addresses.

**Input registers (function 04, read-only)**

| Address | Name | Unit / scale | Owner |
|---|---|---|---|
| 0 | Temperature | 0.01 degC, signed | Node |
| 1 | Humidity | 0.01 %RH | Node |
| 2-3 | Pressure | Pa, 32-bit, high word first | Node |
| 4 | Sensor status bits | | Node |
| 10 | Supply voltage | mV | Black box |
| 11 | Last reset cause | enum | Black box |
| 12 | Fault log record count | | Black box |
| 13-14 | Fault log newest sequence number | 32-bit | Black box |
| 20-35 | Fault record window (one record, 16 registers) | | Black box |
| 100-101 | Uptime | s, 32-bit | Node |
| 102 | Firmware version | major.minor in hi/lo byte | Node |

**Holding registers (functions 03 / 06 / 16)**

| Address | Name | Owner |
|---|---|---|
| 0 | Modbus slave address | Node |
| 1 | Baud rate code | Node |
| 2 | Sensor sample period (ms) | Node |
| 10 | Fault record index to load into window 20-35 | Black box |
| 11 | Brown-out warning threshold (mV) | Black box |
| 12 | Clear fault log (write 0xA5A5) | Black box |

## 7. FreeRTOS tasks (proposed)

Rate-monotonic style: shorter period or tighter deadline gets higher priority (same idea as the
RM scheduler in the RTOS simulator project).

| Task | Priority | Trigger | Owner |
|---|---|---|---|
| Power monitor | Highest app priority | PVD interrupt + adaptive ADC timer | Black box |
| Modbus | High | UART idle-line / 3.5-char timeout notification | Node |
| Sensor | Medium | Periodic (1 s default) | Node |
| Fault logger | Medium-low | Queue from power monitor and fault hooks | Black box |
| Data logger | Low | Queue from sensor task | Node |
| Watchdog | Lowest app priority | Periodic, kicks IWDG only if all tasks checked in | Node |

The W25Q driver is protected by one mutex (priority inheritance on). The fault logger has priority
over the data logger for flash access.

## 8. Internal memory map (proposed)

STM32F401RE: 512 KiB flash, 96 KiB SRAM.

| Region | Address | Size | Use |
|---|---|---|---|
| Bootloader | 0x0800_0000 | 32 KiB (sectors 0-1) | Node |
| Boot metadata | 0x0800_8000 | 16 KiB (sector 2) | Node |
| Fault scratch (internal flash) | 0x0800_C000 | 16 KiB (sector 3) | Black box: last-gasp record if SPI write cannot finish |
| Application | 0x0801_0000 | 448 KiB (sectors 4-7) | Node |
| RAM, no-init section | top 256 bytes of SRAM | 256 B | Black box: crash context kept across reset |

## 9. Open questions

- What exactly does "adaptive" mean in the black box project? (Section 2 holds a guess.)
- Which W25Q part and size will be bought?
- Separate repo with submodule, or black box code inside this repo?
- Does the black box need its own timestamp source (RTC with backup battery) or is uptime enough?

## Change log

| Date | Project | Change |
|---|---|---|
| 2026-12-09 | Node | First draft. Both repos empty at the time; all values proposed. |
