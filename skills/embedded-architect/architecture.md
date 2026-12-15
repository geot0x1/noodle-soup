# Clean Architecture & Interfaces (Dependency Inversion)

- **Core boundary:** Keep vendor and driver calls behind narrow, host-testable interfaces.
- **Thoughtful HAL Design:** Treat the HAL as a first-class API, not a thin wrapper around registers. Hide hardware quirks behind clear, ergonomic contracts so swapping an MCU or peripheral requires zero changes above the HAL boundary.
- **Reusable & Host-Testable:** Keep business logic, protocols, and state machines completely decoupled from RTOS and hardware headers so every core module compiles and runs cleanly in off-target unit tests.
- **Binding:** Fixed hardware can use direct calls inside a board adapter. Inject dependencies for runtime selection, alternate implementations or test doubles ([services.md](services.md)).
- **Private Means Unreachable:** Each build target exposes only its public `include/` directory, never its source root.

## Example

Before: the protocol logic is welded to the vendor driver and cannot run on a host.

```c
#include "stm32f4xx_hal.h"

void telemetry_send_frame(const Frame *frame)
{
    uint8_t buffer[FRAME_MAX_SIZE];
    size_t length = frame_encode(frame, buffer, sizeof(buffer));
    HAL_UART_Transmit(&huart2, buffer, length, 100);
}
```

After: the logic depends on a port it owns; the board layer injects the UART.

```c
typedef struct
{
    PortStatus (*write)(void *context, const uint8_t *data, size_t length, uint32_t timeout_ms);
    void *context;
} ByteSink;

PortStatus telemetry_send_frame(const ByteSink *sink, const Frame *frame)
{
    uint8_t buffer[FRAME_MAX_SIZE];
    size_t length = frame_encode(frame, buffer, sizeof(buffer));
    if (length == 0)
    {
        return PORT_STATUS_INVALID;
    }
    return sink->write(sink->context, buffer, length, TELEMETRY_WRITE_TIMEOUT_MS);
}
```

A unit test now injects a fake `ByteSink` and checks the bytes.

## Review Checklist

- Does any module above the HAL include a vendor or RTOS header (`stm32*.h`, `esp_*.h`, `nrf_*.h`, `FreeRTOS.h`)?
- Does core logic bypass its interface to call a concrete driver?
- Can every core module (protocol, state machine, business logic) build and run in a host unit test?
- Does each interface document its timing, blocking behavior, and which context (ISR/task) may call it?
- Is every interface narrow, with no methods its callers do not use?
- Does each public header compile alone, with no private header reachable through a public include path?

## See Also

- [concurrency.md](concurrency.md): interfaces must state ISR/task ownership.
- [hardware.md](hardware.md): abstractions must not cost the footprint or cycles they hide.
- [reliability.md](reliability.md): error codes returned through interfaces drive recovery.
- [report.md](report.md): Architecture findings and their severity.
