# Advanced Light Intensity Indicator (ALII)

This group project was done as a part of EE3024 - Digital Signal Processing module of the Electrical Engineering curriculum of University of  Moratuwa

## Overview
The project required creating a light intensity indicator module to read light intensity using an LDR and perform following operations.

1. Filter out noise
2. Indicate intensity in a seven-segment display (0-7)
3. Show stable readings (when light intensity is constant over some time)
4. Indicate average light intensity

Use of programmable ICs or microcontrollers were not allowed for this project. \
Basic non-programmable ICs including logic ICs, flip-flops, counters, timers and op-amps have been used.

Following features are implemented in the circuit designed to fulfil these requirements

- LDR-Potentiometer voltage divider \
  &emsp; convert light intensity level into an analog signal
- Sallen-Key low-pass filter \
  &emsp; filter out high frequency noise an unnecessary signal components 
- 3-bit Flash ADC \
  &emsp; convert analog signal into 3-bit digital signal
- Instant and stable light intensity display \
  &emsp; toggle between displaying current light intensity and stable light level (30-300 s period)
- Moving average display \
  &emsp; display 4-sample moving average over short (10-30 s) and long (300-900 s) periods
- Average display \
  &emsp; display 256-sample average over 300-900 s duration

Further details about the features are available in documentation

The circuit was built physically on breadboards and checked for functionality against the ideal simulation behaviour. \
Necessary adjustments were made accordingly.

<p align="center">
    <img src="Images/Circuit.jpg" alt="Physical Circuit" width="60%"> <br>
    <em>Figure 1: Physical circuit</em>
</p>

The circuit displayed above is as is on evaluation date (07/12/2026)

The simulations were created using Proteus 8 (schematics included in repository)

<p align="center">
    <img src="Images/Mirror_Physical_Circuit.svg" alt="Schematic" width="90%"> <br>
    <em>Figure 2: Proteus schematic</em>
</p>

## Repository Layout

- \Documents
    - Report.pdf \
      &emsp; contains detailed descriptions of features implemented
    - DSP_Project_Tasks.pdf \
      &emsp; the assignment sheet

- \Images \
  &emsp; contains images for README

- \Proteus-Simulations \
  &emsp; contains Proteus (v8) simulations of the circuit

## Group Members (Group-12)

- Perera V.R.A.
- Perera Y.A.H.K.
- Pigera A.D.S.K.
- Pithushan S.
- Rajapaksha R.M.K.C.

<p align="center">
    <img src="Images/Group.jpg" alt="Group" width="60%"> <br>
    <em>Figure 3: Group members</em>
</p>