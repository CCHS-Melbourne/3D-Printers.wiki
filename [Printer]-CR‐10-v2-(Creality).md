Donated 2024-03-08

### Firmware and Manual:
[Creality Website](https://www.creality.com/pages/download-cr-10s-pro-v2)

### Build volume:
* 300 x 300 x 400

### Bed:
* Ultrabase (Carborundum surface).
Info about printing on and caring for this print bed is contained in the [knowledge base](https://github.com/CCHS-Melbourne/3D-Printers/wiki/3D-Printing-Knowledge-Base#ultrabase)

### Hotend:
* All metal
* 0.6mm nozzle

### Features:
* Auto bed-levelling
* Silent stepper drivers
* Filiment runout sensor

## BLTouch Sensor

[Bed levelling proceedture](https://github.com/CCHS-Melbourne/3D-Printers/wiki/3D-Printing-Knowledge-Base#bltouch-sensor-bed-levelling)



The BLTouch sensor is the red glowing probe connected to the head of the CR 10 3D printer. The probe records a matrix of height data across the bed which is used to adjust Z-height on-the-fly while printing to keep the extruder a consistent distance from the bed. Theoretically, manual bed levelling is no longer required. However, if issues consistent with the bed being out-of-level are occurring, then recalibration of the sensor data may be required through the Bed Levelling Procedure.

### Bed Levelling Procedure

1. Preheat the bed: Menu (Click the knob) > Prepare > Preheat PLA > Preheat PLA Bed
2. Start bed level procedure: **Menu > Prepare > Bed Levelling**
    BLTouch bed levelling process will then sample 25 points on the bed to create the matrix. (5 mins)
3. Save setting: **Menu > Control > Store Settings**

### Z-Offset Adjustment

If after levelling the first layer thickness is not correct, the Z-Offset may need to be adjusted.

1. Adjust the offset: **Menu > Control > Motion > Z Offset**
2. Adjust the value of the offset with the knob.
3. Save setting: **Menu > Control > Store Settings**