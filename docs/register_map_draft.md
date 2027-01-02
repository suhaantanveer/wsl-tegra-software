# Register Map Draft — Day 2 (Revised)

> **Status: `PROPOSED — NOT YET FROZEN` (ALL OFFSETS, RESET VALUES, AND BEHAVIORS ARE PROVISIONAL)**  
> Sourced from Hitansh's Day 2 specification. Unconfirmed reset values, field behaviors, and status-clearing mechanisms are marked **`PROVISIONAL`** or **`TBD`** and will not be promoted to final SystemRDL until jointly approved by Hitansh (hardware) and Suhaan (software).  
> **Access Legend:** `RO` = Read-Only, `RW` = Read/Write, `W1S` = Write-1-to-Set, `W1C` = Write-1-to-Clear

---

## 1. Proposed Address Map (4 KB Windows — `PROVISIONAL`)
| Peripheral | Base Address | Address Range | Access | Status |
| :--- | :--- | :--- | :--- | :--- |
| BootROM | `0x0000_0000` | `0x0000_0000` – `0x0000_0FFF` | RO | `PROVISIONAL` (first 256 words / 1 KB active) |
| eFuse | `0x0000_1000` | `0x0000_1000` – `0x0000_1FFF` | RO / OTP | `PROVISIONAL` |
| MPU | `0x0000_2000` | `0x0000_2000` – `0x0000_2FFF` | RW | `PROVISIONAL` |
| DMA | `0x0000_3000` | `0x0000_3000` – `0x0000_3FFF` | RW | `PROVISIONAL` *(was `0x4001_0000` earlier)* |
| SPI | `0x0000_4000` | `0x0000_4000` – `0x0000_4FFF` | RW | `PROVISIONAL` |
| I2C | `0x0000_5000` | `0x0000_5000` – `0x0000_5FFF` | RW | `PROVISIONAL` |
| UART | `0x0000_6000` | `0x0000_6000` – `0x0000_6FFF` | RW | `PROVISIONAL` |
| Scratchpad SRAM | `0x0001_0000` | `0x0001_0000` – `0x0001_0FFF` | RW | `PROVISIONAL` (low RW, high protected for MPU) |
| Unmapped | — | All other addresses | — | Returns `0x0000_0000`, `pslverr = 1` (`PROVISIONAL`) |

---

## 2. BootROM (`0x0000_0000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x000`–`0x3FC` | `ROM_WORD[0..255]` | RO | Preloaded | 256×32-bit words. Writes ignored + `pslverr = 1` (`PROVISIONAL`). |

---

## 3. eFuse (`0x0000_1000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `EFUSE_DATA0` | RW* | `0x0000_0000` | Config word 0 (`*RO` once `EFUSE_LOCK[0] = 1`) |
| `0x04` | `EFUSE_DATA1` | RW* | `0x0000_0000` | Config word 1 (`*RO` once `EFUSE_LOCK[1] = 1`) |
| `0x08` | `EFUSE_DATA2` | RW* | `0x0000_0000` | Config word 2 (`*RO` once `EFUSE_LOCK[2] = 1`) |
| `0x0C` | `EFUSE_DATA3` | RW* | `0x0000_0000` | Config word 3 (`*RO` once `EFUSE_LOCK[3] = 1`) |
| `0x10` | `EFUSE_LOCK` | W1S | `0x0000_0000` | `[3:0]` lock `DATA0..3`. **TBD:** Clears on reset—confirm if intentional for behavioral OTP model. |
| `0x14` | `EFUSE_STATUS` | RO | `0x0000_0000` | `[0]` `prog_err` (sticky error on locked write). **TBD:** Clear mechanism undefined (W1C vs. reset-only). |

---

## 4. Memory Protection Unit — MPU (`0x0000_2000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `MPU_CTRL` | RW | `0x0000_0001` | `[0]` `enable` (`1` = enabled). **TBD:** Confirm which bus masters are checked (CPU/APB only, DMA, or both). |
| `0x04` | `MPU_REGION0_PERM` | RW | `0x0000_0001` | BootROM: `[0]` = R (`1`), `[1]` = W (`0`). **TBD:** Confirm exact boundary (`0x0000_0000`–`0x0000_03FF` vs. `0x0FFF`). |
| `0x08` | `MPU_REGION1_PERM` | RW | `0x0000_0003` | SRAM low (`0x0001_0000`–`0x0001_07FF`): `[0]` = R (`1`), `[1]` = W (`1`). **TBD:** Confirm boundary & master scope. |
| `0x0C` | `MPU_REGION2_PERM` | RW | `0x0000_0001` | SRAM high (`0x0001_0800`–`0x0001_0FFF`): `[0]` = R (`1`), `[1]` = W (`0`). **TBD:** Confirm boundary & master scope. |
| `0x10` | `MPU_VIOL_STATUS` | RO/W1C | `0x0000_0000` | `[0]` `viol_detected` (write 1 to clear — `PROVISIONAL`) |
| `0x14` | `MPU_VIOL_ADDR` | RO | `0x0000_0000` | Captures address of last blocked access (`PROVISIONAL`) |

