# How 8xEars works

## Overview

Two converters TLV320ADC6140 digitize four channels each. A converter sends its first two channels on its data output and the two others on a second data output (GPIO1), so that the Raspberry Pi 5 receives the eight channels on four lanes. The Pi gives the bit and frame clocks to both converters. The audio and the time of the computer therefore share one clock, and the card needs no oscillator.

## Input channel

```
phantom bus -> relay -> 220 Ω -> 6.81 kΩ on each line -> hot and cold
microphone bias -> 2.2 kΩ -> diode -> hot and cold            (plug-in power)
hot and cold -> 4.7 µF -> 1 kΩ -> clamping diodes -> RF filter -> converter
test pulse -> 10 kΩ -> positive input
```

- **Phantom power.** Each channel has its own solid-state relay. The two resistors of 6.81 kΩ are matched to 0.1%, so that the supply adds no signal between the two lines. A resistor discharges the feed when the relay is open.
- **Plug-in power.** A diode in each line lets the low bias voltage reach an electret microphone, and blocks the 45 V of the phantom supply.
- **Low frequencies.** With 4.7 µF and an input impedance of 20 kΩ, the lower limit is 1.7 Hz. The phase then differs little between channels at the frequencies of fish.
- **Protection.** When a line is shorted, the coupling capacitor discharges through 1 kΩ into the clamping diodes.
- **Noise.** The noise of a hydrophone such as the S1e is about 140 nV/√Hz, well above that of the input circuit.

Connector: pin 1 shield and ground, pin 2 hot, pin 3 cold. For an unbalanced microphone, connect the tip to pin 2 and the sleeve to pin 1.

## Phantom supply

A current-limited switch (TPS2553-1) feeds a step-up converter (LT8361), which makes 48.7 V. A linear regulator (LT3012) lowers it to 45.0 V and removes the ripple. This leaves a margin below the 50 V rating of the connectors. A supervisor (LTC2913) watches both voltages and stops the converter if one is too high.

To use it, select the relays while the supply is off, then switch the supply on.

## Power and isolation

- GPIO16 of the Pi drives the main switch of the card (TPS22917), which starts in about 4 ms.
- The analog supply has its own low-noise regulator (TPS7A2033, 7 µV rms) behind a filter. The digital supply uses a TLV75533.
- Analog switches (TMUX1511), powered by the Pi, connect the I²C bus and the clocks only when the digital supply of the card is stable. The bus stays usable for other devices while the card is off.

After GPIO16 goes high, wait 400 ms before the first access to the card. Keep GPIO20, 22, 24 and 26 as inputs without pull-ups.

## Registers of the converters

For each converter, after its shutdown pin has been high for 2 ms, on page 0:

| Register | Value | Meaning |
|---|---|---|
| 0x02 | 0x99 | wake up, internal supply; wait 1 ms before the next write |
| 0x07 | 0x70 | I²S, 32-bit words |
| 0x0B to 0x0E | 0x00, 0x20, 0x40, 0x60 | channels 1 and 2 on the first output, 3 and 4 on the second |
| 0x21 | 0x30 | GPIO1 is the second data output |
| 0x05 | 0x35 | fast charge of the inputs, 50 ms |
| 0x3C, 0x41, 0x46, 0x4B | 0x08 | differential input, AC coupled, 20 kΩ |
| 0x3D, 0x42, 0x47, 0x4C | 0x50 | gain of 20 dB |
| 0x3B | | voltage of the microphone bias |
| 0x73 | 0xF0 | inputs 1 to 4 on |
| 0x74 | 0xF0 | outputs 1 to 4 on |
| 0x75 | 0xE0 or 0x60 | converters and clock on, with or without microphone bias |

Both converters use the same filter and sampling rate. At 192 kHz, use the linear-phase filter. The pass band then reaches 57.6 kHz.

## Board

| Layer | Use |
|---|---|
| Top | converters, input pairs, clocks, step-up converter |
| Inner 1 | ground, without any track |
| Inner 2 | ground and power, bias, I²C and control |
| Bottom | input networks, relays, bus switches, clocks and data |

Channels 1 to 4 run down the left edge and channels 5 to 8 up the right edge. The converters stand in the center, and the phantom supply along the lower edge, away from the inputs. The connector of the Raspberry Pi is underneath, so that the card can stand on top of an AI HAT+ 2.
