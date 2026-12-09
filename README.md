14-Pin Butterfly Laser Diode Breakout Board

A custom 2-layer KiCad breakout PCB designed to mount and interface a 14-pin Butterfly Laser Diode package for bench testing, driver integration, and optical communication experiments.

Overview

Target Package: Standard 14-pin Butterfly Laser Diode (Type 1 pinout)

Board Dimensions: 54.60 mm x 52.71 mm

Layer Stackup: 2-Layer FR-4 PCB (1.6 mm thickness, 1 oz copper)

Key Features

U-Shaped Center Cutout: Precision Edge.Cuts slot designed to seat the butterfly laser package cleanly on the board.

Side Socket Interface (J2, J3): Dual 7-pin SMD female socket strips (Samtec SIB-107-02-FM-S-LC) aligned with the 14 butterfly pins.

External Header Breakout (J1): Standard 2x7 pin header (Conn_02x07_Odd_Even) for jumper/ribbon-cable connection to external laser driver and TEC controller boards.

Power & Thermal Routing: 0.500 mm signal/power tracks, dedicated bottom-layer Ground (GND) copper pour with thermal reliefs, and four 2.2 mm corner mounting holes (H1-H4).

Pinout Reference (14-Pin Type 1 Butterfly)

Pin 1: TEC+ (Thermoelectric Cooler +)

Pin 2: Thermistor

Pin 3: Monitor Photodiode Anode (MPD+)

Pin 4: Monitor Photodiode Cathode (MPD-)

Pin 5: Thermistor

Pin 6: NC / Case

Pin 7: NC / Case

Pin 8: Case Ground / NC

Pin 9: Case Ground / NC

Pin 10: Laser Diode Anode (LD+)

Pin 11: Laser Diode Cathode (LD-)

Pin 12: RF / Laser Cathode

Pin 13: Case Ground

Pin 14: TEC- (Thermoelectric Cooler -)

Note: Always verify pinout against your specific 14-pin butterfly laser diode datasheet before powering on.

Repository Contents

project for train.zip: Complete KiCad schematic (.kicad_sch), PCB layout (.kicad_pcb), project files (.kicad_pro), custom footprints, and fabrication-ready Gerber/drill files.

Tools Used

ECAD: KiCad (Schematic Capture, Footprint Assignment, PCB Layout & DRC)
