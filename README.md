# M8C for spruceOS (TrimUI Brick Pro)

Runs m8c (display client for a Dirtywave M8 Headless on a Teensy 4.1) as a spruceOS app.

Based on mauSuaza/m8c-trimui-brick-pro v1.1.0 (stock TrimUI OS package), imported unchanged
as the first commit. spruceOS keeps apps in `/mnt/SDCARD/App/<Name>/`, so the folder is `App/M8C`.

Install: copy `App/M8C` to `SD:/App/M8C`, then open it from the spruceOS Apps menu.
Plug the Teensy into the Brick's top USB-C port.
Select+Start quits back to the spruceOS menu.

Licenses for the bundled pieces are in `App/M8C/LICENSE-*`.
