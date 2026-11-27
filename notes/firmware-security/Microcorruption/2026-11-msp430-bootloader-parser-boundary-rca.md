# Bootloader Parser Levels
## 25. Halifax

Initial analysis: 

* Program disable 0x7f interrupt which open lock unconditionally and enables hardened mode by calling interrupt 0x40.
* Program demands a 16-byte key provided as an argument to interrupt 0x42 and the 16-byte code is stored in internal SRAM
* Program provides sha256 for internal SRAM content, I believe function signature as follow: `sha256_internal(start, length, result_buffer_ptr)`
* Program waits for payload up to 0x3ff in length and blindly execute it and loops back for more

Problem with program:

* Doesn't authenticate code
* Executed code runs unrestricted making any interrupts calls, assuming good intention of users

Consequences: Leave MCU exposed which can reveal even internal SRAM contents exposed which defeats the purpose hardening mode! Allowing arbitrary code execution and flow of code to attacker.

Possible remediation:

* Authenticate provided code first
* Constrain the executed code according to authority

---
