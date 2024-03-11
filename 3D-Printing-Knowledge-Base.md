# Preheating

Before any print, the printer will bring the bed and hot-end to the set temperature for the material being printed. This will take a few minutes. All printers have an option to pre-heat the bed and hot-end. 

* Preheating the hot-end is necessary when changing filament or nozzle.

    If you try to extrude or retract filament while the nozzle is not at the extrusion temperature of the filament, the extruder drive gear is likely to strip the filament, making it more difficult to achieve your task. In any case, what you're trying to do won't work until the nozzle has reached temp.

    If changing the nozzle, there is potential to damage the heatbreak and hot end if not preheated. The hotend should also be preheated when tightening a new nozzle into position. 

* Common wisdom is that the print bed should be pre-heated before calibrating to account for any warping of the bed that may occur due to thermal expansion. In practice, the expansion is minimal on the printers we have, this particular advice can be considered overkill.

* Preheating can save time by allowing you to continue to set up the print and have it already at or near the print temp when you are ready to go.

* **Don't leave a hot end at extrusion temps for extended periods, especially if no filament is loaded.** Depending on the hot end design, this can cause the PTFE tubing within the hot end to shrink, causing blockages that necessitate tearing down the hot end.

***

# Cooldown

Never turn off a 3D printer while the hot end is still hot. 50°C is generally considered cool enough that the fan is no longer required.

The key issue here is that the heat sink fan of the hot end will turn off if the printer is turned off. Without it running, the filament within the heat sink can heat to melting temperature and will clog the tube. Typically, disassembly of the hot end is required to fix this.

***

# Filament

Filament typically comes in 2 thicknesses. 2.85mm ("3mm"), and 1.75mm. The consistency of the thickness is important for consistent extrusion.

A few different plastics are commonly used for 3D printing. Each has different characteristics with different benefits and drawbacks. They each require different extrusion temperatures, bed temperatures and bed adhesion methods.


| Type | Extrusion | Bed | Shrinkage | Strength | Smell | Difficulty |
| -- | -- | -- | -- | -- | -- | -- |
| PLA | 180°-230° | 20°-60° | Low | Low | Low | Low |
| ABS | 210°-250° | 80°-110° | High | High | High | High |
| Nylon | 240°-260° | 70°-100° | High | High | Low | High |
| PETG | 210°-250° | 50°-75° | Low | High | Low | Low |

