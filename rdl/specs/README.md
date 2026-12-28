# SystemRDL Specifications — Planning Notes

## Purpose
- **Single Source of Truth:** SystemRDL 2.0 files in this directory will be the authoritative definition of the software-visible register map.
- **Per-Peripheral Organization:** Each peripheral (`efuse`, `dma`, `mem_prot`, `spi`, `i2c`, `uart`) will have a clearly organized `.rdl` specification included from a top-level SoC address-map file.
- **Automated Generation:** PeakRDL will compile these specifications into synchronized downstream artifacts under `rdl/generated/`:
  - `cheader/` — Bare-metal C headers & struct overlays
  - `regblock/` — Synthesizable SystemVerilog register blocks
  - `uvm/` — UVM Register Abstraction Layer (RAL)
  - `pyral/` — Python Register Access Layer (for bring-up CLI)
- **Approval Gate:** Only register definitions jointly reviewed and approved by hardware (Hitansh) and software will be promoted to final `.rdl` specifications.

> **Status:** Planning phase only. No final `.rdl` files are created yet.
