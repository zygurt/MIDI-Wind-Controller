# MIDI-Wind-Controller
This has been a long term project with iterations over many years.  Initial work was done in 2011 using an Arduino Uno, with an upgrade to an Arduino Leonardo in 2021 taking advantage of MIDI over USB.  A second version was completed in 2022 using a dadamachines doppler board, however the keys were imprecise and the board was no longer for sale, so in 2025 the project moved to the Raspberry Pi Pico.
The goal of the project has been to provide a platform for exploring music technology, hardware, firmware and software.  It gives a place to learn the skills to make the tools that people use to make music.
The current long term goal is to use 1 core of the Pico for HID, and implement a simple synthesizer on the other core.  Until then, MIDI over USB gives a good testing platform.

PicoSax is the most recent iteration of the project, and is being designed to be as open source as possible.  Open Source design in Open Source software.

## A brief overview of the repo
Folders should be logically named in most cases.  However, here's an overview
- 3D designs contains dxf and svg files.
* V2 Basic design was done in Fusion 360 and then exported.
* PicoSax 3D design is done using FreeCAD.
- Datasheets contains datasheets.
- pcb contains the KiCAD documents for the PicoSax, and an additional LED testing board (PicoLEDs).
- research contains information related to exploring specific problems.  False triggering of valid button combinations between notes is the current challenge, so I looked into the time to trill between notes, to set a minimum wait time before the next note is sent.  The challenge is in balancing between rapid trill fingering, and missing notes because the key combination hasn't settled yet.  This is a different problem to single key debouncing.
- src contains source code for all of the project iterations.
  * PicoSax is the most up to date version of the firmware.

## Known issues
Most of these issues have been 'fixed' in PicoSax v0.2.  PCBs have been ordered, but not assembled, so not yet tested.
- The LED footprint in PicoSax v0.1 is incorrect, so do not place LEDs.
- MIDI DIN5 connector holes are not large enough.
- Switches are Logitech Romer-G that were liberated from a broken keyboard.  v0.2 replaces these with KS-33 low profile switches.
- Holding the controller can be a challenge, so a horizontal piece of ply was screwed on the back plate to be held in the palms.
- Battery power has not been tested.

## Around the web
Updates are occasionally posted on [Instagram](https://www.instagram.com/zygurt/)

## Current prototype status:
![Prototype 2](https://raw.githubusercontent.com/zygurt/MIDI-Wind-Controller/main/images/PicoSaxV0.1.png)

## Legacy information
Videos about the initial prototype can be found on [Youtube](https://www.youtube.com/watch?v=xT4aQg9pAro&list=PLZOH4oUjroN9ol0y3P3p1gkSgcQwLBbCZ)
