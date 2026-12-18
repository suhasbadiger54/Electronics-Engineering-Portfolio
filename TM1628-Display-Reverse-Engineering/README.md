
# Reverse Engineering an Induction Cooktop Display

## Project Overview

A personal embedded systems experiment involving the reverse engineering and repurposing of a salvaged induction cooktop control-panel PCB.

The objective was to independently control the existing seven-segment display and indicator LEDs using an ESP32 microcontroller.

## Hardware Components

- ESP32 development board
- Salvaged induction cooktop control-panel PCB
- TM1628 LED driver IC
- Four-digit seven-segment LED display
- Onboard indicator LEDs

## Technical Implementation

- Identification of the onboard display driver IC
- PCB trace inspection and pin identification
- Datasheet-based hardware interfacing
- Serial communication between ESP32 and LED driver
- Custom display and indicator LED control
- Numerical and scrolling message display experiments

## Engineering Concepts

- Hardware reverse engineering
- Datasheet interpretation
- GPIO interfacing
- Serial communication
- Seven-segment encoding
- LED display multiplexing
- Embedded firmware development
- Electronic hardware repurposing

## Outcome

Successfully interfaced the salvaged display circuitry with an ESP32 and demonstrated programmable control of its numerical display and indicator LEDs.

## Tools Used

- Arduino IDE
- Digital multimeter
- Soldering equipment
- Component datasheets

