# SystemRDL Specifications — Planning Notes

## Architecture Rules
- **Single Source of Truth:** SystemRDL 2.0 files in `rdl/specs/` will serve as the single authoritative definition of the register map.
- **Per-Peripheral Structure:** Each peripheral (`efuse`, `mpu`, `dma`, `spi`, `i2c`, `uart`) will have its own register specification file.
- **Automated Artifact Generation:** PeakRDL will compile these specifications into synchronized software-facing artifacts (`rdl/generated/cheader`, `rdl/generated/pyral`, `rdl/generated/uvm`, and `rdl/generated/regblock`).
- **Joint Approval Gate:** Register definitions will only be finalized after joint hardware/software approval.

> **Status:** Planning phase only. No `.rdl` files are implemented on Day 2.
