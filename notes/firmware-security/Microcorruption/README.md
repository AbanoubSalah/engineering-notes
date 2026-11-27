# Low-Level Firmware & Memory Corruption Analysis (MSP430)

This directory contains static and dynamic binary analyses and root-cause analyses (RCAs) from completing the full *Microcorruption* embedded security suite after solving all 25 of them.

> no raw payloads, input byte sequences, or unlock keys are published here.

---

## Objective

In resource-constrained embedded systems, the hardest field defects stem from stack corruption, heap metadata overwrites, and integer boundary errors. This repository documents the methodology used to:

* Reverse-engineer provided MSP430 stripped binaries.
* Reconstruct runtime memory maps
* Perform root-cause analysis (RCA)
* Translate bug classes into defensive C patterns

---

## Root-Cause Analysis (RCA) Structure

Selected module(s) analyses follow this format:

1. *Context:* Target memory map, active protections, and input constraints.
2. *Static & Dynamic Analysis:* Function identification and register/stack observations at runtime.
3. *Root-Cause Analysis:* Commented disassembly lines pointing to the contributing bug.
4. *Exploitation Primitive (High-Level):* Summary of the control-flow and attack primitive.
5. *Defensive C Pattern:* How the underlying C implementation could be written to improve code.

---

## MSP430 Architecture Notes

*This is a compact cheat-sheet to comeback to for architecture info*

From TI's [application notes](https://www.ti.com/lit/an/slaa534a/slaa534a.pdf)

* MSP430 is RISC MCU its ISA is described in [user's guide](https://www.ti.com/lit/ug/slau049f/slau049f.pdf)
* R0 is the program counter (PC). The program counter must always remain aligned on a word boundary.
* R1 is the call stack pointer (SP). The stack pointer must always remain properly aligned, require alignment to 2 bytes.
* R2 is the status register (SR).
* Function arguments are passed in registers r12, r13, r14, and r15 with the first argument in r15 down to fourth argument in r12. `int func_name(int r15, int r14, int r13, int r12);`
* Return value is stored in r15
* Stack grows toward zero. Structure in order of first pushed
    1. Extra arguments
    2. Return address
    3. Saved registers
    4. Local function variables
* Simulator interface uses software interrupts (INT 0x10) to simulate physical interactions and function calls that are defined on the [manual](https://microcorruption.com/public/manual.pdf)

---

## Levels Summary

| Level | Vulnerability Class | Defensive Firmware Mitigation | Detailed writeup |
| :--- | :--- | :--- | :--- |
| *1. Tutorial* | Buffer length & stack boundary mechanics | Enforce strict bounds and separate code/data regions | [yes](./2026-11-msp430-foundation-levels.md#1-tutorial) |
| *2. New Orleans* | Hardcoded credentials in memory | Avoid plaintext secrets, use protected storage or hashes | [yes](./2026-11-msp430-foundation-levels.md#2-new-orleans) |
| *3. Sydney* | Hardcoded secret values in code | Avoid embedding sensitive constants in binary | [yes](./2026-11-msp430-foundation-levels.md#3-sydney) |
| *4. Hanoi* | Input length mismatch & adjacent check overwrite | Match parser limits to buffer size | [yes](./2026-11-msp430-foundation-levels.md#4-hanoi) |
| *5. Cusco* | Stack buffer overflow & control-flow hijack | Enforce strict bounds checks and use stack protection | [yes](./2026-11-msp430-foundation-levels.md#5-cusco) |
| *6. Reykjavik* | Embedded key & weak stream cipher | Protect cryptographic keys and use modern primitives | [yes](./2026-11-msp430-foundation-levels.md#6-reykjavik) |
| *7. Whitehorse* | Stack buffer overflow & control-flow hijack | Enforce strict bounds checks and use stack protection | - |
| *8. Montevideo* | Stack buffer overflow & control-flow hijack | Enforce strict bounds checks and use stack protection | - |
| *9. Johannesburg* | Stack buffer overflow & control-flow hijack | Enforce strict bounds checks and use stack protection | - |
| *10. Santa Cruz* | Input validation, stack buffer overflow & control-flow hijack | Validate inputs and use stack protection | - |
| *11. Jakarta* | Input validation, stack buffer overflow & control-flow hijack | Validate inputs and use stack protection | - |
| *12. Addis Ababa* | Printf format vulnerability | Avoid invalid format strings and unsafe output calls | - |
| *13. Novosibirsk* | Printf format vulnerability | Avoid invalid format strings and unsafe output calls | - |
| *14. Algiers* | Dynamic allocator metadata corruption | Validate heap chunk boundaries and their metadata | [yes](./2026-11-msp430-custom-heap-allocator-rca.md#14-algiers) |
| *15. Vladivostok* | Address leak / mitigation bypass | Use safe functions and use stack protection | - |
| *16. Bangalore* | Memory protection, access control flaw & stack buffer overflow | Enforce MPU boundaries and stack protection | - |
| *17. Lagos* | Restricted character set & logic flaw | Avoid assuming charset limits prevent memory corruption | - |
| *18. Chernobyl* | Custom allocator & metadata corruption | Protect heap metadata and enforce strict bounds | [yes](./2026-11-msp430-custom-heap-allocator-rca.md#18-chernobyl) |
| *19. Hollywood* | Static obfuscation & weak hashing function | Use battle hardened security hardware-backed and strong hash function | - |
| *20. Vancouver* | Exposed debug interface & arbitrary code execution | Restrict debug interfaces and only execute trusted code | - |
| *21. Cold Lake* | Exposed debug interface, arbitrary code execution & load boundary flaw | Restrict debug interfaces and validate signed code and bounds before execution | - |
| *22. Churchill* | Confusing integrity with authenticity & faulty checks | Authorize trusted code with integrity and use functions returns correctly | - |
| *23. Baku* | Weak cryptography & key handling | Use battle hardened designs and protect key material | - |
| *24. St. John's* | Mishandling of cryptographic keys | Use hardware-backed security to store keys | - |
| *25. Halifax* | Trusting & executing code blindly | Audit interrupt handlers and hardened mode transitions | [yes](./2026-11-msp430-bootloader-parser-boundary-rca.md#25-halifax) |

---

