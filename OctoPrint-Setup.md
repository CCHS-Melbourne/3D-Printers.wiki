![OctoPrint Logo](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/OctoPrint%20-%20Logo.png)

## 1) Downloading and Installing Cura

### For Creality CR-10S5, Duplicator 4, CreatBot DX:

[Cura Download Link](https://ultimaker.com/software/ultimaker-cura)

![Windows, Mac and Linux](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Download.jpg)

Open Cura (Cura can be slow to load the first time)

### For Taz 5 (LulzBot):

[Cura LulzBot Edition download link](https://www.lulzbot.com/cura#download)

Note: Cura LulzBot Edition comes with the OctoPrint Connection plugin pre-installed, skip to [Step 4](https://github.com/CCHS-Melbourne/3DPrinters/wiki/OctoPrint-Setup#4-add-printer) after installation.

***

## 2) Installing the OctoPrint Connection Plugin

**Marketplace** (top-right of Cura window)

![Marketplace](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Marketplace.jpg)

Plugins > Community Plugins > OctoPrint Connection

![OctoPrint Connection](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20OctoPrint%20Plugin.jpg)

**Install** (Requires exit and reload of Cura)

***

## 3) Adding Printer Profile

Download Profile:

[Taz 5](https://github.com/CCHS-Melbourne/3DPrinters/raw/master/Taz%205/Cura%20Profile%20-%20Taz%205.zip)

[CreatBot DX](https://github.com/CCHS-Melbourne/3DPrinters/raw/master/CreatBot%20DX/Cura%20Profile%20-%20CreatBot%20DX.zip)

Ender 3 v2 (Creality) (Already in Cura, skip to [Step 4](https://github.com/CCHS-Melbourne/3DPrinters/wiki/OctoPrint-Setup#4-add-printer))

CR-10 (Creality) (Already in Cura, skip to [Step 4](https://github.com/CCHS-Melbourne/3DPrinters/wiki/OctoPrint-Setup#4-add-printer))

Duplicator 4 (Already in Cura, skip to [Step 4](https://github.com/CCHS-Melbourne/3DPrinters/wiki/OctoPrint-Setup#4-add-printer))

Copy contents of the Zip to the Cura Resources folder: C:\Program Files\Ultimaker Cura 4.8.0\resources

## 4) Adding Printer

Settings > Printer > Add Printer...

![Add Printer](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Add%20Printer.jpg)

**Add a Non-Networked Printer**

![Add Printer](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Add%20Printer%20Interface.jpg)

Select printer from list eg. Creality > Creality Ender 3 Pro

Review settings and click **Next**

***

## 5) Connecting Printer to OctoPrint

Settings > Printer > Manage Printers...

![Manage Printers...](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Manage%20Printers.jpg)

Select the printer you just added and click **Connect OctoPrint**

![Connect OctoPrint](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/Cura%20-%20Connect%20OctoPrint.jpg)

Select printer (Note: Printers may not appear if your CCHS WiFi connection is set to Public)

**Request** API key (will take you a login for the OctoPrint server)

![Request API key](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/OctoPrint%2002%20-%20Connect%20to%20OctoPrint.jpg)

Log into OctoPrint and accept the request

* Username: cchs
* Password: hackmelb

If the list of printers doesn't auto-populate you may need to manually add the printer using the **Add** button. The IP Addresses of the printers are available on the wiki page for each printer. 

`Kerrin added The IP addresses can change from time to time so you might have to dig a bit deeper :-) 22/9/22`

Some of the OctoPrint units draw power from the printers. You won't be able to connect to these OctoPrint instances unless the printer is turned on. Trace the cables to see if the unit is powered from mains or not.

![Click Accept](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/OctoPrint%2001%20-%20Allow%20Request.jpg)

Go back to Cura and click **Connect**

![Click Connect](https://github.com/CCHS-Melbourne/3DPrinters/blob/master/Wiki%20Images/OctoPrint%2003%20-%20API%20Key.jpg)

Done
