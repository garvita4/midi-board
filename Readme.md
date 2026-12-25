# A Hex MIDI Pad, Built from Scratch

## Overview

This is a small hexagonal USB-MIDI controller that I designed around an ESP32-S3-Zero. Instead of normal rubber pads, the main playing surface is a 7-cell honeycomb of capacitive touch pads drawn straight into the top copper layer of the PCB. On top of that I added 3 mechanical switches, 2 slide potentiometers, a rotary encoder and 3 RGB LEDs. It plugs in over USB-C and shows up as a class-compliant MIDI device, so no drivers are needed.

[![Fully Assembled Pad](images/render1.png)](images/render1.png)
[![Fully Assembled Pad](images/render2.png)](images/render2.png)
[![Fully Assembled Pad](images/render3.png)](images/render3.png)
[![Fully Assembled Pad](images/render4.png)](images/render4.png)

## Why did I make this

I wanted to make something cool and a MIDI pad that doesn't depend on rubber buttons felt like a fun thing to try.also, it had a guide so i gave it a try.

## Key Features

### Capacitive Touch Pads

The 7 hex pads (`TOUCH1` to `TOUCH7`) are exposed copper on `F.Cu`, laid out as a honeycomb. The ESP32-S3 reads them with its built-in touch pins, so there are no separate pad parts to buy. Leave them uncovered, because any plastic over the pads makes the readings unreliable.

[![Touch Pad Layout](images/touch-pads.png)](images/touch-pads.png)

### Mechanical Switches

Three Cherry MX compatible switches (`SW1` to `SW3`) for things like mode switching, transport controls or octave shifts.

[![Switches Schematic](images/switches.png)](images/switches.png)

### Slide Potentiometers

Two Bourns PTA1543 sliders (`RV1`, `RV2`) with 15 mm of travel. They are good for CC modulation, volume or filter sweeps.

[![Slider Schematic](images/sliders.png)](images/sliders.png)

### Rotary Encoder

An EC11 encoder with a push switch, for scrolling through parameters and selecting things.

[![Encoder Schematic](images/encoder.png)](images/encoder.png)

### RGB LEDs

Three SK6812MINI-E addressable LEDs (`D1` to `D3`) show the current layer, velocity or mode.

[![LED Schematic](images/leds.png)](images/leds.png)

### Magnetic Enclosure

The case is two printed pieces, `Bottom_Tray` and `top_cover`, held together by magnets in the corners. You can open it without any tools to get at the PCB.

## Schematic Design

### Microcontroller

The ESP32-S3-Zero is the main controller. Its native USB handles MIDI, and its touch pins read the hex pads.

[![ESP32-S3 Schematic](images/esp32-s3.png)](images/esp32-s3.png)

### Touch Cluster

The 7 pads use a custom `Hex_Honeycomb_7` footprint. Each pad goes to its own touch-capable pin on the ESP32-S3.

[![Touch Schematic](images/touch.png)](images/touch.png)

### Switches, Sliders and Encoder

The switches and encoder go to GPIO pins, and the two sliders feed the ADC inputs so their position can be sent out as CC values.

### USB-C

The USB-C port on the ESP32-S3-Zero is used for power, flashing firmware and the MIDI connection. It sits flush with the top edge of the case.

## PCB Design

The schematic and PCB layout were designed in KiCad. It is a custom 2-layer hexagonal board. I'd recommend a matte black soldermask with an ENIG finish, since the touch pads are exposed copper and ENIG keeps them from oxidising.

[![PCB Layout](images/pcb-layout.png)](images/pcb-layout.png)
[![PCB Layout](images/pcb-layout2.png)](images/pcb-layout2.png)

## CAD Design

The case was modeled in Fusion around the KiCad `.STEP` file and the `F.Cu` + `Edge.Cuts` DXF exports, so the cutouts line up with the board without much guessing. The `top_cover` is 8 mm tall with 2 mm walls and a 1.3 mm chamfer on the top edge.


### Complete Assembly

[![Complete CAD Assembly](images/render1.png)](images/render1.png)

### Print Settings

- Material: PLA
- Layer height: 0.2 mm
- Perimeters: 3 (this gives the 2 mm walls)
- Infill: 15 to 20%, gyroid or grid
- Supports: none. Print `Bottom_Tray` flat on its bottom and `top_cover` upside down on its top face.

## Assembly

1. Solder the three SMD LEDs first, before the taller parts get in the way.
2. Solder the ESP32-S3-Zero, the 3 switches, the encoder and both slide pots. Keep the switches and sliders sitting flat so their stems clear the top cover.
3. Glue the 4 mm × 2 mm magnets into the 6 pockets on each half with a small drop of CA glue. Check polarity first so the halves attract.
4. Set the PCB in `Bottom_Tray` with the USB-C port lined up with the cutout.
5. Close the case, then add the keycaps, fader caps and encoder knob.

## Firmware Status
the firmwre is made with the help of the guide project.

## Bill of Materials (BOM)

| Part | Purpose | Qty | Unit Price (USD) | Total (USD) | Vendor | Link |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **Addressable RGB SMD LEDs** | Status and layer indicator lighting | 5 | $0.10 | $0.50 | Ktron | [https://www.ktron.in/product/ws2812b-mini-smd-3535-4-pin/] |
| **Mechanical Switch Red Silent Linear (MX)** | Mode switching, octave shift, and transport controls | 3 | $0.22 | $0.66 | Sharvi Electronics | [Sharvi](https://sharvielectronics.com/product/mechanical-switch-red-silent-linear-red/) |
| **Waveshare ESP32-S3-Zero** | Main MCU, native USB-MIDI, and 7 capacitive touch pad inputs | 1 | $5.96 | $5.96 | Sharvi Electronics | [Sharvi](https://sharvielectronics.com/product/esp32-s3-mini-development-board-based-on-esp32-s3fh4r2-dual-core-processor-240mhz-running-frequency-2-4ghz-wi-fi-bluetooth-5-waveshare/) |
| **EC11 Rotary Encoder (20mm Shaft, Push Switch)** | Parameter scrolling and push-button selection | 1 | $0.53 | $0.53 | FlyRobo | [FlyRobo](https://www.flyrobo.in/ec11-rotary-encoder-with-switch-digital-potentiometer-20mm) |
| **Bourns PTA1543-2010CIB103 Slide Potentiometer (10k, 15mm)** | Dual analog faders for MIDI CC volume and modulation | 2 | $1.84 | $3.68 | DigiKey | [DigiKey](https://www.digikey.com/en/products/detail/bourns-inc/PTA1543-2010CIB103/3781161) |
| **Custom Hexagonal PCB** | 2-layer `midi-pad` PCB with 7 capacitive hex touch pads | 1 | $27.33 | $27.33 | Zbotic | [https://zbotic.in/] |
| **3D Printed Parts** | 1 | $18.00 | $18.00 | [printlegion.hackclub](https://printlegion.hackclub.com/)(https://hackclub.slack.com/archives/C083P4FJM46/p1798056208637219)|
| **Tax & Shipping** | Whole order | — | — | $0.00 | — | — |
| **Total** | | | | **$56.66** | | |

## Tools & Technologies

- **PCB Design:** KiCad
- **CAD Modelling:** Fusion
- **Firmware:** C++, PlatformIO
- **Microcontroller:** ESP32-S3
- **Enclosure:** 3D printed PLA