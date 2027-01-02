# Hardware/Software Interface Specification — Day 2

> **Status:** `PROPOSED — NOT YET FROZEN`  
> Aligned to Hitansh's Day 2 hardware specification (`asic_top`). Unresolved items are marked **TBD** and flagged in Section 8.

## 1. Hardware Modules inside `asic_top`
**Seven confirmed modules:**
1. **BootROM** — Read-only startup memory
2. **eFuse** — Behavioral one-time-programmable (OTP) config & lock bits
3. **Memory Protection (MPU)** — Address-range read/write permission checker
4. **DMA Controller** — Automated memory-to-memory word transfer engine
5. **SPI Controller** — Serial peripheral interface
6. **I2C Controller** — Two-wire serial controller
7. **UART Controller** — Serial TX/RX and debug interface

**Proposed helper module:**
8. **Scratchpad SRAM (4 KB)** — Internal RAM (`0x0001_0000`–`0x0001_0FFF`), split into low RW (`0x10000`–`0x107FF`) and high protected (`0x10800`–`0x10FFF`) regions for DMA and MPU testing. *(Status: **PROPOSED**, pending final confirmation)*

## 2. Proposed APB-Like Bus & Signals
- **Protocol:** Simple APB-like memory-mapped register interface (**PROPOSED**)
- **Data width:** 32 bits (`[31:0]`)
- **Address width:** 32 bits (`[31:0]`), byte-addressed, 4-byte (word) aligned offsets (`0x00`, `0x04`, `0x08`, ...)
- **Endianness:** Little-endian

| Signal | Width | Direction (relative to `asic_top`) | Purpose |
| :--- | :--- | :--- | :--- |
| `psel` | 1 | in | Transfer select |
| `penable` | 1 | in | High on 2nd (access) cycle of transfer |
| `pwrite` | 1 | in | `1` = Write, `0` = Read |
| `paddr` | 32 | in | Target byte address |
| `pwdata` | 32 | in | Write data |
| `prdata` | 32 | out | Read data |
| `pready` | 1 | out | `1` = Transfer complete (0-wait-state default) |
| `pslverr` | 1 | out | `1` = Transfer error |
| `clk` / `rst_n` | 1 / 1 | in | System clock and active-low reset *(provisionally replacing `PCLK` / `PRESETn`)* |

### Bus Transaction Timing
- **Setup Phase (Cycle 1):** `psel = 1`, `penable = 0`; `paddr`, `pwrite`, and `pwdata` are valid.
- **Access Phase (Cycle 2):** `psel = 1`, `penable = 1`; held stable until `pready = 1`.
- **Completion:** Transfer completes on the rising edge of `clk` when `(psel && penable && pready)`.

## 3. Clock and Reset Requirements
- **Clock:** Single synchronous clock `clk` (rising-edge triggered).
- **Reset:** Active-low synchronous reset `rst_n` (`0` = reset, `1` = normal operation). Hold low for at least 2 clock cycles on startup.
- **Target Frequency:** **TBD** (50 MHz nominal proposed once FPGA board/part is selected).

## 4. DMA Separate Memory Access Interface
- DMA control/status registers (`0x0000_3000`) are accessed over the APB-like bus.
- Bulk memory-to-memory word transfers use a **separate DMA memory access interface** (exact protocol, arbitration, and burst behavior **TBD**).

## 5. Interrupt Signals
Active-high 1-bit output signals from `asic_top`:
- `irq_dma_done` — Asserted when DMA finishes or aborts with error (if `DMA_CTRL.irq_en = 1`)
- `irq_mpu_err` — Asserted when MPU blocks an unauthorized read/write
- `irq_spi` — Asserted when SPI transfer finishes
- `irq_i2c` — Asserted when I2C transaction completes or hits NACK error
- `irq_uart` — Asserted when UART RX byte is valid or TX finishes

## 6. Two-Layer Error Reporting
1. **Immediate Bus Error (`pslverr = 1` for 1 cycle on transfer completion):**
   - Write attempted to BootROM (RO)
   - Write attempted to a locked eFuse word
   - Access to an unmapped/out-of-range address (returns `0x0000_0000`)
   - Transaction blocked by MPU (denied write has no effect; denied read returns `0x0000_0000`)
2. **Sticky Module Status Bits:**
   - `EFUSE_STATUS.prog_err`
   - `MPU_VIOL_STATUS.viol_detected` + `MPU_VIOL_ADDR`
   - `DMA_STATUS.err` (zero-length, unaligned, out-of-bounds, or MPU-denied transfer)
   - `I2C_STATUS.nack_err`
   - `UART_STATUS.frame_err`

## 7. Remaining TBD Decisions
1. Target FPGA device/board and clock frequency (proposed 50 MHz).
2. Python automation interface to Verilator RTL (cocotb vs. C++ harness vs. log parsing).
3. Interrupt trigger style: level-triggered (cleared by W1C) vs. 1-cycle pulse.
4. BootROM test memory `.hex` image source.
5. Peripheral optional modes (currently proposed: SPI Mode 0 8-bit, I2C 7-bit single-byte master, UART 8N1).
6. UVM simulator (Verilator vs. Questa/EDA Playground fallback).

## 8. Specification Inconsistencies & Open Questions (Flagged for Joint Review)
- **Address map change:** Earlier DMA example used `0x4001_0000`; latest specification uses `0x0000_3000`. Using the latest map provisionally—confirm replacement.
- **Clock/reset naming:** Earlier specification used `PCLK` and `PRESETn`; latest uses `clk` and `rst_n`. Using `clk` and `rst_n` provisionally.
- **Scratchpad SRAM (4 KB):** Currently listed as **PROPOSED**, not confirmed.
- **MPU permission registers:** Descriptions and exact region-boundary behavior need confirmation.
- **Interrupt style:** Level-triggered vs. 1-cycle pulse is still undecided.
- **eFuse lock persistence:** Behavioral model specifies locks last until reset—confirm whether this is the intended OTP simulation behavior.
