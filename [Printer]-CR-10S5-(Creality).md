# **# I am looking for a new home** contact secretary@hackmelbourne.org

[Manual](https://usermanual.wiki/Document/BondtechCrealityCR10InstallationGuideV10.1860824749/view)

OctoPrint Address: **cr10.local**

Build Volume: 500 x 500 x 500mm

Filament: PLA 1.75mm

Nozzle: 0.8mm

***

## BLTouch Sensor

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

***

## Bed Adhesion (PLA)

Note: The painters tape ages quickly and will stop adhering. Given the large bed size, this is not a viable long term solution.

For bed adhesion using blue painter's tape on glass:

    Bed Temp: 50°
    Nozzle Temp: 200°
    Nozzle Ø: 0.8mm
    1st Layer Thickness: 0.2mm

