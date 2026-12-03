# UniversalStar33

UniversalStar33 is a compact ortholinear lowprofile keyboard with 33 keys and a TPS43
touchpad.

UniversalStar33は小型のタッチパッドを中央に配置した、33キーオーソリニアレイアウトのコンパクトなロープロファイルキーボードです。

## Parts List

### Parts need to be prepared/purchased

|Part|Quantity|Remarks|
|---|---|---|
|Wired controller board<br/>コントローラボード|1|RP2040-Zero (w/ pin headers)|
|Choc socket|33|e.g. Kailh PG1350 KeySwitches Contact (CPG135001S30)|
|Choc V2 switch|33||
|1U Keycap|33||
|Touchpad Module TPS43 (or clone module)|1||
|Polycarbonate sheet for touchpad (0.5mm thickness)<br/>or any other sheet for putting on the touchpad|1|Need to be cut to suit TPS65|
|PET double-sided adhesive sheet<br/>両面接着シート|1|Need to be cut to suit TPS65|
|M2 Spacer (d=4mm, L=3.5mm-)|4|Spacers for between main plate and touchpad mounting plate<br>ex. RFB2-3.5|
|M2 Spacer (d=4mm, L=5.0mm)|6|Spacers for between top plate and bottom plate.<br>ex. RFB2-5|
|M2 screw (3.0-3.5mm)|8|-|
|M2 screw (3.5-4.0mm)|12|-|
|FPC cable (6pin, 0.5mm pitch, 50mm length)|1|-|
|Rubber feet<br/>ゴム足|6|-|

### Parts need to be ordered/printed

|Part|Remarks|
|---|---|
|Main PCB|<image src="images/plate-main.png" height="100px"><br/>gerber/UniversalStar33_Asemble.zip<br/>Needs PCBA for Diodes, Resistor, Capacitor and FPC socket|
|Top Plate|<image src="images/plate-top.png" height="100px"><br/>gerber/top.zip|
|Bottom plate|<image src="images/plate-bottom.png" height="100px"><br/>gerber/bottom.zip|
|Touchpad mounting plate|<image src="images/plate-touchpad.png" height="100px"><br/>gerber/touchpad.zip|

## Build Guide
T.B.D.

## QMK Firmware
### Firmware binary of default layout (no Vial support)
[universalstar33_default.uf2](universalstar33_default.uf2)

### Vial support
[universalstar33_vial.uf2](universalstar33_vial.uf2)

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
