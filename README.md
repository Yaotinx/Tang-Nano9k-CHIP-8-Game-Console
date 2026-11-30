# Tang-Nano9k-CHIP-8-Game-Console

A CHIP-8 game console written in Verilog on a Sipeed Tang Nano 9K FPGA (Gowin GW1NR-9). It has its own CPU core, a 4x4 keypad scanner, and HDMI output, and it runs Pong, Snake and Tetris on a TV.

## Demo

- [Pong with the keypad](demo_2366.mp4)
- [Tetris](demo_2368.mp4)

## Features

- CHIP-8 CPU in Verilog: 4 KB RAM, multi-state fetch/decode/execute FSM, delay and sound timers
- 64x32 framebuffer shown at 800x480 over HDMI (29.7 MHz pixel clock)
- Clock-enable speed limiter: CPU runs at 4 kHz in the 29.7 MHz clock domain
- Delay and sound timers count down at about 66 Hz (449999 clocks per tick at 29.7 MHz)
- 4x4 membrane keypad scanner (row/column scan at 1 kHz) mapped to the CHIP-8 hex keypad
- Boots from the FPGA's on-chip flash, no PC needed
- Icarus Verilog testbenches for the keypad scanner, RAM, framebuffer, key filter, timers, and a whole-core test that runs a small program through the CPU

## Hardware

- Sipeed Tang Nano 9K
- 4x4 membrane keypad (8 wires) on header pins 25 to 30, 33 and 34
- HDMI cable to a TV (DVI-style output, no audio)

## Architecture

~~~
keypad -> keyboardScan.v -> buttons[15:0]
                                 |
                                 v
                 Main.v (chip8_core: CPU + RAM + timers)
                                 |
                                 v
                          framebuffer (64x32)
                                 |
                                 v
                   chip8_vout -> HDMI/TMDS encoder -> TV
~~~

Source files: `Main.v` (module `chip8_core`), `CPU.v`, `RAM.v`, `Graphics.v` (framebuffer), `Key.v`, `Timers.v`, `keyboardScan.v`, `chip8_vout.v`, `top.v`, and the HDMI files in `src/hdmi`. Testbenches are in `testBenches/`. A proper block diagram is coming.

## Controls

CHIP-8 keys map to the keypad by position, using the standard layout:

~~~
1 2 3 C
4 5 6 D
7 8 9 E
A 0 B F
~~~

- Pong: 1 and 4 (left paddle), C and D (right paddle)
- Snake (Mato8): 2 up, 8 down, 4 left, 6 right
- Tetris: 4 rotate, 5 left, 6 right, 7 drop

## Building

1. Open the project in Gowin EDA V1.9.11.03
2. Set the language to SystemVerilog 2017 (Project > Configuration > Synthesize)
3. Put the ROM you want in `rom.hex` (one byte per line, loaded at 0x200)
4. Synthesize, Place & Route, then program with Gowin Programmer (SRAM mode to test, embedded flash to keep)

## Testing

The testbenches are in `testBenches/` and need Icarus Verilog. Copy `font.hex` and `rom.hex` into `testBenches/`, then run, for example:

~~~
iverilog -g2012 -o keypad.vvp tb_keypad.v ../src/keyboardScan.v && vvp keypad.vvp
iverilog -g2012 -o core.vvp tb_core.v ../src/Main.v ../src/CPU.v ../src/RAM.v ../src/Key.v ../src/Graphics.v ../src/Timers.v && vvp core.vvp
~~~

Each testbench prints PASS or FAIL per check and ends with ALL TESTS PASSED, except the timer testbench. It measures the real tick period and expects 60 Hz (495000 clocks at 29.7 MHz), but the timer count of 449999 was written for a 27 MHz clock, so it reports 66 Hz and fails. This is a known issue and not a test error.

## What I wrote and what I used

- Written by me: the CHIP-8 CPU, RAM, framebuffer, timers, clock-enable logic, keypad scanner, the CHIP-8 video module, and the testbenches
- Adapted from open source: the HDMI/TMDS video pipeline, which is the SVO library (originally by Clifford Wolf, ISC license) as used in Sipeed's Tang Nano 9K HDMI example: https://github.com/sipeed/TangNano-9K-example. I integrated it and retuned the PLL and video mode to 800x480. The license headers are kept in those files.

## ROMs

`rom.hex` holds whichever game I last loaded, and `rom_box.hex` is a small test sprite program I wrote. The games come from public CHIP-8 collections, and I have not verified every license:

- Pong: classic CHIP-8 game collection
- Mato8 (Snake): nortti, via the chip8Archive
- Tetris: Fran Dachille

## Status

- Working on hardware: Pong, Snake and Tetris with the keypad, booting from flash
- Verified in simulation: the Timendus CHIP-8 test ROMs corax+ and flags pass (every test shows a check mark)
- Not yet run on hardware: the Timendus test ROMs

## Known issues

- Timers: the delay and sound timers tick at about 66 Hz instead of 60 Hz, because the count of 449999 assumes a 27 MHz clock and the core runs at 29.7 MHz. Changing it to 494999 would give 60 Hz.
- Tetris: completed rows do not clear on the hardware. A test that fills a full row and runs the ROM's own line-clear code clears it correctly in simulation, so I have not found the cause yet.
- Tetris has no game-over screen. As far as I can tell, this ROM has no code that ends or restarts the game.

## Next

- Run the Timendus test ROMs on the TV (quirks, keypad)
- Sound output from the sound timer
- A carrier PCB designed in Altium (Nano sockets, keypad header, buzzer, reset, LEDs)

## License

MIT for my code. Third-party code keeps its own license.
