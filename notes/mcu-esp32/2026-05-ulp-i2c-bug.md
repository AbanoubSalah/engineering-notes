# ULP-I2C Bug

**Component:** ESP-IDF v6.1-dev ULP Core / RISC-V I2C Driver  
[Issue #18628](https://github.com/espressif/esp-idf/issues/18628) and [PR #18664](https://github.com/espressif/esp-idf/pull/18664) 🟣 **Merged**  

## Trigger Event

Calling the ULP RISC-V function `ulp_riscv_i2c_master_read_from_device`, if an external I2C slave responds with an ACK during the initial address phase but subsequently issues a NAK during the data transmission phase, the driver fails to catch this mid-transfer.

### Observed System Failure Pattern

When this error is triggered, master completely loses tracking of its state, resulting in the following pattern
1. Driver repeats the invalid address+register sequence exactly 48 times.
2. Transaction registers clear out, forcing continuous broadcast to address 0x00 and register 0x00 exactly 64 times.
3. Once the target stops responding to the 0x00 address, the data and addresses transmitted become entirely random.
4. At a bus speed of 100 kHz, the entire process runs unthrottled for precisely 3684 ms before execution freezes completely.

---

## 2. Analysis

Looking at `components/ulp/ulp_riscv/ulp_core/ulp_riscv_i2c.c`, the main read function calls `ulp_riscv_i2c_wait_for_interrupt` within a processing loop

```c
esp_err_t ulp_riscv_i2c_master_read_from_device(uint8_t *data_rd, size_t size)
{
// ...
    for (i = 0; i < size; i++) {
        /* Poll for RTC I2C Rx Data interrupt bit to be set */
        if (!ulp_riscv_i2c_wait_for_interrupt(ULP_RISCV_I2C_RW_TIMEOUT)) {
// ...
```

Inside `ulp_riscv_i2c_wait_for_interrupt`, the status register logic was structured as follows

```c
static inline int32_t ulp_riscv_i2c_wait_for_interrupt(int32_t cycles_to_wait)
{
// ...
    /* Return 0 if Tx or Rx data interrupt bits are set. */
    if ((status & RTC_I2C_TX_DATA_INT_ST) ||
        (status & RTC_I2C_RX_DATA_INT_ST)) {
        return 0;
        
    /* In case of error status, break and return -1 */
#if CONFIG_IDF_TARGET_ESP32S2
    } else if ((status & RTC_I2C_TIMEOUT_INT_ST) ||
#elif CONFIG_IDF_TARGET_ESP32S3
    } else if ((status & RTC_I2C_TIME_OUT_INT_ST) ||
#endif 
               (status & RTC_I2C_ACK_ERR_INT_ST) ||
               (status & RTC_I2C_ARBITRATION_LOST_INT_ST)) {
        return -1;
    }
// ...
}
```

---

## Root Cause
The legacy structure of `ulp_riscv_i2c_wait_for_interrupt` used an else if block that prioritized success flags (`RX_DATA_INT_ST` / `TX_DATA_INT_ST`) over hardware error flags.

When an external slave issues a NAK specifically during data transmission, both the error bits and the data status flags raised simultaneously in the `RTC_I2C_INT_ST_REG` register. Because the success condition was executed first completely skipping the error check.

This masked the data NAK, causing the calling application loop believing data was read, advancing memory pointers and generating bus corruption for 3684 ms until the timeout or software panic.

---

## Patch

Refactored the conditional priority layout to evaluate critical hardware errors (ACK Errors, Timeouts, and Arbitration Loss) first. If any hardware channel error flag is raised, the function returns -1, ensuring no memory boundaries are breached.

```c
static inline int32_t ulp_riscv_i2c_wait_for_interrupt(int32_t cycles_to_wait)
{
    // ...
/* 1. Evaluate hardware errors first. If a NAK, Timeout, or Arbitration Loss occurs, abort immediately. */
#if CONFIG_IDF_TARGET_ESP32S2
    if ((status & RTC_I2C_TIMEOUT_INT_ST) ||
#elif CONFIG_IDF_TARGET_ESP32S3
    if ((status & RTC_I2C_TIME_OUT_INT_ST) ||
#endif 
           (status & RTC_I2C_ACK_ERR_INT_ST) ||
           (status & RTC_I2C_ARBITRATION_LOST_INT_ST)) {
        return -1;
    }

    /* 2. Return 0 ONLY if hardware channels are error-free and valid data bits are latched. */
    if ((status & RTC_I2C_TX_DATA_INT_ST) ||
       (status & RTC_I2C_RX_DATA_INT_ST)) {
        return 0;
    }
    // ...
```

---