Here is [a good overview](https://all3dp.com/1/3d-printer-filament-types-3d-printing-3d-filament/) of common filament types.

### PLA

Typically, PLA is considered to be the easiest filament to work with. It is derived from corn starch and is more biodegradable than other options (but only under very specific conditions). It has lower extrusion and bed temp requirements. The lower temperatures also reduce warping of the plastic as it cools, allowing for better bed adhesion. PLA also produces minimal (and not unpleasant) smells when heated.

In the past, PLA has been considered to be less strong than other options, though that is not necessarily a complete view. A well designed PLA part can be strong, but the obvious comparison with ABS has been shown to be not as significant as the reputation suggests. Nylon is a stronger option should it be a critical issue, though printing with nylon requires a more specialised setup.

### ABS

ABS is tough and durable. It prints at a higher temp than PLA and requires a hotter bed temp to adhere and prevent peeling up at the corners. ABS is prone to shrinking as it cools. Sensitivity to heat conditions can also result in poor layer adhesion. Generally, it is advised to print ABS in an enclosure to assist with keeping temperatures stable. ABS also tends to smell bad.

### Nylon

Nylon is very tough and durable but requires very high temperatures to print. Many printers cannot print it depending on the hotend design. Nylon absorbs moisture from the atmosphere readily, after which it becomes difficult to print with. Nylon filament needs to be kept in a dry environment with desiccants, preferably in a vacuum-sealed bag. Like most filaments, nylon [can be reconditioned](https://github.com/CCHS-Melbourne/3DPrinters/wiki/Filament-Reconditioning) by heating it for several hours in a dehydrator.

### PETG

PETG is a tough plastic that is relatively easy to print with, though it suffers from moisture absorption much like nylon. PETG can bond strongly to glass beds to the point that removing prints can easily result in removing chunks of glass.


# Changing filament

### Remove existing filament

* Heat the nozzle to extrusion temp (use the preheat setting in the printer's interface or in OctoPrint.)

* Squeeze the clamp to release the spring tension that applies force between the roller and the extruder gear.

* Pull the loaded filament out of the extruder.

### Load filament

* Cut the end of the filament at a 45° angle to make insertion easier.

* Squeeze the clamp to unblock the path for the filament to ender the Bowden tube.

* Feed the filament through the extruder and into the Bowden tube, continue to feed the filament into the tube until it you encounter resistance.

* With the hotend at extrusion temp, continue to feed the filament manually while continuing to squeeze the clamp, **OR** release the clamp and advance the extruder in the **Move** interface of the printer.

* Continue to feed the filament until the previous filament has been purged from the nozzle.


# Squish

It's good practice to have the extruder extrude a line slightly wider than the width of the nozzle opening. This is commonly referred to as squish.
Assuming you have a 0.4mm nozzle, you want your line width to be set slightly thicker. 0.45 is appropriate. This makes sure that extrusion is forced into the bed/layer beneath a bit.

Cura has settings for line width for all line types.


# Wall inset and Hole expansion

These 2 settings in Cura can be used to adjust the tolerances of prints. It's a common characteristic of FDM printers to produce holes that are slightly undersized, and outer walls slightly oversized. Typically, a wall inset of 0.1mm on a 0.4mm nozzle is required, and a similar amount for hole expansion will result in more accurate prints.

# Print Beds

## Ultrabase

PLA: **60°C**

The Ender 3 v2 and CR-10 v2 have a glass print bed with a carborundum "Ultrabase" coating. Filament adheres to this surface well if the first layer height is ~0.2-0.3mm, the bed is clean of residues and is heated to 60°C. 

While other surfaces can achieve good adhesion with PLA without heating the bed, this surface does require that the bed be heated. Parts will detach during the print otherwise.

Smaller parts should release easily when the bed cools beyond 30°C. Attempting to remove prints before the bed has sufficiently cooled can remove the surface treatment, please be patient, don't force it.

Larger parts may be more difficult to remove, though waiting for the bed to drop below 40° usually results in parts coming off more easily. Be patient. Do not use a metal scraper.

We have found that printing with a Brim typically works well at limiting corners from curling and preventing small parts from detaching. The Brim assists with bed adhesion but also gives you a way to identify bed-level issues before your print gets underway.

### Take care of the bed

Do not use metal tools that can scratch the surface to remove your print.

Do not put additives on the bed (glue, hairspray, etc.) The surface treatment works well when clean, heated, the bed is level, and the first layer depth is set appropriately.

Try to avoid touching the bed with your hands. Fingerprint oil is the natural enemy of bed adhesion and the number one reason why beds need to be cleaned.

### Cleaning the bed

Fingerprint oils are a common reason why filament fails to adhere to the bed. Clean the bed by pouring boiling water over it. No soap or any other additive is necessary, no scrubbing required. Just slowly pour about a litre of boiling water over the plate and into the sink. Obviously, don't pour boiling water on the bed if it is very cold.

[YouTube: The 3D Printing Zone - Carborundum beds](https://www.youtube.com/watch?v=R4nNMVH6X1o)

## Borosilicate Glass

* PLA: 60° 
* PETG: 80°

Printing on clean, smooth, borosilicate glass is an excellent option for at least some filaments. From experience, it works very well with PLA and PETG. If you're having trouble with the Ultra base surface you can always flip the bed over and print on the shiny side.

Printing on glass works best when the bed is squeaky clean with no residue whatsoever. IPA can still leave a residue which will impact bed adhesion. Take the bed off the printer and polish it by fogging it up with your breath then cleaning it with a cotton rag. Solutions including glue stick and hair spray are not necessary if the bed is squeaky clean.

After printing, parts can be stuck to the bed too well. Patience is a virtue. Waiting for the bed to cool down typically results in the part just popping off with little or no force. This is particularly important when printing PETG with a large surface area. It can adhere so well that removing parts will take chunks of glass with it. Again, be patient and let it cool down.

# BLTouch Sensor (Bed Levelling)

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




