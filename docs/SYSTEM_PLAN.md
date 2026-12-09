# System plan: industrial sensor node + power fault black box

This file is the single source of truth shared by two projects:

| Project | Repo | Short name |
|---|---|---|
| STM32 FreeRTOS Industrial Sensor Node (Modbus RTU + Bootloader) | [stm32-modbus-sensor-node](https://github.com/kishanballal/stm32-modbus-sensor-node) | **Node** |
| Adaptive power fault black box | [stm_fault_detector](https://github.com/kishanballal/stm_fault_detector) | **Black box** |

Status: **draft, nothing built yet.** No hardware has been bought and a concepts-first learning
course is running before any build. Every value below marked *proposed* can still change, but
only by editing this file first.

Both projects wrote a first draft of this plan on 2026-12-09 and they are merged here. The
**biggest open decision is the board** (see [section 0](#0-open-decision-which-board)). Until it
is settled, the pin map and internal memory map below are written for the F401RE and are marked
as such.

## How to change this plan (short version)

Edit this file first, then write code. If you are a Claude session in either project, fetch the
latest `main` before editing, merge into what is there instead of overwriting it, and add a
change log line saying which project made the change. Details are in [the sync rule](#the-sync-rule).

## The sync rule

1. Before starting any milestone in either project, read this file.
2. If your work touches a shared item (pins, flash layout, Modbus registers, task priorities,
   shared headers, the fault record format), change this file **first**, in its own commit or PR,
   then write code against it.
3. Add a line to the [change log](#change-log) for every change.
4. A value in code that disagrees with this file is a bug in the code, not in the plan.

## 0. Open decision: which board

| Option | Pros | Cons |
|---|---|---|
| **Nucleo-G474RE** (recommended) | 5 fast 12-bit ADCs, **7 analog comparators + DACs** that can switch a pin or a timer break input in hardware, so a fault cuts power in microseconds even if FreeRTOS is busy. 512 KiB flash, 128 KiB SRAM, 170 MHz. Same family as the G431RB picked in the black box BOM, so the later KiCad PCB can use the same chip. | Fewer beginner tutorials than F401. Pin map and memory map below must be redone. About ₹1,000 more than a G431RB. |
| Nucleo-F401RE (node's original pick) | Very common, lots of tutorials, matches the node course so far. | **No analog comparators and no DAC**, so the microsecond overcurrent/overvoltage cutoff would need extra external comparator chips or would be limited to software speed (tens of µs or worse). |
| Nucleo-G431RB (black box's original pick) | Cheapest G4 with comparators. | Only 128 KiB flash and 32 KiB SRAM, tight once a bootloader, two image slots in internal flash and FreeRTOS are all in. Often out of stock. |

Recommendation: **Nucleo-G474RE for both projects.** When the person confirms, update sections
4 and 8 for the G474RE and add a change log line. Things that change on the G474RE: the ST-LINK
virtual COM port is **LPUART1** on PA2/PA3 (not USART2); internal flash is erased in 2 KiB pages
(dual bank) instead of 16/64/128 KiB sectors, so the bootloader layout gets simpler; comparator
input pins come from the G474 datasheet pin table and must not clash with the pins below.

## 1. Combined system goal

One product-style firmware image on one Nucleo board (G474RE proposed, see section 0):

- It reads a BME280 (temperature, pressure, humidity) and serves the readings as a
  **Modbus RTU slave over RS-485**.
- It acts as a **black box**: it watches its own supply, detects brown-outs, resets, watchdog
  trips and CPU faults, and records each event, with the context around it, into **W25Q SPI flash**
  so the record survives power loss.
- It **protects a downstream board**: it sits between a power supply and a target board (for
  example an ESP32 board, which is what started this project after two were damaged). It measures
  the target's voltage and current and **cuts the target's power through a MOSFET load switch
  within microseconds** on overvoltage, overcurrent or reversed polarity.
- It uses **adaptive thresholds**: it learns the target board's normal power signature (typical
  current, normal spikes at Wi-Fi transmit, and so on) and sets its trip limits from that, instead
  of only using fixed limits.
- A PC running Python **pymodbus** reads both sensor data and the fault log over the same bus.
- A **bootloader** can update the application from an image stored in the same W25Q flash, with
  CRC check and fallback.

Real-world analogue: an industrial transmitter or a drive's event log (Schneider, Honeywell and
Bosch products all keep a non-volatile fault history readable over the fieldbus).

## 2. How the black box fits

The black box is **a feature of the node**, not a second board. It is a set of modules that the
node firmware links in.

```
           +-------------------- STM32 (G474RE proposed) --------------------+
 BME280 --I2C--> sensor task --queue--> data model <-- Modbus task <--UART/RS-485--> PC (pymodbus)
                                            ^
 supply --ADC/PVD--> power monitor --+      |
 HardFault / IWDG / reset cause -----+--> fault logger task --mutex--> W25Q driver --SPI--> W25Q flash
                                                                          ^
                                                   bootloader (reads image slot) ----------+
```

The black box project adds a **protected output rail** for a target board. This part is mostly
hardware, with the firmware setting the limits:

```
 Supply + --[fuse]--[Q1 reverse-polarity P-FET]--[ACS712]--[INA219 shunt]--[Q2 cut-off P-FET]--> Target +
                                  |                                            ^
                              divider --> COMP (overvoltage)                   | gate driver
                    ACS712 out --> COMP (overcurrent) --> timer break / GPIO --+
 Supply - --------------------------------------------------------------------------------> Target -
```

- **Fast trip path, no software in the loop:** the G4's internal comparators compare the supply
  divider and the ACS712 output with DAC-set limits. Their output switches off Q2 directly, so a
  fault cuts power in a few microseconds even if FreeRTOS is busy. (This is the main reason for
  the G474RE in section 0.)
- **Logging path, slow and accurate:** the INA219 (I2C) gives precise voltage, current and power
  for the Modbus registers and the fault log. It is too slow to trip on (84 to 532 µs a reading).
  Fast transients come from ADC + DMA sampling of the same signals.
- **Reverse polarity:** Q1 is a P-FET wired as an "ideal diode", so a reversed input never
  reaches the target.
- **One ring buffer** in RAM holds the last few seconds of power samples **and** firmware events
  (HardFault, watchdog reset, brown-out). On any fault it is written to the fault log region in
  W25Q (section 5).
- The Nucleo is powered from USB, not from the protected rail, so the monitor survives the faults
  it records.

"Adaptive" (confirmed by the black box project): firmware learns the target board's normal power
signature from ADC + DMA samples (average current, normal peaks and how long they last), then
sets the comparator DAC limits and the logging thresholds from it, inside hard safety limits that
never move. Firmware sets the limits, hardware enforces them. The node draft's idea of sampling
faster when the supply drifts toward a threshold is kept as part of this: it helps capture the
moments before a brown-out without wasting CPU and flash wear.

Full parts list with prices and datasheet references: the black box project's BOM
(`hardware/BOM.md` in that project's files; copy it into this repo when hardware is bought).
Phase 1 is a breadboard build (5 to 20 V, up to 3 A). Phase 2 is a KiCad PCB with a TI LM74502H
protection controller and an INA240/INA181 current amplifier (5 to 24 V, up to 5 A).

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
| Protected rail: INA219 driver, ACS712 + ADC/DMA sampling, comparator/DAC trip, MOSFET load switch, reverse polarity | Black box | Uses the node's I2C driver |
| Adaptive threshold learning | Black box | Hard safety limits are fixed in code and listed here once chosen |
| Optional ESP32 MQTT bridge to a dashboard | Black box | Later. Reads the node over Modbus or UART; not needed for the core build |
| Reset-cause capture, HardFault handler context dump | Black box | |
| Fault record format and fault log ring buffer in W25Q | Black box | |
| Independent watchdog policy | Node | Black box logs IWDG resets |
| Linker script, memory map, bootloader | Node | Must leave the RAM area in section 8 untouched |
| MISRA-C (cppcheck) and Unity tests | Both | Same config, same CI job |

Code layout (proposed): black box code lives in this repo under `app/blackbox/` once building
starts, and `stm_fault_detector` holds its design notes, experiments and any PC-side analysis
tools. Revisit if the black box project prefers its own repo as a git submodule.

## 4. Pin map (proposed, F401RE version)

**Redo this table if the G474RE is chosen (section 0).** The protected-rail signals (target
voltage divider, ACS712 output, INA219 on the shared I2C1 bus, Q2 gate drive) still need pins.
On the G474RE the two analog inputs must go to comparator-capable pins.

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
update this table. (The black box BOM lists a W25Q128 or W25Q64 module. If a W25Q128 is bought,
keep this layout and treat 0x800000 to 0xFFFFFF as reserved.)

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
Final layout is owned by the black box project. It will also need the target rail's current
(mA) and which trip fired (overvoltage, overcurrent, reverse polarity, firmware), so expect it to
grow to 64 bytes. A fault also saves a snapshot of the RAM ring buffer (the last few seconds of
samples) right after the record.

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
| 15 | Target rail voltage (INA219) | mV | Black box |
| 16 | Target rail current (INA219) | mA, signed | Black box |
| 17 | Target rail power | mW | Black box |
| 18 | Load switch state | 0 off, 1 on, 2 tripped | Black box |
| 19 | Trip counter since last clear | | Black box |
| 20-35 | Fault record window (one record, 16 registers) | | Black box |
| 40 | Learned normal current | mA | Black box |
| 41 | Active overcurrent limit | mA | Black box |
| 42 | Active overvoltage limit | mV | Black box |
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
| 13 | Load switch command (1 on / re-arm after trip, 0 off) | Black box |
| 14 | Threshold mode (0 fixed, 1 learning, 2 adaptive) | Black box |
| 15 | Fixed overcurrent limit (mA), used in mode 0 | Black box |
| 16 | Fixed overvoltage limit (mV), used in mode 0 | Black box |

## 7. FreeRTOS tasks (proposed)

Rate-monotonic style: shorter period or tighter deadline gets higher priority (same idea as the
RM scheduler in the RTOS simulator project).

| Task | Priority | Trigger | Owner |
|---|---|---|---|
| Power monitor | Highest app priority | PVD interrupt, ADC DMA half/full-buffer, comparator trip interrupt | Black box |
| Threshold learner | Low | Periodic, reads statistics from the power monitor | Black box |
| Modbus | High | UART idle-line / 3.5-char timeout notification | Node |
| Sensor | Medium | Periodic (1 s default) | Node |
| Fault logger | Medium-low | Queue from power monitor and fault hooks | Black box |
| Data logger | Low | Queue from sensor task | Node |
| Watchdog | Lowest app priority | Periodic, kicks IWDG only if all tasks checked in | Node |

The W25Q driver is protected by one mutex (priority inheritance on). The fault logger has priority
over the data logger for flash access.

The power trip itself does not depend on any task: it is done by comparator hardware. The power
monitor task only records what happened and updates the switch state.

## 8. Internal memory map (proposed, F401RE version)

**Redo this table if the G474RE is chosen (section 0).** The regions and owners stay the same,
only addresses and sizes change (G474RE: 512 KiB flash in 2 KiB pages, 128 KiB SRAM).

STM32F401RE: 512 KiB flash, 96 KiB SRAM.

| Region | Address | Size | Use |
|---|---|---|---|
| Bootloader | 0x0800_0000 | 32 KiB (sectors 0-1) | Node |
| Boot metadata | 0x0800_8000 | 16 KiB (sector 2) | Node |
| Fault scratch (internal flash) | 0x0800_C000 | 16 KiB (sector 3) | Black box: last-gasp record if SPI write cannot finish |
| Application | 0x0801_0000 | 448 KiB (sectors 4-7) | Node |
| RAM, no-init section | top 256 bytes of SRAM | 256 B | Black box: crash context kept across reset |

## 9. Build order (proposed)

Each step works and is tested before the next starts. Hardware is bought in the same order.

1. **Register-level drivers:** GPIO, UART with DMA + IRQ, I2C, SPI. Blink, printf over the
   ST-LINK serial port, logic analyser checks.
2. **FreeRTOS + BME280 + W25Q:** sensor task, W25Q driver, sensor data log.
3. **Modbus RTU slave** over RS-485 (MAX485), tested from a PC with pymodbus.
4. **Power sensing + fault log:** INA219, ACS712 with ADC + DMA, ring buffer, HardFault and
   reset-cause capture, fault records in W25Q, fault registers over Modbus.
5. **MOSFET cutoff:** reverse-polarity FET, load switch, comparator + DAC trip, tested with dummy
   power resistors before any real board.
6. **Bootloader + CI:** custom linker script, bootloader with CRC and fallback, independent
   watchdog, cppcheck MISRA, Unity tests, GitHub Actions.
7. **Adaptive thresholds**, then the optional ESP32 MQTT dashboard, then the **KiCad PCB**.

## 10. Open questions

- **Which board?** G474RE recommended (section 0). Waiting for the person's decision.
- Which W25Q part and size will be bought? (BOM lists W25Q128 or W25Q64.)
- Separate repo with submodule, or black box code inside this repo? (Proposed: inside this repo
  under `app/blackbox/`, with `stm_fault_detector` holding design notes and hardware files.)
- Does the black box need its own timestamp source (RTC with backup battery) or is uptime enough?
- Hard safety limits that adaptive mode can never exceed (for Phase 1: 20 V and 3 A at most,
  because of the INA219 and bench supply ratings).

## Change log

| Date | Project | Change |
|---|---|---|
| 2026-12-09 | Node | First draft. Both repos empty at the time; all values proposed. |
| 2026-12-09 | Black box | Merged the black box plan in: board decision (G474RE recommended), protected rail with MOSFET cutoff and comparator trip, confirmed meaning of "adaptive", power registers in the Modbus map, build order. F401RE pin and memory maps kept and marked for redo. |
