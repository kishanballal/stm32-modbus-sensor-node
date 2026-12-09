# STM32 FreeRTOS Industrial Sensor Node

Modbus RTU sensor node on an STM32 Nucleo board with FreeRTOS, register-level drivers,
a BME280, W25Q SPI flash and a bootloader with CRC check and fallback. It also protects a
downstream board's power (MOSFET cutoff in microseconds, adaptive thresholds) and keeps a
non-volatile fault log, readable over Modbus.

Board: **Nucleo-G474RE proposed** (the original pick was the F401RE). This is the main open
decision, see section 0 of the plan.

This repo is one device built by two projects, developed separately and merged at the end (see section 11 of the plan). The power fault black box design notes and hardware files live in
[stm_fault_detector](https://github.com/kishanballal/stm_fault_detector).

**Read [docs/SYSTEM_PLAN.md](docs/SYSTEM_PLAN.md) before building anything.** It holds the shared
pin map, flash layout and Modbus register map that both projects must agree on.
