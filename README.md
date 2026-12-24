# BetterBoard

Disclamer to any revewer - I am not getting this fabcrated so I dont have a BOM

BetterBoard is a custom PCB I designed in KiCad. This repo contains the PCB design, schematics, and manufacturing files.

Betterboard is designed to operate efficiently on battery power and includes several debug LEDs. I created it because many of my projects rely on batteries, and troubleshooting them is often a major pain.
This one is going to be pretty good. The firmware is included here. This is the very first prototyping board ever designed, and I think it came out pretty well.

It was honestly pretty hard, because everything was so tightly packed together, but I think I made it work pretty well.
## Schematic
![Schematic](Images/Screenshot%202026-12-24%20181355.png)

## PCB

![PCB](Images/Screenshot%202026-12-24%20181343.png)
## USB Data Line Problem

One problem I ran into was routing the USB D+ and D- data lines. The connections crossed, which made it tricky to route the traces without interfering with each other.

![Crossed USB data lines](Images/Screenshot%202026-11-06%20172912.png)

## Finished PCB Design

After working through the routing issues, I finished the PCB layout. Here's the final design in KiCad.

![Finished PCB layout](Images/Screenshot%202026-11-08%20131323.png)
