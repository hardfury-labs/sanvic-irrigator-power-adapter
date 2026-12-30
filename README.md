# Sanvic Irrigator Power Adapter

A USB-C adapter that fits into the base of a Sanvic nasal irrigator. Power the irrigator from a USB-C charger instead of its original power supply.

| On an SH101N                                                                                                    | Adapter and power socket                                                                                   |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ![Adapter fitted into the base of an SH101N, USB-C port facing out](sh101n/images/sh101n-adapter-on-device.jpg) | ![Adapter with its DC plug, next to the power socket in the base](sh101n/images/sh101n-adapter-socket.jpg) |

## Supported devices

| Device                                                          | Files            |
| --------------------------------------------------------------- | ---------------- |
| [Sanvic SH101N](https://sanvic.com/shop/nasal-irrigator-sh101n) | [sh101n](sh101n) |

## Charger

Use a USB-C PD charger **with a 20 V output**, and a USB-C to USB-C cable. The supported voltages are printed on the charger.

The board requests 20 V from the charger and converts it to 12 V, up to 1 A, for the irrigator. Chargers that stop at 5, 9, 12 or 15 V are not suitable, because the converter needs at least 3 V more than its output.

## What you need

| Part             | Details                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- |
| PCB              | 31 × 21 mm, two layers, **0.8 mm thick**. The enclosure leaves 0.9 mm for the board, so a 1.6 mm board does not fit |
| Components       | See the [bill of materials](sh101n/pcb/sh101n-adapter-bom.csv). **Leave R2 empty**: this is what selects 20 V       |
| DC plug          | 3.5 × 1.35 mm, listed as DC1 in the bill of materials                                                               |
| Enclosure        | 3D-printed [base](sh101n/3d/sh101n-adapter-base.stl) and [cover](sh101n/3d/sh101n-adapter-cover.stl)                |
| Threaded inserts | 4 × M3, up to 3 mm long, for 3.8 mm holes                                                                           |
| Screws           | 4 × M3 countersunk, 6 mm long                                                                                       |

## Assembly

| Base with threaded inserts                                                                  | Board in the base                                                                               |
| ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| ![Base with four threaded inserts in the corners](sh101n/images/sh101n-adapter-inserts.jpg) | ![Board seated in the base, DC plug through the bottom](sh101n/images/sh101n-adapter-board.jpg) |

1. Solder the components. The DC plug goes on the same side as the other parts and is soldered from the back.
2. Connect the charger and measure the output before going further. Expect about 20 V at TP1 and about 12.3 V at the DC plug, centre positive.
3. Unplug the charger. Fix the four threaded inserts into the base.
4. Place the board in the base with the components facing down. The DC plug passes through the hole, and the USB-C port faces the opening in the side.
5. Close the cover with the four screws.
6. Push the adapter into the recess under the irrigator, then connect the charger.

The voltages above are calculated from the schematic, and the insert and screw sizes are taken from the 3D models.

## Files

| File                                                              | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| [sh101n-adapter-gerber.zip](sh101n/pcb/sh101n-adapter-gerber.zip) | Manufacturing files for the PCB                                   |
| [sh101n-adapter-bom.csv](sh101n/pcb/sh101n-adapter-bom.csv)       | Bill of materials, with LCSC part numbers for the main components |
| [sh101n-adapter-sch.pdf](sh101n/pcb/sh101n-adapter-sch.pdf)       | Schematic                                                         |
| [sh101n-adapter-pcb-2d.png](sh101n/pcb/sh101n-adapter-pcb-2d.png) | PCB layout                                                        |
| [sh101n-adapter-pcb-3d.png](sh101n/pcb/sh101n-adapter-pcb-3d.png) | 3D view of the board                                              |
| [sh101n-adapter-base.stl](sh101n/3d/sh101n-adapter-base.stl)      | Enclosure base, 40.3 × 30.5 × 9 mm                                |
| [sh101n-adapter-cover.stl](sh101n/3d/sh101n-adapter-cover.stl)    | Enclosure cover, 40.3 × 30.5 × 2.6 mm                             |

This is an independent project, not made or endorsed by Sanvic.
