# Software & Verification Infrastructure — Day 1 Setup

## Environment & Tool Versions
| Tool | Status | Version | Notes |
| --- | --- | --- | --- |
| Ubuntu (WSL2) | Installed | 24.04.5 LTS | `noble` |
| GCC / G++ | Installed | 13.3.0 | |
| Python 3 / pip | Installed | 3.12.3 / pip 24.0 | Isolated venv at `.venv/` |
| CMake | Installed | 3.28.3 | Installed via `apt` |
| GNU Make | Installed | 4.3 | |
| Git | Installed | 2.43.0 | Branch `main` |
| VS Code | Connected | WSL remote | Accessible via `code` |
| systemrdl-compiler | Installed | 1.33.0 | Inside `.venv/` |
| PeakRDL | Installed | 1.5.0 | Inside `.venv/` (`cheader`, `regblock`, `uvm`, `html`, `ipxact`, `systemrdl`) |
| SystemC | Installed | 2.3.4-3build1 | `libsystemc` and `libsystemc-dev` via `apt` |
| Renode | Pending | Not installed | Needs installation before Week 2 virtual platform work |

## Software Directory Structure
## Installation Issues & Outstanding Dependencies
- **Renode**: Not currently installed in WSL2.
- **PeakRDL-PyRAL**: Not included in the base `peakrdl` metapackage; to be installed/configured when writing the Layer 1 register pipeline.
- **RISC-V bare-metal toolchain / Verilator DPI-C glue / PyFTDI**: Pending later phases.
