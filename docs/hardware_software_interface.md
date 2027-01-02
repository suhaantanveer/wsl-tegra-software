# Hardware/Software Interface Specification (Day 2 — Aligned to Hitansh Draft v1.0)

> **Status Legend:** `[CONFIRMED]` = Locked | `[PROPOSED]` = Ready to freeze by Day 3 | `[TBD]` = Open joint decision

## 1. Core Hardware Modules inside `asic_top`
- `[CONFIRMED]` **BootROM** — Read-only startup memory
- `[CONFIRMED]` **eFuse** — Behavioral OTP config & lock bits
- `[CONFIRMED]` **Memory Protection (MPU)** — Address-range read/write permission checker
- `[CONFIRMED]` **DMA Controller** — Automated memory-to-memory word transfer engine
- `[CONFIRMED]` **SPI Controller** — Serial peripheral interface
- `[CONFIRMED]` **I2C Controller** — Two-wire serial controller
- `[CONFIRMED]` **UART Controller** — Serial TX/RX and debug interface
- `[PROPOSED]` **Scratchpad SRAM (4 KB)** — Internal RAM split into low RW & high protected regions for DMA/MPU testing

## 2. Control Bus Protocol (`[PROPOSED]`)
- **Protocol:** Simple APB-like memory-mapped register interface
- **Data Width:** 32-bit (`[31:0]`), little-endian
- **Address Width:** 32-bit (`[31:0]`), byte-addressed, 4-byte word-aligned offsets (`0x00`, `0x04`, `0x08`...)
- **Clock:** Single synchronous clock `clk` (rising-edge triggered)
- **Reset:** Active-low synchronous reset `rst_n` (`0` = reset, `1` = normal; hold low ≥ 2 cycles)

### Bus Signals (`[PROPOSED]`)
| Signal | Width | Direction (relative to `asic_top`) | Purpose |
| :--- | :--- | :--- | :--- |
| `psel` | 1 | in | Transfer select |
| `penable` | 1 | in | High on 2nd (access) cycle |
| `pwrite` | 1 | in | `1` = Write, `0` = Read |
| `paddr` | 32 | in | Target byte address |
| `pwdata` | 32 | in | Write data |
| `prdata` | 32 | out | Read data |
| `pready` | 1 | out | Transfer complete (0-wait-state default) |
| `pslverr` | 1 | out | Transfer error |

### Timing Rule
- **Cycle 1 (Setup):** `psel=1`, `penable=0`; `paddr`/`pwrite`/`pwdata` valid.
- **Cycle 2 (Access):** `psel=1`, `penable=1`; held stable until `pready=1`.
- **Completion:** Rising `clk` edge when `(psel && penable && pready)`.

## 3. Interrupt Signals (`[PROPOSED]`)
Active-high 1-bit outputs from `asic_top`:
- `irq_dma_done` — DMA completes or aborts with error (if `DMA_CTRL.irq_en=1`)
- `irq_mpu_err` — MPU blocks an unauthorized read/write
- `irq_spi` — SPI transfer finishes
- `irq_i2c` — I2C transaction completes or hits NACK error
- `irq_uart` — UART RX byte valid or TX finishes
- `[TBD]` **Style:** Level-triggered (cleared by W1C) vs. 1-cycle pulse *(Software recommends **level-triggered + W1C** for reliable polling/ISR handling).*

## 4. Two-Layer Error & Status Reporting (`[PROPOSED]`)
1. **Immediate Bus Error (`pslverr=1` for 1 cycle on completion):**
   - Write to BootROM (RO)
   - Write to a locked eFuse word
   - Access to unmapped/out-of-range address (returns `0x0000_0000`)
   - Transaction blocked by MPU (write dropped; read returns `0x0000_0000`)
2. **Sticky Module Status Bits:**
   - `EFUSE_STATUS.prog_err`
   - `MPU_VIOL_STATUS.viol_detected` + `MPU_VIOL_ADDR`
   - `DMA_STATUS.err` (zero-length, unaligned, out-of-bounds, or MPU-denied)
   - `I2C_STATUS.nack_err`
   - `UART_STATUS.frame_err`

## 5. Software-Side Feedback on `[TBD]` Items
1. **Target FPGA / clock:** `[TBD]` (50 MHz nominal proposed; confirm board before synthesis).
2. **Python-to-Verilator bridge:** C++ harness / DPI-C or cocotb driving `asic_top`.
3. **Interrupt style:** Recommend **level-triggered**, cleared by W1C status register bits.
4. **BootROM image:** Agree on a standard `.hex` test pattern first, with an override path for custom firmware later.
5. **Peripheral scope:** SPI Mode 0 (8-bit), I2C 7-bit single-byte master, UART 8N1 is sufficient for Draft v1.0.
6. **UVM simulator:** Verilator primary, with C++ transactional scoreboard as reliable backup.
