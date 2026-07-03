# UART Driver Interrupt Threshold Setting Bug

**Component:** ESP-IDF v6.1-dev UART driver  
[PR #18677](https://github.com/espressif/esp-idf/pull/18677) 🟣 **Merged**  

## Symptom & Trigger

Calls to `uart_set_rx_full_threshold` and `uart_set_tx_empty_threshold` returns `ESP_OK` but silently dropped configuration changes if executed before enabling UART interrupts. This provided a false success signal to the caller, violating the API contract and causing unexpected threshold behaviors at runtime.

---

## Analysis

After looking at `components/esp_driver_uart/src/uart.c`, It is revealed that both `uart_set_rx_full_threshold` and `uart_set_tx_empty_threshold` implementations explicitly check the interrupt enable status before committing changes to the hardware:

```c
esp_err_t uart_set_rx_full_threshold(uart_port_t uart_num, int threshold)
{
    /* Parameters checks omitted for brevity */
    // ...

    UART_ENTER_CRITICAL(&(uart_context[uart_num].spinlock));
    if (uart_hal_get_intr_ena_status(&(uart_context[uart_num].hal)) & UART_INTR_RXFIFO_FULL) {
        uart_hal_set_rxfifo_full_thr(&(uart_context[uart_num].hal), threshold);
    }
    UART_EXIT_CRITICAL(&(uart_context[uart_num].spinlock));
    return ESP_OK;
}

esp_err_t uart_set_tx_empty_threshold(uart_port_t uart_num, int threshold)
{
    /* Parameters checks omitted for brevity */
    // ...

    UART_ENTER_CRITICAL(&(uart_context[uart_num].spinlock));
    if (uart_hal_get_intr_ena_status(&(uart_context[uart_num].hal)) & UART_INTR_TXFIFO_EMPTY) {
        uart_hal_set_txfifo_empty_thr(&(uart_context[uart_num].hal), threshold);
    }
    UART_EXIT_CRITICAL(&(uart_context[uart_num].spinlock));
    return ESP_OK;
}
```

Conversely, looking at `uart_set_rx_timeout`, the driver does not check the interrupt status before writing to the hardware registers:

```c
esp_err_t uart_set_rx_timeout(uart_port_t uart_num, const uint8_t tout_thresh)
{
    ESP_RETURN_ON_FALSE((uart_num < UART_NUM_MAX), ESP_ERR_INVALID_ARG, UART_TAG, "uart_num error");
    // get maximum timeout threshold
    uint16_t tout_max_thresh = uart_hal_get_max_rx_timeout_thrd(&(uart_context[uart_num].hal));
    if (tout_thresh > tout_max_thresh) {
        ESP_LOGE(UART_TAG, "tout_thresh = %d > maximum value = %d", tout_thresh, tout_max_thresh);
        return ESP_ERR_INVALID_ARG;
    }
    UART_ENTER_CRITICAL(&(uart_context[uart_num].spinlock));
    uart_hal_set_rx_timeout(&(uart_context[uart_num].hal), tout_thresh);
    UART_EXIT_CRITICAL(&(uart_context[uart_num].spinlock));
    return ESP_OK;
}
```

---

## Root Cause

The legacy implementations of the two functions check for their corresponding interrupt enable flag before setting threshold if the respective interrupt wasn't enabled it bypassed register writing and returns `ESP_OK` even though it did not set the threshold, signaling to the caller that it succeeded while it did not.

Furthermore, `uart_set_rx_timeout` does not follow this checking paradigm. This inconsistency break driver symmetry, making the API unpredictable depending on which parameter was being configured.

---

## Patch

By removing the `if` check allows the hardware configurations to be registered and not get dropped silently regardless of interrupt state.

```c
esp_err_t uart_set_rx_full_threshold(uart_port_t uart_num, int threshold)
{
    /* Parameters checks omitted for brevity */
    // ...

    UART_ENTER_CRITICAL(&(uart_context[uart_num].spinlock));
    uart_hal_set_rxfifo_full_thr(&(uart_context[uart_num].hal), threshold);
    UART_EXIT_CRITICAL(&(uart_context[uart_num].spinlock));
    return ESP_OK;
}

esp_err_t uart_set_tx_empty_threshold(uart_port_t uart_num, int threshold)
{
    /* Parameters checks omitted for brevity */
    // ...

    UART_ENTER_CRITICAL(&(uart_context[uart_num].spinlock));
    uart_hal_set_txfifo_empty_thr(&(uart_context[uart_num].hal), threshold);
    UART_EXIT_CRITICAL(&(uart_context[uart_num].spinlock));
    return ESP_OK;
}
```

---
