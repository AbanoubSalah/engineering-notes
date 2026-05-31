# ESP32S3 RS485 Hardware Interface

**Target MCU:** ESP32-S3-WROOM-1  

## Transient Protection & Signal Integrity

Industrial RS-485 busses operating in an EMI-prone environment subject to coupled switching surges and ESD. 

* **Asymmetric Clamping:** A dedicated TVS diode array like **SM712** designed for asymmetrical line voltages of  RS-485 (-7V to +12V).
* **Current Limiting:** Placing pulse-load capable resistors 10 Ω of MELF type inline on the A and B paths limit incoming surge currents before the TVS array shunts currents to ground.
* **Bus Termination:** RS-485 requires two 120 Ω termination resistors across bus ends to prevent signal reflection while stub nodes must maintain high impedance.

---

## Modbus Idle Line Detection

Modbus RTU has no frame delimiters; frame detection relies on a 3.5 characters time interval of silence.

* Software polling not always practical and waste CPU cycles also introduce non-deterministic frame slicing under heavy system loads and so is timer interrupts at high speed bus.

* Configure ESP's UART hardware timeout interrupt threshold setting the receiver timeout threshold to 3.5 characters at the configured baud rate which approximate to 4 characters rx timeout.

* This leads to a more deterministic Modbus RTU frame boundary detection.

---
