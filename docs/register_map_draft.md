# Register Map Draft (Day 2 Provisional)

> **Status:** Provisional draft based on Hitansh's Day 1 handover. Unspecified offsets, bitfields, access types, and reset values are marked **TBD** and will not be finalized until jointly approved.

## 1. Provisional Address Map (**PROPOSED**)
| Hardware Module | Proposed Base Address | Interface | Status |
| :--- | :--- | :--- | :--- |
| BootROM | `0x0000_0000` | Separate memory-read interface | PROPOSED |
| eFuse | `0x4000_0000` | APB-like CSR bus | PROPOSED |
| DMA | `0x4001_0000` | APB-like CSR bus (+ separate memory interface) | PROPOSED |
| Memory protection | `0x4002_0000` | APB-like CSR bus | PROPOSED |
| SPI | `0x4003_0000` | APB-like CSR bus | PROPOSED |
| I2C | `0x4004_0000` | APB-like CSR bus | PROPOSED |
| UART | `0x4005_0000` | APB-like CSR bus | PROPOSED |

---

## 2. BootROM (`0x0000_0000`)
- **Interface:** Separate **memory-read interface** (read-only instruction/data fetch).
- **CSRs:** None defined; exact ROM size and wait-state behavior **TBD**.

---

## 3. DMA Controller (`0x4001_0000`) — **PROPOSED**
| Offset | Register | Purpose | Fields / Access / Reset |
| :--- | :--- | :--- | :--- |
| `0x00` | `DMA_SRC` | Source address | TBD |
| `0x04` | `DMA_DST` | Destination address | TBD |
| `0x08` | `DMA_LEN` | Transfer length | TBD |
| `0x0C` | `DMA_CTRL` | Start/stop control | TBD |
| `0x10` | `DMA_STATUS` | Completion/error status | TBD |

---

## 4. Other Peripherals (Essential Register Categories — Offsets, Fields, Reset **TBD**)
- **eFuse (`0x4000_0000`):** Key hash / fuse data readout, security-enable / lock flags, anti-rollback counter, ROM-patch override vectors, fault/error status. *(Offsets, fields, access types, reset values: **TBD**)*
- **Memory Protection (`0x4002_0000`):** Protected region base/bound configuration, enable/lock controls, violation address/source capture, fault status. *(Offsets, fields, access types, reset values: **TBD**)*
- **SPI (`0x4003_0000`):** Control/config (clock divider, mode, CS), TX/RX data, status (busy, FIFO full/empty), interrupt enable/status. *(Offsets, fields, access types, reset values: **TBD**)*
- **I2C (`0x4004_0000`):** Control/config (prescaler, enable), target address, command/TX/RX data, status (busy, ACK/NACK, arbitration), interrupt enable/status. *(Offsets, fields, access types, reset values: **TBD**)*
- **UART (`0x4005_0000`):** Baud/line config (115200 8N1 target), TX/RX data, status (TX ready, RX valid, framing/overrun error), interrupt enable/status. *(Offsets, fields, access types, reset values: **TBD**)*
