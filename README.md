# Game Boy and Game Boy Color core for Analogue Pocket

This core is a fork of [budude2/openfpga-GBC](https://github.com/budude2/openfpga-GBC).
budude2 ported the core from the [MiSTer Game Boy core](https://github.com/MiSTer-devel/Gameboy_MiSTer).

This fork installs as two cores:

* `groucho.GBC`: Game Boy Color
* `groucho.GB`: Game Boy

Each core has a different bitstream, platform, menu and BIOS file.

## Changes in this fork

### 1. Ultrasonic Filter (new)

**Problem.**
Some games make a sound channel silent with an unusual procedure.
The game does not stop the channel.
The game sets the channel to the highest frequency ($7FF).
These games are examples:

* Trade & Battle Card Hero: static noise during the intro. The intro must be silent.
* Final Fantasy Adventure: a buzz in silent parts (upstream issue #31).

**Cause.**
At frequency $7FF, channel 1 makes a 131 kHz tone.
Channel 3 makes a 65.5 kHz tone.
On a real Game Boy, these tones are out of the range of human hearing.
The analog output of the Game Boy removes them.
In the core, the tones go into the digital output.
When the core converts the output to 48 kHz, the tones change into audible static.

In Trade & Battle Card Hero, the sound driver (ROM bank $70) starts all four channels at power-on.
Then it sets channels 1, 2 and 3 to $7FF.
It also sets the wave channel volume to 100 %.
The channels stay in this condition for the full intro (approximately 6 seconds).

**Fix.**
When the tone of a channel is more than approximately 20 kHz, the channel sends its average level to the output.
The channel does not send the tone.
After its analog output, a real Game Boy also gives only the average level.

| Channel | The filter operates at |
|---|---|
| 1 and 2 (square) | $7FA and higher (21.8 kHz and higher) |
| 3 (wave) | $7FD and higher (21.8 kHz and higher) |
| 4 (noise) | No change |

The filter does not change audible sound.
In a simulation test, audible tones gave identical output with the filter on and off.
On the Pocket, the intro of Trade & Battle Card Hero is silent with the filter on.

Menu setting: **Ultrasonic Filter**. Default: **On**.

### 2. Margin (new)

On the original Game Boy and the Game Boy Pocket, the screen has a margin around the image.
The margin has the same color as the lightest shade of the screen.
Many games put text at the edge of the image, because the margin gave space around the text.
At 10x, the image fills the screen of the Pocket, and there is no margin.

When you set **Margin** to White, Grey or Black:

* The core adds a border around the image: 20 pixels on the left and right, and 18 pixels on the top and bottom.
* The Pocket shows the image at 8x (1280 x 1152) instead of 10x.
* The image and the border fill the full screen (1600 x 1440).

The border color comes from the palette:

| Option | Game Boy mode | Game Boy Color mode |
|---|---|---|
| White | Lightest shade (as on a real Game Boy) | White |
| Grey | Light grey shade | Grey |
| Black | Darkest shade | Black |

On a real Game Boy Color, the margin is dark. Use Black to get a similar look.

Display modes also apply to the border.
When **Enable Border** (Super Game Boy) is On, the core shows the Super Game Boy border and not the margin.

The margin uses 8x and not 9x. At 9x, the image does not fill the screen. Some display modes (for example, the DMG modes) then show a vertical line in the middle of the screen. At 8x, the image fills the screen and the display modes show correctly.

The idea comes from u/blickblocks on r/AnaloguePocket.

Menu setting: **Margin**. Default: **Off**.

### 3. Color Correction (replaces "Original Colors")

The upstream setting "Original Colors" had a confusing name.
When you selected it, the core showed the raw RGB colors of the game.
This fork replaces it with **Color Correction**:

* **On** (default): The colors look like the screen of a real Game Boy Color.
* **Off**: The core shows the raw RGB colors. These colors are brighter and more saturated.

This setting is only in the GBC core.
It applies only to games in Game Boy Color mode.

### 4. Tear repair after fast-forward

**Problem.**
After fast-forward, a tear line can stay on the screen. The tear line goes away only when the game turns the LCD off and on (for example, at a change of room).

**Cause.**
The core writes each frame into one buffer. The Pocket video output reads the same buffer at the same time.
This is safe only when the output frame starts at the same time as the Game Boy frame.
Fast-forward, a pause and a Memory load move the Game Boy frame. The core aligned the frames again only for some positions.

**Fix.**
At each Game Boy frame start, the core makes sure that the output frame is aligned.
If it is not aligned, the output waits in its blank lines until the next Game Boy frame starts.
The tear goes away in one or two frames. You can see one repeated frame.
During fast-forward, the core does not do this check.

### 5. Changes from arzacore

These changes come from [arzacore](https://github.com/arzafran/arzacore):

* **Mapper Override** (upstream #55): Select the mapper for unlicensed cartridges that the core cannot identify. The options are Auto, Wisdom Tree and Mani161. Use Auto for all other games.
* **FF Speed** (upstream #13): Select the fast-forward speed. The options are 2x, 4x and Max.
* **Autofire** (upstream #67): Select Off, A, B or A + B. When you hold a selected button, the core presses and releases it approximately 15 times each second. This applies only to player 1.
* Screen tear after fast-forward is repaired (upstream #11).
* **No Audio Pops** is now On by default (upstream #60).
* The cartridge slot power stays on. This repairs link-cable trade, which version 1.4.0 broke (upstream #89).

## Installation

1. Get the GBC and GB packages. You can also build them (refer to "Build the core").
2. Copy the `Assets`, `Cores` and `Platforms` folders to the root of the SD card. Merge them with the folders on the SD card.
3. Put the GBC BIOS in `/Assets/gbc/common`. Use the name `gbc_bios.bin`.
4. Put the GB BIOS in `/Assets/gb/common`. Use the name `gb_bios.bin`.
5. Put the SGB BIOS in `/Assets/gb/common`. Use the name `sgb_boot.bin`.

**NOTE:** The cores have new names. If `budude2.GBC` or `budude2.GB` is on the SD card, the Pocket also shows those cores. The menu settings of the groucho cores start at their default values.

## Usage

1. Put Game Boy Color ROMs in `/Assets/gbc/common`.
2. Put Game Boy ROMs in `/Assets/gb/common`.

## Menu settings

| Setting | Core | Default | Function |
|---|---|---|---|
| Reset core | GBC, GB | - | Resets the core. |
| Enable GBA | GBC | Off | Runs the game as on a Game Boy Advance. Some games have more content on a GBA. A change resets the core. |
| Enable SGB | GB | Off | Runs the game in Super Game Boy mode. A change resets the core. |
| Mapper Override | GBC, GB | Auto | Selects the mapper for unlicensed cartridges. A change resets the core. |
| Color Correction | GBC | On | On: the colors look like a real Game Boy Color screen. Off: raw RGB colors. |
| Margin | GBC, GB | Off | Adds a margin around the image: Off, White, Grey or Black. The image is 8x instead of 10x. |
| Enable Border | GB | On | Shows the Super Game Boy border. |
| Custom Palette | GB | Auto | Selects when the core uses a custom palette: Off, Auto or Force. |
| Enable Rumble | GBC, GB | On | Uses the rumble motor for games that support it. |
| Enable FF | GBC, GB | On | Enables fast-forward. |
| Enable FF Sound | GBC, GB | Off | Plays sound during fast-forward. |
| No Audio Pops | GBC, GB | On | Prevents a pop when a game turns a channel on or off. Some sounds can be less accurate. |
| FF Speed | GBC, GB | 4x | Selects the fast-forward speed: 2x, 4x or Max. |
| Autofire | GBC, GB | Off | Repeats the selected buttons when you hold them: Off, A, B or A + B. |
| Ultrasonic Filter | GBC, GB | On | Removes static from channels that a game sets to an ultrasonic frequency. |

## Build the core

You need:

* Docker
* The Quartus Prime Lite 21.1.1 image `ghcr.io/drizzt/quartus`

On a Mac with Apple silicon, Docker runs this image with x86 emulation.
Each core has its own bitstream. Build the GBC core and the GB core separately.
Each build takes approximately 5 minutes.

**CAUTION:** Do not use the full flow (`quartus_sh --flow compile`) with emulation. The project uses all processors. With emulation, parallel synthesis can stop and not continue. Use the procedure that follows.

1. Go to the root of the repository.
2. Compile the GBC core:

   ```sh
   docker run --rm --platform linux/amd64 -v "$PWD:/build" -w /build/src \
     ghcr.io/drizzt/quartus@sha256:b5b0f0b7af271a0b9e9adc0cad59ff773d8690742a1426500fd71056d2c09787 \
     bash -c 'set -e
       quartus_sh -t apf/build_id_gen.tcl
       quartus_map --parallel=1 ap_core -c ap_core
       quartus_fit --parallel=4 ap_core -c ap_core
       quartus_asm ap_core -c ap_core
       quartus_sta --parallel=4 ap_core -c ap_core'
   ```

3. Open `src/output_files/ap_core.sta.summary`. Make sure that no slack value is negative.
4. Reverse the bit order of the bitstream. Write the result to the GBC core:

   ```sh
   python3 -c "
   rev = bytes(int(f'{b:08b}'[::-1], 2) for b in range(256))
   data = open('src/output_files/ap_core.rbf', 'rb').read().translate(rev)
   open('pkg/gbc/Cores/groucho.GBC/gbc.rbf_r', 'wb').write(data)
   "
   ```

5. Compile the GB core. Use the command in step 2, but change the `quartus_map` line to this line:

   ```sh
   quartus_map --parallel=1 --verilog_macro="isgbc=0" ap_core -c ap_core
   ```

6. Do step 3 again.
7. Reverse the bit order of the bitstream. Write the result to the GB core:

   ```sh
   python3 -c "
   rev = bytes(int(f'{b:08b}'[::-1], 2) for b in range(256))
   data = open('src/output_files/ap_core.rbf', 'rb').read().translate(rev)
   open('pkg/gb/Cores/groucho.GB/gb.rbf_r', 'wb').write(data)
   "
   ```

   **CAUTION:** Do not put the GBC bitstream in the GB core. The GB core does not operate with the GBC bitstream.

8. Quartus changes `src/ap_core.qsf` and `src/apf/build_id.mif`. Do not commit these changes. Discard them:

   ```sh
   git checkout -- src/ap_core.qsf src/apf/build_id.mif
   ```

9. The packages are the folders `pkg/gbc` and `pkg/gb`.

## Features

* Real-time clock
* Fast-forward
* Original Game Boy display modes
* Super Game Boy
* Custom borders (SGB)
* Custom palettes (SGB)
* GBA enhancement mode
* Save states and sleep
* External cartridges

## Report a problem

Report problems in the issues of this repository.

## Credits and license

* MiSTer Game Boy core: the MiSTer community
* Analogue Pocket port: budude2
* Mapper Override, FF Speed, Autofire, the tear repair and the link-cable repair: arzacore
* Margin idea: u/blickblocks
* Ultrasonic Filter, Margin, the frame alignment repair and this fork: groucho

The license is the GNU General Public License, version 3. Refer to [LICENSE](LICENSE).
