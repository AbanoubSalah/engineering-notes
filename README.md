> ⚠️ **About This Repository:** This is a living laboratory notebook and personal debugging scratchpad. It contains raw thoughts, experimental calculations, and working hypotheses. Expect typos, evolving engineering models, and occasional architectural shifts.

# Engineering & Debugging Journal

A collection of embedded systems notes, debugging investigations,
protocol deep-dives, and RTOS design observations gathered from
real projects, hardware experiments, and open-source contributions.

Topics include:

- ESP32 / ESP-IDF
- STM32
- RTOS scheduling and memory design
- Failure analysis and root-cause investigations

## Investigation Process

Most notes follow the same workflow:

1. Reproduce the issue
2. Capture observations
3. Form hypotheses
4. Inspect hardware/software layers
5. Isolate root cause
6. Validate with experiments
7. Document findings

---

## Highlights

### ESP-IDF UART Driver Interrupt Threshold Setting Driver Bug
- Root-cause analysis of UART interrupt threshold setting for Rx full & Tx empty
- Upstream fix accepted into ESP-IDF
- PR #18677

### ESP-IDF ULP I2C Bug Isolation
- Root-cause analysis of RTC I2C interrupt handling
- Upstream fix accepted into ESP-IDF
- PR #18628

### STM32 Loop Delay Analysis
- Derived cycle-count formula from generated assembly
- Demonstrated optimization effects on timing

### RTOS Memory & Task Starvation
- Static slab allocator design
- Queue ownership model
- Starvation prevention strategies

## Deep-Dive Index

| Note / Investigation | Target Hardware | Core Domain | Upstream Status |
| :--- | :--- | :--- | :--- |
| 🔗 [Router Firmware RE](https://github.com/AbanoubSalah/router-firmware-re/) | MIPS | Reverse Engineering | 📝 External Note |
| 🔗 [Microcorruption/MSP430 binary analysis](./notes/firmware-security/Microcorruption/README.md) | MSP430 | Reverse Engineering / Root Cause Analysis | 📝 Internal Note |
| 🔗 [UART Driver Interrupt Threshold Setting Bug](./notes/mcu-esp32/2026-05-uart-driver-interrupt-threshold-setting-bug.md) | ESP32 | Low-level Drivers / UART | 🟣 **PR Merged** (#18677) |
| 🔗 [ULP I2C Bug Isolation](./notes/mcu-esp32/2026-05-ulp-i2c-bug.md) | ESP32 | Low-level Drivers / I2C | 🟣 **PR Merged** (#18628) |
| 🔗 [RS485 Hardware Interface](./notes/mcu-esp32/2026-04-esp32s3-rs485-hardware-interface.md) | ESP32-S3-WROOM-1 | EMI / Modbus RTU | 📝 Internal Note |
| 🔗 [Loop Delay Analysis](./notes/mcu-stm32/2024-03-experimental-loop-delay-analysis.md) | STM32F401VE | Assembly Timing | 📝 Internal Note |
| 🔗 [Memory & Task Starvation](./notes/rtos/2026-04-memory-fragmentation-and-task-starvation.md) || RTOS Scheduling | 📝 Internal Note |

---

*For questions, open an issue or connect through my GitHub profile.*
