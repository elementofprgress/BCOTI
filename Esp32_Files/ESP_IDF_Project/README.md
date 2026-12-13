# Esp32 DIY COTI firmware

Compiled with esp_idf v5.3.1

## Selecting the thermal camera

Run `idf.py menuconfig` and choose **BCOTI → Thermal camera module** (Mini2 256, 384 or 640). The default is the stock Mini2 256. The choice sets the sensor size used for Digital Align and the detector frame rate; the optics must match the core for a 1x overlay.
