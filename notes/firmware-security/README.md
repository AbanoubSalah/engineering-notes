# Firmware Security & Low-Level Analysis

Notes on binary analysis, memory corruption mechanics, and hardware/firmware extraction on embedded targets.

> **Note:** Focus is on root causes, system behavior, and defensive design.

---

## Focus Areas

* *Memory & State Mechanics:* Stack frames, allocator metadata, bounds checks, and parser state handling under tight resource limits.
* *Hardware & Boot Boundaries:* Serial/debug interfaces, firmware images, and early boot sequences on embedded targets.
* *Defensive Firmware Practice:* Translating failure modes into safer C/C++ implementation habits and cleaner validation.

---

## Contents

| Subject | Scope |
| :--- | :--- |
| [Microcorruption](./Microcorruption/README.md) | MSP430 static/dynamic analysis, memory corruption, custom allocators, and bootloader boundary bugs |

---
