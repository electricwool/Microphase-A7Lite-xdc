# MicroPhase A7-Lite Master XDC Constraints (`XC7A35T` / `XC7A100T-2FGG484`)

Hardware-verified Vivado master constraints file (`.xdc`) for the **MicroPhase A7-Lite** Artix-7 FPGA development board (`xc7a35tfgg484-2` and `xc7a100tfgg484-2`).

> **Why this repo exists:** Several public A7-Lite XDC files contain incorrect pin assignments for Gigabit Ethernet (`RTL8211E`/`RTL8211F`), HDMI auxiliary pins (`SCL`/`SDA`/`HPDN`), QSPI Flash `CS`, on-board EEPROM I2C, and MicroSD data lines. Every pin in [`a7lite_master_verified.xdc`](a7lite_master_verified.xdc) has been cross-checked against the official A7-Lite schematic, the [MicroPhase A7-Lite Reference Manual](https://fpga-docs.microphase.cn/en/latest/DEV_BOARD/A7-LITE/A7-Lite_Reference_Manual.html), and **definitively proven on physical hardware** with:
> - **[Microphase-A7lite-HDMIETHERNETTEST](https://github.com/electricwool/Microphase-A7lite-HDMIETHERNETTEST)** — Proves the 50 MHz clock, reset, user LEDs, CH340E UART, 1000BASE-T RGMII + MDIO Ethernet (DHCP + HTTP server), and HDMI `TMDS_33` video + 48 kHz LPCM audio pins.
> - **[Microphase-A7lite-RAMTEST](https://github.com/electricwool/Microphase-A7lite-RAMTEST)** — Proves the 50 MHz clock, reset, CH340E UART, and full 512 MB DDR3 (`MT41K256M16`) MIG pinout across full-memory pattern sweeps.

---

## Supported FPGA Boards & Parts

| Variant | FPGA Part | Package | Notes |
|---|---|---|---|
| **MicroPhase A7-Lite 35T** | `xc7a35tfgg484-2` | FGG484 | Pin-compatible with 100T |
| **MicroPhase A7-Lite 100T** | `xc7a100tfgg484-2` | FGG484 | Tested on hardware (DDR3, RGMII, HDMI, UART) |

---

## Verified On-Board Peripherals

- **System Clock**: 50 MHz active crystal oscillator (`CLK_50M` on `J19`, Bank 15, `LVCMOS33`)
- **Reset & User Keys**: Active-low reset `K3` (`RESET` on `L18`), `KEY1` (`AA1`), `KEY2` (`W1`) with `PULLUP true`
- **User LEDs**: 2× active-low LEDs (`LED1` on `M18`, `LED2` on `N18`)
- **USB-UART (CH340E)**: `UART_TX` (`V2`), `UART_RX` (`U2`)
- **Gigabit Ethernet RGMII + MDIO (`RTL8211E`/`RTL8211F`, PHYAD `001`)**:
  - TX: `ETH_TXD0..3` (`K16, L15, L13, M13`), `ETH_TXCK` (`K17`), `ETH_TXCTL` (`N20`) — `LVCMOS33`, `SLEW FAST`
  - RX: `ETH_RXD0..3` (`L14, M15, L16, M16`), `ETH_RXCK` (`K18`), `ETH_RXCTL` (`K19`) — `LVCMOS33`
  - Management: `ETH_MDC` (`M22`), `ETH_MDIO` (`M20`, `PULLUP true`), `ETH_nRST` (`N22`)
  - *Hardware note*: On-board straps set `TXDLY=0` and `RXDLY=0`; use `IDELAYE2` (~2 ns) on RGMII RX and enable `TXDLY` via MDIO (or 90°-shifted `TXCK`) for 1000BASE-T.
- **HDMI TX (`J5`, Bank 15)**:
  - TMDS (`TMDS_33`): `HDMI1_CLK_P/N` (`L19/L20`), `HDMI1_D0_P/N` (`K21/K22`), `HDMI1_D1_P/N` (`J20/J21`), `HDMI1_D2_P/N` (`G17/G18`)
  - Aux (`LVCMOS33`, `PULLUP true`): `HDMI1_I2C_SCL` (`J14`), `HDMI1_I2C_SDA` (`H14`), `HDMI1_HPDN` (`H15`)
- **DDR3 SDRAM (`MT41K256M16`, 512 MB, 16-bit, Bank 35, `SSTL15` / `DIFF_SSTL15`)**:
  - Full `DDR3_A0..14`, `BA0..2`, `nCAS/nRAS/nWE`, `CKE`, `ODT`, `nRST`, `CK_P/N`, `D0..15`, `DM0..1`, `DQS_P/N0..1` pinout (`DDR3_nCS` is tied low on-board and not routed from the FPGA)
- **QSPI Flash (`IS25LP128F`, 128 Mbit)**:
  - `QSPI_CS` (`T19`), `QSPI_DQ0..3` (`P22, R22, P21, R21`)
  - *Note*: `QSPI_CLK` (`L12`) is the dedicated `CCLK_0` pin in Bank 0; omit `QSPI_CLK` from top-level ports and drive it via `STARTUPE2` (`USRCCLKO`) in user mode.
- **EEPROM I2C**: `EEPROM_I2C_SCL` (`J22`), `EEPROM_I2C_SDA` (`H22`)
- **MicroSD**: `SD_CLK` (`U7`), `SD_CMD` (`AA8`), `SD_DATA0..3` (`W9, Y9, Y7, Y8`)
- **Expansion Headers (`JP1` & `JP2`, 2×50-pin, 2.54 mm pitch)**:
  - `JP1` (`GPIO1_0P..21N`, Bank 16): 44 user I/Os with commented `JP1_PIN*` aliases and non-GPIO power/GND pins (`VCC_5V`, `VCC_3V3`, `VCCIO_A`, `GND`). Default `VCCIO_A` is `3.3 V` (`LVCMOS33`).
  - `JP2` (`GPIO2_0P..21N`, 3.3 V): 44 user I/Os with commented `JP2_PIN*` aliases and non-GPIO power/GND/NC pins (`VCC_5V`, `VCC_3V3`, `NC`, `GND`).

---

## Key Corrections vs. Common Outdated A7-Lite XDCs

| Signal(s) | Common Incorrect Pin(s) | Verified Pin(s) |
|---|---|---|
| `QSPI_CS` | `P20` | **`T19`** |
| `HDMI1_I2C_SCL` / `SDA` / `HPDN` | `H13` / `G13` / `J15` | **`J14` / `H14` / `H15`** |
| `EEPROM_I2C_SCL` / `SDA` | `H15` / `H17` | **`J22` / `H22`** |
| `SD_DATA0..3` | `Y7, W9, Y8, AB8` | **`W9, Y9, Y7, Y8`** |
| `ETH_TXD0..3` / `TXCK` / `TXCTL` | `L16, L14, M13, K14` / `L13` / `N19` | **`K16, L15, L13, M13` / `K17` / `N20`** |
| `ETH_RXD0..3` / `RXCK` / `RXCTL` | `J17, K16, L15, M15` / `H19` / `K18` | **`L14, M15, L16, M16` / `K18` / `K19`** |
| `ETH_MDC` / `MDIO` / `nRST` | `N22` / `N20` / `L20` | **`M22` / `M20` / `N22`** |

---

## How to Use in Vivado

1. Download or copy [`a7lite_master_verified.xdc`](a7lite_master_verified.xdc) into your Vivado project's constraints (`constrs_1`) fileset.
2. Uncomment **only** the ports used in your top-level RTL or Block Design wrapper.
3. Rename ports if your top-level uses custom names (e.g., `sys_clk_i`, `eth_txc`, or `JP1_PIN*` / `JP2_PIN*` aliases listed in comments).
4. For **DDR3** designs using Xilinx MIG 7-Series, import the DDR3 pinout through MIG rather than uncommenting `DDR3_*` in the top-level XDC.

---

## Keywords

MicroPhase A7-Lite XDC, A7 Lite Vivado constraints, XC7A100T-2FGG484 XDC, XC7A35T-2FGG484 XDC, MicroPhase A7-Lite RTL8211E RGMII pinout, MicroPhase A7-Lite HDMI TMDS pinout, MicroPhase A7-Lite DDR3 MT41K256M16 MIG pinout, MicroPhase A7-Lite JP1 JP2 GPIO pinout.
