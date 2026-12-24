# 8xEars: eight microphones or hydrophones on a Raspberry Pi 5

8xEars is a sound card for arrays of microphones and hydrophones. It samples eight channels at the same time, so that the computer can locate a source of sound from the differences in arrival time. It is developed to listen to aquatic life. It fits above a Raspberry Pi AI HAT+ 2, which can recognize sounds on the spot.

This is version 0.7, a prototype.

| Top | Underside |
|:---:|:---:|
| <img src="docs/img/top.png" width="400" alt="8xEars, top"> | <img src="docs/img/bottom.png" width="400" alt="8xEars, underside"> |

## Features

| | |
|---|---|
| Channels | 8 differential inputs, on 3-pin JST GH connectors |
| Conversion | 2 × TLV320ADC6140, 48 or 96 kHz, up to 192 kHz, 32-bit slots |
| Synchronization | both converters follow the clocks of the Raspberry Pi |
| Phantom power | 45 V, switched on or off for each channel |
| Plug-in power | 2.75 or 3.0 V, for electret microphones |
| Protection | series resistors and clamping diodes on every input, latch on overvoltage |
| Calibration | a test pulse sent to all inputs at once, to align the channels |
| Power saving | the Raspberry Pi switches the whole card off with one pin |
| Board | 65 × 56 mm, 4 layers, components on both sides |

It is designed for hydrophones and microphones that need phantom power, such as the Aquarian S1e, and for electret microphones, such as the Clippy EM272.

## Raspberry Pi interface

| Signal | GPIO | Header pin | Role |
|---|---|---|---|
| BCLK | 18 | 12 | bit clock, from the Pi |
| FSYNC | 19 | 35 | frame clock, from the Pi |
| Lane 0 | 20 | 38 | channels 1 and 2 |
| Lane 1 | 22 | 15 | channels 7 and 8 |
| Lane 2 | 24 | 18 | channels 5 and 6 |
| Lane 3 | 26 | 37 | channels 3 and 4 |
| SDA, SCL | 2, 3 | 3, 5 | converters at 0x4C and 0x4D, expander at 0x20 |
| Card enable | 16 | 36 | high: card on |

Add `dtparam=i2c_arm=on` and `dtoverlay=hifiberry-adc8x` to the configuration of the Raspberry Pi. The overlay makes the Pi the source of the clocks and opens the four lanes.

Two solder jumpers underneath change the address of the expander, in case another device already uses it.

| A1 | A2 | Address |
|---|---|---|
| open | open | 0x20 |
| bridged | open | 0x22 |
| open | bridged | 0x24 |
| bridged | bridged | 0x26 |

The expander controls the card:

| Pins | Function |
|---|---|
| P06, P07, P10, P11 | phantom power of channels 1 to 4 (low: on) |
| P00 to P03 | phantom power of channels 5 to 8 (low: on) |
| P04 | phantom supply |
| P05, P13 | test pulse: connection to the inputs, pulse |
| P12 | converters out of shutdown |

## Files

| Folder | Content |
|---|---|
| [`soundcard/`](soundcard/) | KiCad 10 project: schematic, board, symbols and footprints |
| [`docs/design.md`](docs/design.md) | how the card works, with the registers of the converters |

## Credits and license

Alexandre Campo.

The card is derived from [Ensor-16](https://github.com/Mariano-Esteban/Ensor-384kHz-32bit) by Mariano Esteban. Both are under the [Apache License 2.0](LICENSE). See the [NOTICE](NOTICE).
