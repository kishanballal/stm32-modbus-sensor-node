# STM32 FreeRTOS Industrial Sensor Node

Modbus RTU sensor node on an STM32 Nucleo-F401RE with FreeRTOS, register-level drivers,
a BME280, W25Q SPI flash and a bootloader with CRC check and fallback.

This repo is one half of a bigger system. The other half is the power fault black box in
[stm_fault_detector](https://github.com/kishanballal/stm_fault_detector).

**Read [docs/SYSTEM_PLAN.md](docs/SYSTEM_PLAN.md) before building anything.** It holds the shared
pin map, flash layout and Modbus register map that both projects must agree on.
