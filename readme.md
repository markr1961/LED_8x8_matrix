## 8x8 LED matrix

Copyright (c) 2026 Mark Rosenau, Licensed under CERN-OHL-P version 2

An 8x8 matrix of LEDs using 74HC595 shift registers.

loosely based on https://medium.com/nerd-for-tech/build-a-raspberry-pi-pico-powered-8x8-led-matrix-from-scratch-8caf9ef04116

created in Kicad 9.0

IT is the intent of this project to be [Open Source Hardware](https://oshwa.org/resources/open-source-hardware-definition/)

### details 
Uses (2) 74HC595 shift registers in series with transistors to drive rows and columns.

Requires 3 inputs: Data, Clock and Latch. OE is always enabled. No clear (although that may change.)
