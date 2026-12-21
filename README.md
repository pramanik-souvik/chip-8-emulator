# CHIP-8 Emulator

> Forked from [JamesGriffin/CHIP-8-Emulator](https://github.com/JamesGriffin/CHIP-8-Emulator) by James Griffin. The original emulator, its ROM set and the Pong and Space Invaders screenshots come from that project. This fork reorganises the code for C++17, moves the SDL2 window and input handling into a separate `Display` class, builds with CMake through `pkg-config`, adds an interactive ROM picker and adds more ROMs.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![SDL2](https://img.shields.io/badge/SDL-2-1d4ed8)
![CMake](https://img.shields.io/badge/CMake-3.10%2B-064F8C?logo=cmake&logoColor=white)
![License](https://img.shields.io/badge/license-GPL--2.0-blue.svg)

An emulator for CHIP-8, the interpreted language Joseph Weisbecker designed in the mid-1970s for the COSMAC VIP and Telmac 1800. It runs the standard 35-opcode instruction set, draws the 64 x 32 monochrome display with SDL2 at 10x scale, and maps the 16-key hex keypad onto a normal keyboard.

<p align="center">
  <img src="doc/screenshots/invaders.png" width="45%" alt="Space Invaders">
  <img src="doc/screenshots/pong.png" width="45%" alt="Pong">
</p>
<p align="center">
  <img src="doc/screenshots/tank.png" width="45%" alt="Tank">
  <img src="doc/screenshots/CHIP8.png" width="45%" alt="CHIP-8 logo ROM">
</p>

## Features

- CPU with 4 KB memory, 16 registers, a 16-level stack, and delay and sound timers
- 64 x 32 display rendered with SDL2
- 16-key keypad mapped to `1-4`, `Q-R`, `A-F`, `Z-V`
- Run a ROM by path, or pick one from a numbered list of the `.ch8` files in `roms/`
- About 10 instructions per frame at roughly 60 frames per second
- Over 100 public-domain ROMs included in `roms/`

There is no audio. The sound timer counts down, but nothing beeps.

## Build

Requires a C++17 compiler, CMake 3.10 or later, `pkg-config` and SDL2.

```bash
# macOS
brew install cmake pkg-config sdl2

# Debian / Ubuntu
sudo apt-get install build-essential cmake pkg-config libsdl2-dev
```

```bash
git clone https://github.com/pramanik-souvik/chip-8-emulator.git
cd chip-8-emulator
mkdir build && cd build
cmake ..
make
```

## Run

Run from inside `build/`, because the ROM picker looks in `../roms`.

```bash
# choose a ROM from a numbered list
./chip8

# or pass a ROM directly
./chip8 "../roms/Pong (1 player).ch8"
```

Press Esc to quit.

## Keyboard mapping

```
CHIP-8 keypad      Keyboard
1 2 3 C            1 2 3 4
4 5 6 D            Q W E R
7 8 9 E            A S D F
A 0 B F            Z X C V
```

## Project structure

```
chip-8-emulator/
├── CMakeLists.txt
├── src/
│   ├── main.cpp      # ROM selection and the main loop
│   ├── chip8.cpp/.h  # CPU, memory, timers and opcode decoding
│   └── display.cpp/.h # SDL2 window, rendering and keyboard input
├── roms/             # CHIP-8 programs
└── doc/screenshots/
```

## References

- [How to write an emulator (CHIP-8 interpreter)](http://www.multigesture.net/articles/how-to-write-an-emulator-chip-8-interpreter/)
- [CHIP-8 on Wikipedia](https://en.wikipedia.org/wiki/CHIP-8)

## Credits and license

Original emulator by [James Griffin](https://github.com/JamesGriffin/CHIP-8-Emulator). ROMs are by their respective authors, as named in the file names. More ROMs are collected in [dmatlack/chip8](https://github.com/dmatlack/chip8). Changes in this fork by Souvik Pramanik ([@pramanik-souvik](https://github.com/pramanik-souvik)).

Released under the [GNU GPL v2](LICENSE), the same license as the upstream project.
