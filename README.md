# UniversalStar33
UniversalStar33 is a compact 3-row 30% layout ortholinear lowprofile keyboard with touchpad.

Caseless (PCB sandwich mount)
![Picture of UniversalStar33 caseless](images/UniversalStar33-caseless.jpg)


## Parts List

### Parts need to be prepared/purchased

|Part|Quantity|Remarks|
|---|---|---|
|Wired controller board|1|RP2040-Zero (w/ pin headers)|
|Choc socket|33|e.g. Kailh PG1350 KeySwitches Contact (CPG135001S30)|
|Choc V2 switch|33| |
|1U Keycap|33| |
|Touchpad Module TPS43|1| |
|Polycarbonate sheet for touchpad (0.5mm thickness is preferred)<br/>or any other sheet for putting on the touchpad|1| |
|PET double-sided adhesive sheet|1|Used to stick the touchpad module and touchpad sheet|
|M2 Spacer (d=4mm, L=3.5mm-)|4|Spacers for between main plate and touchpad mounting plate<br>ex. RFB2-3.5|
|M2 Spacer (d=4mm, L=5.0mm)|6|Spacers for between top plate and bottom plate.<br>ex. RFB2-5|
|M2 screw (3.0-3.5mm)|8|-|
|M2 screw (3.5-4.0mm)|12|-|
|FPC cable (6pin, 0.5mm pitch, 50mm length)|1|-|
|Rubber feet|6|Used to put on Bottom plate|

### Parts need to be ordered/printed

|Part|Remarks|
|---|---|
|Main PCB|<image src="images/plate-main.png" height="100px"><br/>gerber/UniversalStar33_Asemble.zip<br/>Needs PCBA for Diodes, Resistor, Capacitor and FPC socket|
|Top Plate|<image src="images/plate-top.png" height="100px"><br/>gerber/top.zip|
|Bottom plate|<image src="images/plate-bottom.png" height="100px"><br/>gerber/bottom.zip|
|Touchpad mounting plate|<image src="images/plate-touchpad.png" height="100px"><br/>gerber/touchpad.zip|


## Build Guide (Common)
### Assemble the touchpad
Put a double-sided adhesive sheet on the touchpad module.

![Build Guild Touchpad 01](images/BuildGuide-touchpad-01.jpg)

Put a Polycarbonate sheet on the adhesive sheet.

![Build Guild Touchpad 02](images/BuildGuide-touchpad-02.jpg)
![Build Guild Touchpad 03](images/BuildGuide-touchpad-03.jpg)

Put a double-sided adhesive sheet on the touchpad mounting plate. Then put the touchpad module on it.

![Build Guild Touchpad 04](images/BuildGuide-touchpad-04.jpg)
![Build Guild Touchpad 05](images/BuildGuide-touchpad-05.jpg)

There are approx. 2mm extends from the plate on the upside of the touchpad. This is expected. 

### Assemble RP2040 zero on the main PCB
Insert some of pin headers from back side of the main PCB. Then put RP2040-Zero upside down (place USB-C connector down) from front side.

![Build Guild Main PCB 01](images/BuildGuide-mainpcb-01.jpg)

From front side, solder RP2040-Zero for the pins which pin headers are not placed.
Then remove the pin headers and solder the remained pins.

![Build Guild Main PCB 02](images/BuildGuide-mainpcb-02.jpg)


### Touchpad check
Connect main pcb and touchpad module.

![Build Guild Touchpad Check 01](images/BuildGuide-touchpadcheck-01.jpg)

![Build Guild Touchpad Check 02](images/BuildGuide-touchpadcheck-02.jpg)

Connect USB-C cable while pushing BOOT button on RP2040 Zero.
Then, your PC can recognize RPI-RP2 as a drive.

Please put uf2 file into RPI-RP2. RP2040 Zero will restart itself and Firmware will run.
You can check touchpad behavior whether it works correctly.

### Assemble key switches
Solder Choc sockets on the back side of the main PCB.

![Build Guild Key Switches 01](images/BuildGuide-keysw-01.jpg)

Put top plate on the main PCB.

![Build Guild Key Switches 02](images/BuildGuide-keysw-02.jpg)

Put key switches and key caps.

![Build Guild Key Switches 03](images/BuildGuide-keysw-03.jpg)

Please continue from "Build Guide (PCB sandwitch mount)" if you want to build without keyboard case. Continue from "Build Guide (with case)" if you want to build with keyboard case.


## Build Guide (PCB sandwitch mount)
Fix 6 spacers onto top plate.

![Build Guild PCB sandwitch mount 01](images/BuildGuide-pcbsw-01.jpg)

![Build Guild PCB sandwitch mount 02](images/BuildGuide-pcbsw-02.jpg)


Fix between touchpad plate and main plate using 4 spacers and M2 screws.

![Build Guild PCB sandwitch mount 03](images/BuildGuide-pcbsw-03.jpg)

Fix bottom plate then put rubber feets onto the bottom plate.

![Build Guild PCB sandwitch mount 04](images/BuildGuide-pcbsw-04.jpg)

![Build Guild PCB sandwitch mount 05](images/BuildGuide-pcbsw-05.jpg)

Done.

![Build Guild PCB sandwitch mount 06](images/BuildGuide-pcbsw-06.jpg)


## Build Guide (with case)
Put the keyboard onto the tray.

![Build Guild Keyboard case 01](images/BuildGuide-case-01.jpg)

Put clamp and insert M2 screws.

![Build Guild Keyboard case 02](images/BuildGuide-case-02.jpg)

Put M2 nuts from backside and fix the screws.

![Build Guild Keyboard case 03](images/BuildGuide-case-03.jpg)

Then put rubber feets.

![Build Guild Keyboard case 04](images/BuildGuide-case-04.jpg)

Done.

![Build Guild Keyboard case 05](images/BuildGuide-case-05.jpg)


## QMK Firmware
### Firmware binary of default layout (no Vial support)
[universalstar33_default.uf2](universalstar33_default.uf2)

### Vial support
[universalstar33_vial.uf2](universalstar33_vial.uf2)

* JSON for default layout
  - [keymap_default.json](keymap_default.json)
  - ![default keymap](images/UniversalStar33-all.png)
* JSON for clear keymap to empty layout
  - [keymap_empty.json](keymap_empty.json)

### How to build
Build the default firmware from the QMK repository:

```sh
qmk compile -kb universalstar33 -km default
```

Build the Vial firmware from the root of [Vial-QMK](https://github.com/vial-kb/vial-qmk), with the same keyboard source available under `keyboards/universalstar33`:

```sh
make universalstar33:vial
```

Use the resulting `universalstar33_vial.uf2` with [Vial Web](https://vial.rocks/). A build from upstream QMK with the `vial` keymap name provides VIA support only.
