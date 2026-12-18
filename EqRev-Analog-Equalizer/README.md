
# EqRev - 7-Band Analog Graphic Equalizer

## Overview

EqRev is a personal analog audio engineering project developed to understand and implement frequency-selective audio signal processing using operational amplifiers.

The equalizer was initially designed with ten frequency bands and later reduced to seven to simplify physical implementation on perfboard.

## Technical Implementation

- Multiple Feedback (MFB) second-order active band-pass filters
- NE5532 low-noise operational amplifiers
- Individual frequency-band gain adjustment
- Linear-taper potentiometers
- Dual-rail power supply
- Power supply decoupling

## Design and Development

1. Calculated filter component values based on the desired frequency response.
2. Simulated filter stages using LTspice.
3. Designed the schematic and PCB layout using KiCad.
4. Assembled the prototype on perfboard.
5. Tested frequency responses using a function generator and oscilloscope.

## Tools Used

- LTspice
- KiCad
- Oscilloscope
- Function generator
- Dual-rail DC power supply
- Digital multimeter
- Soldering equipment

## Limitations and Future Improvements

The perfboard implementation exhibited minor noise and hum. Potential improvements include optimized grounding, shorter signal interconnections, improved shielding and fabrication of a dedicated PCB.

## Project Status

Physical proof-of-concept prototype completed. PCB fabrication remains a planned improvement.
