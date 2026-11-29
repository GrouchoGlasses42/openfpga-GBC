# Gameboy/Game Boy Color for Analogue Pocket
Ported from the original core developed at https://github.com/MiSTer-devel/Gameboy_MiSTer

**groucho fork** of [budude2/openfpga-GBC](https://github.com/budude2/openfpga-GBC), installed as `groucho.GBC` / `groucho.GB`. Changes:

* **Ultrasonic Filter** (default On): channels a game "mutes" by leaving them at an ultrasonic frequency (e.g. Trade & Battle Card Hero's intro, Final Fantasy Adventure, upstream #31) output their average level instead of aliasing into static.
* **Color Correction** (default On) replaces the inverted "Original Colors" option: On = GBC LCD look, Off = raw RGB.
* From [arzacore](https://github.com/arzafran/arzacore): mapper override (Wisdom Tree / Mani161), fast-forward speed, autofire A/B, tearing fix after fast-forward, No Audio Pops on by default, cart power fix for link-cable trading.

Please report any issues encountered to this repo. Issues will be upstreamed as necessary.

## Installation
To install the core, copy the `Assets`, `Cores`, and `Platform` folders over to the root of your SD card. Please note that Finder on macOS automatically _replaces_ folders, rather than merging them like Windows does, so you have to manually merge the folders.

Place the GBC bios in `/Assets/gbc/common` named "gbc_bios.bin", the GB bios in `/Assets/gb/common` named "gb_bios.bin", and the SGB bios in `/Assets/gb/common` named "sgb_boot.bin".


## Usage
ROMs should be placed in `/Assets/gbc/common`, and `/Assets/gb/common`

## Features

### Supported
* Real-Time Clock
* Fastforward
* Original Gameboy display modes
* Super Gameboy Emulation
* Custom Borders (SGB)
* Custom Palettes (SGB)
* Enhance GBA features
* Save States and Sleep
* External Cartridges

### In Progress
¯\\_(ツ)_/¯
