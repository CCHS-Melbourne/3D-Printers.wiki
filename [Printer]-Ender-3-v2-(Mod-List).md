
# Print quality issue: Horizontal banding

2021-12-29
 
### Squared and shimmed z-axis stepper mount:

**Problem:** The z-axis stepper and lead screw did not align. The z-axis stepper mounting block was not square on the bottom due to injection molding draft angle. This resulted in the stepper mounting at an angle when screws were tight, and misaligned to the leadscrew.

**Fix:** The block was squared using the belt sander, then shimmed 1.5mm to locate the motor shaft more directly under the leadscrew.   

### Ball-bearing in the Z-axis coupler hack:

To account for the remaining misalignment of the z-axis stepper shaft to the lead screw, the rigid coupler was replaced with a spring coupler. A ball bearing was also placed between the motor shaft and the leadscrew. This directly transmits the load from the leadscrew (and weight of the gantry) into the stepper motor shaft while allowing for slight misalignment. [YouTube: Alex Kenis - ball bearing trick?](https://www.youtube.com/watch?v=zI-Fb8uTTKs&t=463s)

![No more horizontal banding](https://github.com/CCHS-Melbourne/3D-Printers/blob/master/Wiki%20Images/Print%20Quality%20-%20Horizontal%20Banding%20Fix.jpg?raw=true)

Results: https://twitter.com/HackMelbourne/status/1475814344076054533

# Bowden tube holder

2021-12-29

Clip holds an extension of the Bowden tube in-line with the extruder filament path. This prevents the filament from coming into the extruder at a sharp angle, therefore resulting in a smoother path with less resistance for the filament.

[Link to Mesh and Fusion 360 model](https://github.com/CCHS-Melbourne/3D-Printers/tree/master/Ender%203%20v2)

![Bowden tube holder](https://raw.githubusercontent.com/CCHS-Melbourne/3D-Printers/master/Wiki%20Images/Mod%20-%20Bowden%20Holder.jpg)


# Octoprint server

### Mount

2022-03-05

Brackets to mount the Octoprint server, and camera.

[2D and 3D files](https://github.com/CCHS-Melbourne/3D-Printers/tree/master/Ender%203%20v2/Octoprint%20Mount)

![Octoprint Mount](https://github.com/CCHS-Melbourne/3D-Printers/blob/master/Wiki%20Images/Octoprint%2007%20-%20Mount.jpg?raw=true)

### Data cable

2022-03-15

**Problem:** When the printer is powered off at the power supply it will draw power from the Raspberry Pi data connection to power the motherboard and screen.

**Fix:** Custom data cables without the +5V wire were made to eliminate this issue.

![USB micro wiring](https://github.com/CCHS-Melbourne/3D-Printers/blob/master/Wiki%20Images/OctoPrint%2006%20-%20USB%20Micro%20Wiring.jpg?raw=true)

![Custom data cable](https://github.com/CCHS-Melbourne/3D-Printers/blob/master/Wiki%20Images/OctoPrint%2005%20-%20Custom%20Data%20Cable.jpg?raw=true)

### Buck Converter

2022-03-19

**Problem:** The Raspberry Pi 3B+ displays an Undervolt detection error. Few power supplies appear to prevent the flag from being triggered during startup. Despite claims, this is not fixed by removing the 5v wire from the OctoPrint data cable. While this error can be disabled, the mod also provides convenience in that the OctoPrint server requires no separate power supply and is turned on and off with the printer.

**Fix:** A DC-DC LM2596 1.5V - 35V Step Down Adjustable buck converter is used to power the Raspberry Pi from the printer's 24v power supply. The buck converter is set to 5.2v (maximum within the raspberry Pi specification).

![Buck Converter](https://github.com/CCHS-Melbourne/3D-Printers/blob/master/Wiki%20Images/OctoPrint%2008%20-%20Buck%20Converter.jpg?raw=true)