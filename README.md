# open486 hardware

KiCad 9 designs of the add-on boards for **open486**, a 486-class PC on the Digilent Arty A7-100T
([open486_fpga](https://github.com/open486/open486_fpga)). Each folder holds the KiCad project (schematic and board),
a PDF of the schematic, renders of both sides, the Gerber and drill files that were sent for manufacture, and a
bill of materials (`*-BOM.csv` next to the Gerbers: references, values, footprints and quantities; no manufacturer
part numbers yet).

## VGA + USB + SD extension board (`PMOD VGA_WITH_USB_AND_SD`, rev 1)

Plugs into the Arty's Pmod headers and gives the PC its video output, USB ports and SD card:

- **VGA**: a DE-15 (HD15) socket; the red, green and blue signals go through two 74ALVC245 buffers into
  resistor-ladder DACs;
- **USB**: two stacked USB-A ports for the keyboard, mouse or gamepad (low-speed USB host in the FPGA), with
  USBLC6-4 ESD protection; 5 V for them from a TPS61222 boost converter;
- **micro SD card** socket: the PC's hard disk and CD-ROM images (4-bit SD bus).

FPGA build define: `EXTBOARD` (pins in `hw/constraints/arty_extboard.xdc` of open486_fpga).

Gerbers: `output/v1/`.

## I2S audio board (`PMOD I2S AUDIO`, rev 1.1)

A PCM5102A stereo DAC with a 3.5 mm line-out jack, on one Pmod header (JA with the extension board). It plays the PC's Sound Blaster 16,
OPL3 FM and CD audio.

FPGA build defines: `AUDIO_I2S` and `I2S_XSMT` (the DAC's soft-mute pin driven by the FPGA).

Gerbers: `output/v1.1/`.

## Notes

- Footprints and symbols are embedded in the board and schematic files, so the projects open without extra
  libraries. Custom footprints are in `PMOD_CONNECTOR.pretty/` and `extern/`; the rest come from KiCad's standard
  libraries.
- The SRN4018-4R7M inductor's library files (SamacSys) are not included: their licence does not allow redistributing
  them as a library. Its footprint is embedded in the board; the 3D view shows no model for it.

## Licence

Copyright 2026 Vayner Systems.

This source describes Open Hardware and is licensed under the CERN-OHL-P v2 ([LICENSE](LICENSE),
SPDX-License-Identifier: CERN-OHL-P-2.0). You may redistribute and modify this source and make products using it
under the terms of the CERN-OHL-P v2 (https://cern.ch/cern-ohl). This source is distributed WITHOUT ANY EXPRESS OR
IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see
the CERN-OHL-P v2 for applicable conditions.

The footprints taken from KiCad's standard libraries are under the KiCad libraries' licence (CC-BY-SA 4.0 with an
exception for designs that use them).
