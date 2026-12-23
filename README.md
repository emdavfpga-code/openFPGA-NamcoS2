# Namco System 2 for Analogue Pocket

Pocket port by EmDav. Namco System 2 Standard (C65) board RTL by kuzearcade. See the included license and third-party notices.

## Installation

Extract the release ZIP to the root of the microSD card. Place the packed .rom files in Assets/namcos2/common/. Launch the core and choose a game. Core Settings → Orientation lets you override the per-game default.

## Game entries

- Assault
- Bubble Trouble
- Burning Force
- Cosmo Gang the Video
- Dirt Fox
- Dragon Saber
- Final Lap 2
- Final Lap
- Finest Hour
- Four Trax
- Golly! Ghost!
- Kyuukai Douchuuki
- Marvel Land
- Mirai Ninja
- Ordyne
- Phelios
- Rolling Thunder 2
- Valkyrie no Densetsu (EN)
- Valkyrie no Densetsu

## Build

Open src/fpga/ap_core.qpf in Quartus Prime Lite 23.1 with Cyclone V support. After compilation, use src/tools/rbf_reverse.ps1 to convert the RBF for Pocket.

## Timing

All constrained checks passed across four analyzed timing models. Worst setup slack was +0.337 ns and worst hold slack was +0.095 ns. Quartus reported 4 unconstrained input ports and 23 unconstrained output ports.

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
