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
**biggest open decision is the board** (see [section 0](#0-open-decision-which-board)). The two
projects are **built separately and merged at the end**; the rules for that are in
[section 11](#11-build-separately-merge-later-the-contract).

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

Recommendation: **Nucleo-G474RE for both projects.** The G474RE pin map and memory map are
already written in section 11; when the person confirms, mark them final and add a change log line. Things that change on the G474RE: the ST-LINK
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

Code layout (decided 2026-12-09): the two projects are **built separately in their own repos**
and merged at the end, following the contract in [section 11](#11-build-separately-merge-later-the-contract).
The node's code lives here. The black box's code lives in `stm_fault_detector` and moves into
this repo under `app/blackbox/` at merge time.

## 4. Pin map (proposed, F401RE version)

**The G474RE pin map is in [section 11.6](#116-pins-and-peripherals-g474re). Use that one if the G474RE is chosen.** The protected-rail signals (target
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

Fault record: the first 32-byte placeholder (`magic | seq | uptime_ms | event_code | reset_cause |
vdd_mv | pc | lr | cfsr | extra | crc16`) has grown to the 64-byte `fault_record_t` in
[section 11.2](#112-fault-record-and-ring-buffer-format), because it also needs the target rail's
current and which trip fired. The 1 MiB fault log region is split into 32 slots of 32 KiB, one
slot per fault (record + ring buffer snapshot), see section 11.3.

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
| 20-51 | Fault record window (one 64-byte `fault_record_t`, 32 registers) | | Black box |
| 60 | Learned normal current | mA | Black box |
| 61 | Active overcurrent limit | mA | Black box |
| 62 | Active overvoltage limit | mV | Black box |
| 100-101 | Uptime | s, 32-bit | Node |
| 102 | Firmware version | major.minor in hi/lo byte | Node |

**Holding registers (functions 03 / 06 / 16)**

| Address | Name | Owner |
|---|---|---|
| 0 | Modbus slave address | Node |
| 1 | Baud rate code | Node |
| 2 | Sensor sample period (ms) | Node |
| 10 | Fault record index to load into window 20-51 | Black box |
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

**The G474RE memory map is in [section 11.4](#114-internal-memory-map-g474re). Use that one if the G474RE is chosen.** The regions and owners stay the same,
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
- ~~Separate repo or inside this repo?~~ Decided: separate repos now, merged at the end (section 11).
- Does the black box need its own timestamp source (RTC with backup battery) or is uptime enough?
- Hard safety limits that adaptive mode can never exceed (for Phase 1: 20 V and 3 A at most,
  because of the INA219 and bench supply ratings).

## 11. Build separately, merge later (the contract)

Decided by the person on 2026-12-09: **agree on one final idea first (this file), then build the
node and the black box separately in their own repos, and merge them into one firmware at the
end.** This section is the contract that makes that merge easy. Both projects follow it from the
first line of code. If one side needs something different, it changes this section first (the
sync rule still applies) and the other side adapts.

Plain-language idea: two people building two halves of a car in two garages agree beforehand on
where the bolts go, which wires plug into which socket and who uses which part of the boot. Then
the halves bolt together at the end without cutting anything.

### 11.1 Same board for both

Both repos target the **Nucleo-G474RE** (recommended, still the person's decision, see section 0).
Until the person confirms, nobody writes board-specific code beyond blinking an LED. If the
F401RE is chosen instead, use the F401RE tables in sections 4 and 8, and the black box drops
the comparator trip (software trip only) until an external comparator is added.

Both repos use the same toolchain and settings so code moves across without edits:
arm-none-eabi-gcc, CMake, C11, `-mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard`, the same
FreeRTOS kernel version (the node picks it and writes it here), the same cppcheck MISRA config
and the same Unity version.

### 11.2 Fault record and ring buffer format

Owner: black box. The node only stores and serves these bytes; it does not interpret them.
Shared header: `shared/include/fault_record.h`. Little-endian, packed, 64 bytes.

```c
#define FAULT_RECORD_MAGIC    0xFA17u
#define FAULT_RECORD_VERSION  1u

typedef enum {                 /* event_code */
    EV_NONE = 0, EV_OVERVOLTAGE, EV_OVERCURRENT, EV_REVERSE_POLARITY,
    EV_BROWNOUT, EV_HARDFAULT, EV_WATCHDOG_RESET, EV_STACK_OVERFLOW,
    EV_MALLOC_FAILED, EV_ASSERT, EV_MANUAL_TEST
} fault_event_t;

typedef enum {                 /* trip_source: who opened the load switch */
    TRIP_NONE = 0, TRIP_COMP_OV, TRIP_COMP_OC, TRIP_SOFTWARE, TRIP_MODBUS_CMD
} trip_source_t;

typedef struct __attribute__((packed)) {
    uint16_t magic;          /* FAULT_RECORD_MAGIC */
    uint8_t  version;        /* FAULT_RECORD_VERSION */
    uint8_t  event_code;     /* fault_event_t */
    uint32_t seq;            /* increases by 1 for every record, never reused */
    uint32_t uptime_ms;
    uint8_t  reset_cause;    /* RCC_CSR reset flags, packed into 8 bits */
    uint8_t  trip_source;    /* trip_source_t */
    uint16_t flags;          /* bit0 snapshot present, bit1 written from last-gasp scratch */
    uint16_t vin_mv;         /* supply side */
    uint16_t vout_mv;        /* target side */
    int16_t  i_ma;           /* target current at the moment of the fault */
    uint16_t peak_i_ma;      /* highest current in the snapshot window */
    uint16_t peak_v_mv;      /* highest voltage in the snapshot window */
    uint16_t oc_limit_ma;    /* limits active when it fired */
    uint16_t ov_limit_mv;
    uint16_t mcu_vdd_mv;     /* the STM32's own supply */
    uint32_t pc, lr, cfsr, hfsr, bfar;   /* CPU fault context, 0 if not a CPU fault */
    uint16_t snapshot_len;   /* number of ring_entry_t that follow in the slot */
    uint8_t  reserved[8];    /* write 0 */
    uint16_t crc16;          /* CRC-16/CCITT-FALSE over bytes 0..61 */
} fault_record_t;            /* static_assert(sizeof(fault_record_t) == 64) */
```

**Ring buffer** (in RAM, CPU-written only): one ring holds both power samples and firmware
events, so the story of a fault reads in time order.

```c
typedef struct __attribute__((packed)) {
    uint32_t t_us;           /* microseconds since boot, wraps */
    uint16_t vin_mv;
    uint16_t vout_mv;
    int16_t  i_ma;
    uint8_t  kind;           /* 0 = power sample, else a fault_event_t or a task event id */
    uint8_t  arg;            /* small extra value for events */
} ring_entry_t;              /* 12 bytes */

#define RING_ENTRIES 2048u   /* 24 KiB, about 4 s at 500 samples/s */
```

The ADC + DMA runs much faster than 500 samples/s; the power monitor keeps the min/max of each
2 ms window, so short spikes still show up in the ring.

### 11.3 W25Q flash address map

The table in section 5 is the contract. Extra rules:

- Each side **erases and writes only its own regions**. Reads are allowed anywhere.
- Region addresses live only in `shared/include/system_map.h` (`FLASH_REGION_FAULT_LOG_START`
  and so on), never as numbers in code.
- Fault log region (0x100000 to 0x1FFFFF) = **32 slots of 32 KiB**. Each slot is one
  `fault_record_t` at offset 0, then `snapshot_len` `ring_entry_t` from offset 64. When all slots
  are used, the oldest slot is erased and reused. The newest slot is the one with the highest `seq`.
- While building separately, the black box uses the same addresses on its own W25Q module, so its
  logs read the same after the merge.

### 11.4 Internal memory map (G474RE)

STM32G474RE: 512 KiB flash (dual bank, 2 KiB pages), 128 KiB SRAM (SRAM1 80 KiB, SRAM2 16 KiB,
CCM SRAM 32 KiB). Same regions and owners as section 8; the app start address is kept the same.

| Region | Address | Size | Owner |
|---|---|---|---|
| Bootloader | 0x0800_0000 | 32 KiB | Node |
| Boot metadata | 0x0800_8000 | 4 KiB | Node |
| Fault scratch (last-gasp record) | 0x0800_9000 | 4 KiB | Black box |
| Reserved | 0x0800_A000 | 24 KiB | none |
| Application | 0x0801_0000 | 448 KiB | Node (black box code links in here) |
| Ring buffer | CCM SRAM 0x1000_0000 | 24 KiB | Black box (CPU only, no DMA buffers here) |
| Crash context, no-init | top 256 B of SRAM2 | 256 B | Black box |
| Everything else in SRAM | | | Node (FreeRTOS heap, stacks, DMA buffers) |

RAM budget for black box code outside the ring buffer: **at most 12 KiB** (task stacks, ADC DMA
buffers, statics). FreeRTOS heap: heap_4, size set by the node.

### 11.5 FreeRTOS tasks, priorities and IRQ budget

Common `FreeRTOSConfig.h` (node owns the file, both repos copy it): 1000 Hz tick,
`configMAX_PRIORITIES 8`, 4 NVIC priority bits, `configMAX_SYSCALL_INTERRUPT_PRIORITY` = 5,
stack overflow check 2, malloc-failed hook on. The hooks call the black box's
`bb_on_stack_overflow()` and `bb_on_malloc_failed()`; while building separately the node uses empty stubs.

| Task | Priority (number) | Stack (words) | Owner |
|---|---|---|---|
| Power monitor | 6 | 384 | Black box |
| Modbus | 5 | 512 | Node |
| Sensor | 4 | 384 | Node |
| Fault logger | 3 | 512 | Black box |
| Data logger | 2 | 384 | Node |
| Threshold learner | 2 | 384 | Black box |
| Watchdog | 1 | 256 | Node |

Every task checks in with the watchdog task through `wdg_checkin(WDG_ID_x)`; IDs are in
`system_map.h`. The black box never kicks the IWDG itself.

**NVIC priorities** (lower number = more urgent; 0 to 4 must never call FreeRTOS functions):

| Priority | Interrupt | Owner |
|---|---|---|
| 1 | TIM1 break (comparator trip): only stamps the time and sets a flag. Power is already cut in hardware | Black box |
| 2 to 4 | Reserved for future hard real-time work | none |
| 5 | ADC1 DMA (half/full buffer) | Black box |
| 6 | USART1 (Modbus RS-485) and its DMA, Modbus frame timer | Node |
| 7 | SPI2 DMA (W25Q), I2C1 event/error and DMA | Node |
| 8 | LPUART1 debug console | Node |
| 15 | SysTick, PendSV | FreeRTOS |

**DMA channels** (G4 has a DMAMUX, so any request fits any channel; this only avoids clashes):
DMA1 ch1 ADC1 (black box), ch2/ch3 USART1 RX/TX, ch4/ch5 SPI2 RX/TX, ch6/ch7 I2C1 RX/TX,
DMA2 ch1 LPUART1 TX (node).

**Timers:** TIM1 load-switch gate drive + break (black box), TIM6 ADC trigger (black box),
TIM7 Modbus 3.5-character timer (node), TIM2 run-time stats (node). Comparators COMP1 and COMP4,
DAC3 (comparator thresholds) and ADC1 belong to the black box.

### 11.6 Pins and peripherals (G474RE)

Checked against the STM32G474 datasheet DS12288 pin table (pages 59 to 62). On the Nucleo-G474RE
the ST-LINK virtual COM port is LPUART1, LD2 is PA5 and B1 is PC13.

| Function | Peripheral | Pin | Nucleo header | Owner |
|---|---|---|---|---|
| Debug console | LPUART1 TX / RX | PA2 / PA3 | ST-LINK virtual COM port | Node |
| RS-485 (MAX485) TX / RX | USART1 TX / RX | PA9 / PA10 | D8 / D2 | Node |
| RS-485 driver enable (DE + /RE) | GPIO out | PC7 | D9 | Node |
| I2C bus: BME280 (0x76) **and** INA219 (0x40) | I2C1 SCL / SDA | PB8 / PB9 | D15 / D14 | Node owns the bus, both use it |
| W25Q SCK / MISO / MOSI | SPI2 | PB13 / PB14 / PB15 | Morpho CN10 | Node |
| W25Q chip select | GPIO out | PB12 | Morpho CN10 | Node |
| Status LED | GPIO out | PA5 | LD2 | Node |
| User button | GPIO in / EXTI | PC13 | B1 | Node |
| Target rail voltage divider | COMP1_INP + ADC1_IN2 | PA1 | A1 | Black box |
| ACS712 current output | COMP4_INP + ADC1_IN15 | PB0 | A3 | Black box |
| Supply (input side) voltage divider | ADC1 | PA0 | A0 | Black box |
| Load switch gate drive (Q2) | TIM1_CH1, forced off by break | PA8 | D7 | Black box |
| Logic analyser debug toggle | GPIO out | PB10 | D6 | Both |
| Later: ESP32 bridge | USART3 TX / RX | PC10 / PC11 | Morpho CN7 | Black box |

PA3 and PA7 can also be COMP2 inputs, but PA3 is taken by the console, so COMP2 is not used.
Analog inputs never go above 3.3 V: every divider is sized for the highest test voltage.

### 11.7 Shared driver API

Owner: node. The black box repo keeps an **exact copy** of `drivers/` and `shared/include/` from
this repo's `main` and never edits it there. If the black box needs a driver change, it is made
here first, then copied over. All calls return `drv_status_t`; bus calls take a per-bus mutex
internally once the scheduler runs, so two tasks can share I2C1 safely.

```c
typedef enum { DRV_OK = 0, DRV_ERR, DRV_BUSY, DRV_TIMEOUT, DRV_NACK } drv_status_t;

/* GPIO */
void         gpio_init_output(gpio_pin_t pin);
void         gpio_init_input(gpio_pin_t pin, gpio_pull_t pull);
void         gpio_write(gpio_pin_t pin, bool level);
bool         gpio_read(gpio_pin_t pin);

/* I2C (blocking for the caller, DMA + IRQ inside) */
drv_status_t i2c_init(i2c_bus_t bus, uint32_t speed_hz);
drv_status_t i2c_write_reg(i2c_bus_t bus, uint8_t addr7, uint8_t reg,
                           const uint8_t *data, size_t len, uint32_t timeout_ms);
drv_status_t i2c_read_reg(i2c_bus_t bus, uint8_t addr7, uint8_t reg,
                          uint8_t *data, size_t len, uint32_t timeout_ms);

/* SPI (chip select is a GPIO handled by the caller) */
drv_status_t spi_init(spi_bus_t bus, uint32_t speed_hz, uint8_t mode);
drv_status_t spi_transfer(spi_bus_t bus, const uint8_t *tx, uint8_t *rx,
                          size_t len, uint32_t timeout_ms);

/* UART (DMA + idle-line IRQ inside) */
drv_status_t uart_init(uart_port_t port, uint32_t baud, uart_parity_t parity);
drv_status_t uart_write(uart_port_t port, const uint8_t *data, size_t len, uint32_t timeout_ms);
size_t       uart_read(uart_port_t port, uint8_t *data, size_t max_len, uint32_t timeout_ms);

/* W25Q (node) used by the black box fault logger */
drv_status_t w25q_read(uint32_t addr, uint8_t *data, size_t len);
drv_status_t w25q_program(uint32_t addr, const uint8_t *data, size_t len);
drv_status_t w25q_erase_4k(uint32_t addr);
```

**Hooks between the two halves** (so neither calls the other's internals):

```c
/* black box provides, node calls */
void         bb_init(void);                    /* creates the black box tasks */
drv_status_t bb_modbus_read_input(uint16_t addr, uint16_t *value);    /* input 10-79 */
drv_status_t bb_modbus_read_holding(uint16_t addr, uint16_t *value);  /* holding 10-29 */
drv_status_t bb_modbus_write_holding(uint16_t addr, uint16_t value);
void         bb_on_hardfault(const uint32_t *stack_frame);
void         bb_on_stack_overflow(void);
void         bb_on_malloc_failed(void);
```

**Modbus ranges reserved for the black box:** input registers **10 to 79**, holding registers
**10 to 29**. The node's Modbus task forwards any address in those ranges to the hooks above and
never stores its own data there. Node data stays in input 0 to 9 and 100 and up, holding 0 to 9.

### 11.8 How each repo builds on its own

- **Node repo:** builds with `bb_stubs.c` (every `bb_` hook returns `DRV_ERR` or does nothing),
  so the full Modbus map exists and the black box ranges answer "illegal data address".
- **Black box repo:** builds with copies of `drivers/`, `shared/include/` and `FreeRTOSConfig.h`
  from this repo, plus a small test `main.c` that calls `bb_init()` and prints records on the
  debug console. A short Python script (pymodbus not needed yet) reads fault slots from the W25Q
  dump. Black box code lives under `blackbox/` in its repo, the same folder name it will have here
  (`app/blackbox/`).
- **Check that the copies did not drift:** a CI step in the black box repo compares its
  `drivers/`, `shared/include/` and `FreeRTOSConfig.h` with this repo's `main` and fails if they
  differ.

### 11.9 Final merge steps

1. Confirm both repos build and pass their tests against the same `shared/include/` and
   `drivers/` (the drift check is green).
2. In this repo, create a branch `merge-blackbox`. Copy `stm_fault_detector/blackbox/` to
   `app/blackbox/` (or add it as a git subtree to keep its history).
3. Remove `bb_stubs.c` from the build and add the `app/blackbox/` sources and include path.
4. Call `bb_init()` in `main.c` after the node's tasks are created, and point the FreeRTOS hooks
   and HardFault handler to the `bb_` functions.
5. Build. Check the map file: black box RAM within 12 KiB plus the CCM ring buffer, nothing
   placed in the bootloader or fault scratch areas.
6. Bench test in this order: Modbus reads of node registers still work; black box registers 10
   to 79 answer; dummy-load overcurrent trip cuts power and writes a slot; a forced HardFault
   writes a record and the board recovers; the bootloader still updates the app with logging on.
7. Merge the branch, add a change log line here, and update both READMEs: `stm_fault_detector`
   becomes hardware notes and the KiCad PCB only.

## Change log

| Date | Project | Change |
|---|---|---|
| 2026-12-09 | Node | First draft. Both repos empty at the time; all values proposed. |
| 2026-12-09 | Black box | Merged the black box plan in: board decision (G474RE recommended), protected rail with MOSFET cutoff and comparator trip, confirmed meaning of "adaptive", power registers in the Modbus map, build order. F401RE pin and memory maps kept and marked for redo. |
| 2026-12-09 | Black box | Person decided: build separately, merge later. Added section 11 (contract): same board, 64-byte fault record and ring buffer format, W25Q slot rules, G474RE memory and pin map, task/IRQ/DMA/timer budget, shared driver API and hooks, Modbus ranges (input 10-79, holding 10-29), merge steps. Fault window moved to input 20-51 and thresholds to 60-62. |
