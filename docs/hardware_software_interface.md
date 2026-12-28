# Hardware/Software Interface Specification (Day 2 Draft)

> **Note:** This document reflects Hitansh's Day 1 provisional handover for software-side planning. Unconfirmed details are explicitly labeled **PROPOSED** or **TBD**.

## 1. Control Bus Protocol (**PROPOSED**)
- **Protocol:** APB-like synchronous peripheral bus
- **Data width:** 32-bit (**PROPOSED**)
- **Address width:** 32-bit (**PROPOSED**)
- **Clock:** Single synchronous clock (`clk` / `PCLK`) — exact frequency **TBD**
- **Reset:** Active-low (`rst_n` / `PRESETn`) — sync vs. async-assert/sync-deassert **TBD**

### Bus Signals (**PROPOSED**)
| Signal | Direction (from Master) | Width | Purpose |
| :--- | :--- | :--- | :--- |
| `PCLK` | Input | 1 | Bus clock (`clk`) |
| `PRESETn` | Input | 1 | Active-low reset (`rst_n`) |
| `PSEL` | Output | 1 (per slave) | Peripheral select |
| `PENABLE` | Output | 1 | Transfer enable (second phase of APB transfer) |
| `PWRITE` | Output | 1 | `1` = Write, `0` = Read |
| `PADDR` | Output | 32 | Byte address |
| `PWDATA` | Output | 32 | Write data |
| `PRDATA` | Input | 32 | Read data |
| `PREADY` | Input | 1 | Slave ready / wait-state handshake |
| `PSLVERR` | Input | 1 | Slave transfer error indication |

## 2. Separate DMA Memory Access Interface (**PROPOSED**)
- DMA control/status registers (CSRs) sit on the APB-like peripheral bus (`0x4001_0000`).
- Bulk data movement uses a **separate DMA memory access interface** (protocol, burst width, and arbitration details **TBD**).

## 3. Peripheral Connections (**PROPOSED**)
All memory-mapped peripherals connect as slaves on the APB-like control bus except **BootROM**, which uses a separate **memory-read interface**:
- **BootROM:** Separate memory-read interface (`0x0000_0000`)
- **eFuse Controller:** APB slave (`0x4000_0000`)
- **DMA Controller:** APB slave (`0x4001_0000`) + separate DMA memory interface
- **Memory Protection / Firewall:** APB slave (`0x4002_0000`)
- **SPI Controller:** APB slave (`0x4003_0000`)
- **I2C Controller:** APB slave (`0x4004_0000`)
- **UART Console:** APB slave (`0x4005_0000`)

## 4. Interrupt & Error Reporting Requirements (**PROPOSED / TBD**)
- **DMA completion & error interrupts:** Required (**exact IRQ numbers, level vs. edge sensitivity, and W1C/RW clear semantics TBD**).
- **Memory protection / firewall fault:** Must report illegal DMA or bus accesses (error flag / interrupt **TBD**).
- **Boot / eFuse security errors:** Must distinguish hash mismatch, anti-rollback violation, malformed BCT length, and fault-injection glitches (**exact status bit mapping TBD**).
- **Bus error:** `PSLVERR` asserted on invalid register access (**exact decode rules TBD**).

## 5. Open Questions for Joint Review with Hitansh (**TBD**)
- Final confirmation of APB-like protocol, 32-bit data/address widths, and `clk`/`rst_n` naming.
- Clock frequency and reset assertion/deassertion policy.
- Peripheral base addresses and region sizes.
- DMA register offsets, bitfields, reset values, and separate memory interface protocol.
- Interrupt assignments, polarity, and clearing behavior.
- Target FPGA board selection.
