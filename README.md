# NFC-Card

Day 3's challenge was to make a PCB NFC card in KiCAD! In the past, I've really hated using KiCAD, but I'm really glad that Advent pushed me to make this, because it was really fun, and I think that I'm starting to get past the learning curve!

## What is it?

The PCB is a little Near Field Contact circuit. Basically your phone sends out magnetic signals, and this board picks up on them and sends back information, like a link to a website. The really cool part is that all of the power comes from the phone itself! I decided to make it fairly small, and designed it to fit on a keychain or something similar, so you could easily share all of your contact info with somebody. Other than that it's pretty basic, with a little LED to show it working.

## The design

![PCB design screenshot 1](https://cdn.hackclub.com/01a28694-a0ad-7ce1-8b25-058d19cbe0dc/schematic%20view.png)

![PCB design screenshot 2](https://cdn.hackclub.com/01a28694-9ff7-717e-9707-ad3c104f3fe0/PCB%20view.png)

## BOM

| Designator | Footprint                            | Quantity | Value          | LCSC Part # |
| ---------- | ------------------------------------ | -------- | -------------- | ----------- |
| C1         | 0603                                 | 1        | 220n           |             |
| D1         | 0805                                 | 1        | LED            |             |
| R1         | 0603                                 | 1        | 47             |             |
| U1         | NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 1        | NT3H2111W0FHKH | C710403     |

## Assembly

I'm a little worried about assembly, since this will be my first time soldering SMD parts, but SO8 is supposed to be a really easy package to learn on. Other than that you just line everything up and solder it down. It's only about a dozen pads.