---

## 5. DMA Controller (`0x0000_3000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `DMA_SRC_ADDR` | RW | `0x0000_0000` | Source address (word-aligned) |
| `0x04` | `DMA_DST_ADDR` | RW | `0x0000_0000` | Destination address (word-aligned) |
| `0x08` | `DMA_LENGTH` | RW | `0x0000_0000` | Transfer count in 32-bit words |
| `0x0C` | `DMA_CTRL` | RW | `0x0000_0000` | `[0]` `start` (self-clearing — `PROVISIONAL`), `[1]` `irq_en` |
| `0x10` | `DMA_STATUS` | RO/W1C | `0x0000_0000` | `[0]` `busy` (RO), `[1]` `done` (W1C), `[2]` `err` (W1C) (`PROVISIONAL`) |

---

## 6. SPI Controller (`0x0000_4000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `SPI_CTRL` | RW | `0x0000_0000` | `[0]` `start`, `[1]` `cpol`, `[2]` `cpha` |
| `0x04` | `SPI_STATUS` | RO | `0x0000_0000` | `[0]` `busy`, `[1]` `done`. **TBD:** Clear mechanism for `done` undefined (W1C vs. auto-clear on next `start` vs. read-clear). |
| `0x08` | `SPI_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x0C` | `SPI_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte |
| `0x10` | `SPI_CLK_DIV` | RW | `0x0000_0004` | SCLK divider |

---

## 7. I2C Controller (`0x0000_5000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `I2C_CTRL` | RW | `0x0000_0000` | `[0]` `start`, `[1]` `rw` (`0` = Write, `1` = Read) |
| `0x04` | `I2C_STATUS` | RO | `0x0000_0000` | `[0]` `busy`, `[1]` `done`, `[2]` `nack_err`. **TBD:** Clear behavior for `done` and `nack_err` undefined. |
| `0x08` | `I2C_SLAVE_ADDR` | RW | `0x0000_0000` | `[6:0]` 7-bit slave address |
| `0x0C` | `I2C_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x10` | `I2C_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte |
| `0x14` | `I2C_CLK_DIV` | RW | `0x0000_0010` | SCL divider |

---

## 8. UART Controller (`0x0000_6000`)
| Offset | Register | Access | Reset (`PROVISIONAL`) | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `UART_CTRL` | RW | `0x0000_0000` | `[0]` `tx_start`, `[1]` `rx_en`, `[2]` `loopback_en` |
| `0x04` | `UART_STATUS` | RO | `0x0000_0000` | `[0]` `tx_busy`, `[1]` `rx_valid`, `[2]` `frame_err`. **TBD:** Define how `rx_valid` is cleared (read of `UART_RX_DATA` vs. W1C) and how `frame_err` is cleared. |
| `0x08` | `UART_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x0C` | `UART_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte. **TBD:** Confirm whether reading this register pops/clears `UART_STATUS.rx_valid`. |
| `0x10` | `UART_BAUD_DIV` | RW | `0x0000_0010` | Clocks per bit |

---

## 9. Interrupt Enable / Status / Clear Matrix (`TBD`)
| Interrupt Output | Source | Enable Register | Status Bit | Clear Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| `irq_dma_done` | DMA | `DMA_CTRL.irq_en` (`PROVISIONAL`) | `DMA_STATUS.done` / `err` | W1C (`PROVISIONAL`) |
| `irq_mpu_err` | MPU | **TBD** (none defined yet) | `MPU_VIOL_STATUS.viol_detected` | W1C (`PROVISIONAL`) |
| `irq_spi` | SPI | **TBD** (none defined yet) | `SPI_STATUS.done` | **TBD** |
| `irq_i2c` | I2C | **TBD** (none defined yet) | `I2C_STATUS.done` / `nack_err` | **TBD** |
| `irq_uart` | UART | **TBD** (none defined yet) | `UART_STATUS.rx_valid` / `tx_busy` | **TBD** |

---

## 10. Open Issues Requiring Hardware Confirmation Before Freeze
1. **eFuse lock persistence:** Confirm whether `EFUSE_LOCK` clearing on reset is intentional for the behavioral OTP model.
2. **eFuse sticky error:** Define how `EFUSE_STATUS.prog_err` is cleared (W1C vs. reset-only).
3. **SPI `done` clearing:** Define how `SPI_STATUS.done` is cleared.
4. **I2C `done` & `nack_err` clearing:** Define status-clearing behavior.
5. **UART `rx_valid` consumption:** Define whether reading `UART_RX_DATA` clears `rx_valid` (and how `frame_err` clears).
6. **Interrupt registers:** Define enable, status, and clear mechanisms for `irq_mpu_err`, `irq_spi`, `irq_i2c`, and `irq_uart`.
7. **MPU scope & boundaries:** Confirm exact address-range boundaries for `REGION0..2` and which bus masters (APB/CPU vs. DMA) are checked.
8. **Provisional reset values:** All reset values above are provisional until explicitly approved by Hitansh.
