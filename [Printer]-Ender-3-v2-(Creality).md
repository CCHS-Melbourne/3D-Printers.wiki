# Overview

At the space we have 2 Ender 3 v2 machines named Cosmo and Wanda. Both are set up identically.

[Manual](https://manuals.plus/wp-content/uploads/2020/12/Creality-Ender-3d-Printer-User-Manual.pdf)

OctoPrint Addresses: `cosmo.local (192.168.0.212)`, `wanda.local (192.168.0.211)`

`Kerrin added Wanda is 192.168.0.50 (22/9/22)`

Build Volume: **L220 x W220 x H250 mm**

Filament: **PLA 1.75mm**

Nozzle: **0.4mm**

Bed: **Glass with carborundum coating "Ultrabase"**

# Known good settings

Filament: **PLA/PLA+ 1.75mm**

Initial layer thickness: **0.2-0.3mm**

Bed temp: **60°**

Extrusion temp: **200°**

# Cura profiles

The default Cura Ender 3 Pro settings work well. The **Draft** setting with 0.28mm layer heights produces prints in a reasonable time.

# Warm spare arrangement

It is the intent that there always be at least one operational machine with the second ready to go should there be a problem with the first. This is a standard "warm spare" arrangement.

If something goes wrong and you can't or don't know how to quickly fix it, just use the other one, but first log the fault with as much detail as you can. People familiar with the machine can then get it up and running again. We're past the time when 3D printers are a hobby unto themselves, they are now useful tools which we don't want to be the barrier between you and getting your project done.

To facilitate this, it is necessary that both printers always be configured identically. This means that all changes need to be considered carefully and implemented on both machines at the same time

# Octoprint servers

[Octoprint servers](https://octoprint.org/) are web interfaces for 3D printers. They allow the user to send files directly to the printer without the use of an SD card. While it does require some setup to connect, once set up they represent a very convenient way to control and monitor print operations.

The Ender 3 v2 printers are connected to Octoprint servers with addresses `cosmo.local` (left), and `wanda.local` (right).
Follow the [OctoPrint-Setup guide](https://github.com/CCHS-Melbourne/3D-Printers/wiki/OctoPrint-Setup) to connect Cura on your laptop to the printers. Alternatively, you can log directly into the printers through your web browser to upload files to the printers.

# Fault Logging

Please file an issue on https://github.com/CCHS-Melbourne/3D-Printers/issues

# Filament - PLA Only

**PLA - 200-210°C**

We only use PLA/PLA+ filament on these printers. PLA is typically the easiest filament to print with. The PTFE lined throat in the hotend will degrade and result in clogs if the hotend is heated above 230°C, therefore we don't print with filaments that require higher temps. PETG will bond too well with the bed and will damage it when removing prints. ABS requires hotter temps and is somewhat temperature sensitive which causes problems. Nylon requires temps higher than the printer can manage. TPU doesn't play well with Bowden tube setups. 

We also avoid filaments that include particulate matter like carbon fibre, wood, coffee, aluminium, due to the tendency for it to bore out the nozzles relatively quickly.

If you want to get experimental with filaments, maybe it's time to get your own printer.

# Print bed

**60°C**

The Ender 3 v2 has a glass print bed with a carborundum "Ultrabase" coating. Filament adheres to this surface very well if the first layer height is ~0.2-0.3mm, the bed is clean of residues and is heated to 60°C. 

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


## Levelling the bed

![Rotation Direction](https://raw.githubusercontent.com/CCHS-Melbourne/3D-Printers/master/Wiki%20Images/Ender%203%20v2%20-%20Bed%20Level%20Up-Down.png)

Note: If the print bed is already near to being level but needs recalibrating, then you only need to lower the bed by one full turn of the adjustment knobs in step one. 

1. Lower the bed using the adjustment knobs to the lowest point they will go (springs fully compressed)

2. Autohome the machine. `Prepare > Auto Home`

3. Disable the steppers. `Prepare > Disable Steppers`

4. Manually move the head and bed so that the nozzle is over the back-left corner of the bed (this should be the highest part)

5. If the nozzle is more than a couple of millimetres from the bed, adjust the position of the z-axis limit switch until it is only ~2mm or less from the bed. (This should be already set correctly with the machines at the space).

6. Start with the back-left corner and bring the height of the bed up to near to the nozzle just by eye (less than 1mm). Bring all of the corners up at the same time. If you bring them up one at a time you'll create a situation where the springs will lose tension on one corner. The aim is to keep the tension across the corners consistent.

7. Again, starting with the rear left, slide a piece of paper between the nozzle and the bed. While wiggling the paper, raise the bed until you feel friction between the nozzle and the paper on all corners.

8. Repeat the process with the paper on all corners, the aim of this round is to get a consistent slightly higher friction level on all corners.

9. Print a Bed Test and measure the thickness of the resultant first layer. A full rotation of the adjustment knobs is 0.5mm, so at this stage you shouldn't need to adjust more than ~5° at a time.

10. If you print with a Brim, the Brim may reveal bed level issues at the start of a print allowing you to make fine adjustments if necessary.

# Firmware

The firmware can be easily overwritten by having a `.bin` file in the root directory of an inserted SD card when the printer is turned on. Be careful when inserting random SD cards. Ideally, any SD card inserted into the machines will only contain g-code files. Using the OctoPrint servers instead of the SD card slot is recommended.

[Currently installed firmware:](https://forums.creality3dofficial.com/download/ender-series/ender-3-v2/) `Ender-3 V2_4.2.2 - Marlin-2.0.1 - V1.0.2 (Factory Firmware)`

# Micro SD card slot

**The cards go in upside down**. That is, the printed side faces down, and the contacts face up. The list of files on the card may not properly populate in the **Print** interface when you insert the card. Eject the card by pushing it, then re-insert it.

# On procedure

Make sure the power board is turned on at the wall. The power point is beneath the TV to the right of the printers, and the power board is the left socket.

Turn on the printer using the power switch located at the rear left of the machine next to the power cable.

# Off procedure

Note: Never turn off a 3D printer if the nozzle temperature is greater than 50°C with filament loaded. Without the fan running heat will rise into the heatsink potentially melting the filament further up the tube. This can result in filament jams the next time the printer is used.

Turn off the machine using the power switch at the rear left, next to the power cable.

Place the dust cover over the print bed displaying the correct state of the printer.

Clean up the area around the printer, place scraps in the bin and discarded parts in the discarded part container. 



