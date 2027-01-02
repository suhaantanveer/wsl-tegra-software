# Register Map Draft — Day 2

> **Status: `PROPOSED — NOT YET FROZEN`**  
> Sourced from Hitansh's Day 2 specification. Do not freeze into final SystemRDL until the inconsistencies listed in `docs/hardware_software_interface.md` (Section 8) are jointly resolved.  
> **Access Legend:** `RO` = Read-Only, `RW` = Read/Write, `W1S` = Write-1-to-Set, `W1C` = Write-1-to-Clear

## 1. Proposed Address Map (4 KB Windows)
| Peripheral | Base Address | Address Range | Access | Status |
| :--- | :--- | :--- | :--- | :--- |
| BootROM | `0x0000_0000` | `0x0000_0000` – `0x0000_0FFF` | RO | PROPOSED (first 256 words / 1 KB active) |
| eFuse | `0x0000_1000` | `0x0000_1000` – `0x0000_1FFF` | RO / OTP | PROPOSED |
| MPU | `0x0000_2000` | `0x0000_2000` – `0x0000_2FFF` | RW | PROPOSED |
| DMA | `0x0000_3000` | `0x0000_3000` – `0x0000_3FFF` | RW | PROPOSED *(was `0x4001_0000` earlier)* |
| SPI | `0x0000_4000` | `0x0000_4000` – `0x0000_4FFF` | RW | PROPOSED |
| I2C | `0x0000_5000` | `0x0000_5000` – `0x0000_5FFF` | RW | PROPOSED |
| UART | `0x0000_6000` | `0x0000_6000` – `0x0000_6FFF` | RW | PROPOSED |
| Scratchpad SRAM | `0x0001_0000` | `0x0001_0000` – `0x0001_0FFF` | RW | PROPOSED (low RW, high protected for MPU) |
| Unmapped | — | All other addresses | — | Returns `0x0000_0000`, `pslverr = 1` |

---

## 2. BootROM (`0x0000_0000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x000`–`0x3FC` | `ROM_WORD[0..255]` | RO | Preloaded | 256×32-bit words. Writes ignored + `pslverr = 1`. |

---

## 3. eFuse (`0x0000_1000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `EFUSE_DATA0` | RW* | `0x0000_0000` | Config word 0 (`*RO` once `EFUSE_LOCK[0] = 1`) |
| `0x04` | `EFUSE_DATA1` | RW* | `0x0000_0000` | Config word 1 (`*RO` once `EFUSE_LOCK[1] = 1`) |
| `0x08` | `EFUSE_DATA2` | RW* | `0x0000_0000` | Config word 2 (`*RO` once `EFUSE_LOCK[2] = 1`) |
| `0x0C` | `EFUSE_DATA3` | RW* | `0x0000_0000` | Config word 3 (`*RO` once `EFUSE_LOCK[3] = 1`) |
| `0x10` | `EFUSE_LOCK` | W1S | `0x0000_0000` | `[3:0]` permanently lock `DATA0..3` until reset |
| `0x14` | `EFUSE_STATUS` | RO | `0x0000_0000` | `[0]` `prog_err` (sticky error on locked write attempt) |

---

## 4. Memory Protection Unit — MPU (`0x0000_2000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `MPU_CTRL` | RW | `0x0000_0001` | `[0]` `enable` (`1` = enabled) |
| `0x04` | `MPU_REGION0_PERM` | RW | `0x0000_0001` | BootROM: `[0]` = R (`1`), `[1]` = W (`0`) |
| `0x08` | `MPU_REGION1_PERM` | RW | `0x0000_0003` | SRAM low (`0x10000`–`0x107FF`): `[0]` = R (`1`), `[1]` = W (`1`) |
| `0x0C` | `MPU_REGION2_PERM` | RW | `0x0000_0001` | SRAM high (`0x10800`–`0x10FFF`): `[0]` = R (`1`), `[1]` = W (`0`) |
| `0x10` | `MPU_VIOL_STATUS` | RO/W1C | `0x0000_0000` | `[0]` `viol_detected` (write 1 to clear) |
| `0x14` | `MPU_VIOL_ADDR` | RO | `0x0000_0000` | Captures address of last blocked access |

---

## 5. DMA Controller (`0x0000_3000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `DMA_SRC_ADDR` | RW | `0x0000_0000` | Source address (word-aligned) |
| `0x04` | `DMA_DST_ADDR` | RW | `0x0000_0000` | Destination address (word-aligned) |
| `0x08` | `DMA_LENGTH` | RW | `0x0000_0000` | Transfer count in 32-bit words |
| `0x0C` | `DMA_CTRL` | RW | `0x0000_0000` | `[0]` `start` (self-clearing), `[1]` `irq_en` |
| `0x10` | `DMA_STATUS` | RO/W1C | `0x0000_0000` | `[0]` `busy` (RO), `[1]` `done` (W1C), `[2]` `err` (W1C) |

---

## 6. SPI Controller (`0x0000_4000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `SPI_CTRL` | RW | `0x0000_0000` | `[0]` `start`, `[1]` `cpol`, `[2]` `cpha` |
| `0x04` | `SPI_STATUS` | RO | `0x0000_0000` | `[0]` `busy`, `[1]` `done` |
| `0x08` | `SPI_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x0C` | `SPI_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte |
| `0x10` | `SPI_CLK_DIV` | RW | `0x0000_0004` | SCLK divider |

---

## 7. I2C Controller (`0x0000_5000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `I2C_CTRL` | RW | `0x0000_0000` | `[0]` `start`, `[1]` `rw` (`0` = Write, `1` = Read) |
| `0x04` | `I2C_STATUS` | RO | `0x0000_0000` | `[0]` `busy`, `[1]` `done`, `[2]` `nack_err` |
| `0x08` | `I2C_SLAVE_ADDR` | RW | `0x0000_0000` | `[6:0]` 7-bit slave address |
| `0x0C` | `I2C_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x10` | `I2C_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte |
| `0x14` | `I2C_CLK_DIV` | RW | `0x0000_0010` | SCL divider |

---

## 8. UART Controller (`0x0000_6000`)
| Offset | Register | Access | Reset | Fields / Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `UART_CTRL` | RW | `0x0000_0000` | `[0]` `tx_start`, `[1]` `rx_en`, `[2]` `loopback_en` |
| `0x04` | `UART_STATUS` | RO | `0x0000_0000` | `[0]` `tx_busy`, `[1]` `rx_valid`, `[2]` `frame_err` |
| `0x08` | `UART_TX_DATA` | RW | `0x0000_0000` | `[7:0]` TX byte |
| `0x0C` | `UART_RX_DATA` | RO | `0x0000_0000` | `[7:0]` RX byte |
| `0x10` | `UART_BAUD_DIV` | RW | `0x0000_0010` | Clocks per bit |
