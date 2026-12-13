# Flashing compiled binaries

Flashing the esp32c3 super mini board via the web browser is only possible while having physical access to the "boot" button. Methode via esptool.py will also work via the usb-dataline pass through of the usb-c port on the housing. 

## esptool.py

Use the following command to flash `esptool.py` (included in esp-idf, and arduino-esp32 core installations)

`esptool.py -p COM1 -b 460800 --before default_reset --after hard_reset --chip esp32c3 write_flash --flash_mode dio --flash_freq 80m --flash_size detect 0x0 bootloader.bin 0x10000 DIY_COTI.bin 0x8000 partition-table.bin`

## web browser

1. Visit [esp.huhn.me](https://esp.huhn.me/) (recommend via Chrome browser, others may not work)

2. Hold down the boot button, then insert the usb cable, then let go of the button.

3. Click connect, and select the serial-port of the esp32 board.

4. Add the following files at the given flash-offsets

![Files and offsets](../../Resources/web_brower_firmware_flashing.png)
(bootloader.bin at 0, DIY_COTI.bin at 10000, and partition-table.bin at 0x8000)

4. Click "ERASE", and wait for flash content to be erased

5. Then click "PROGRAM"

## Mini2 640 build

`Mini2_640/` holds the same three files built for a Mini2 640x512 core (`CONFIG_BCOTI_CAMERA_MINI2_640`). Flash them with the same offsets as above. It is meant for the 640 + 13.5 mm lens + 15 mm eyepiece periscope; Digital Align runs at 1.1x like the stock build.

On first boot after switching camera, the firmware notices the different sensor size, re-centres the X/Y alignment and keeps your image presets. Re-do the X/Y alignment in the web UI afterwards.
