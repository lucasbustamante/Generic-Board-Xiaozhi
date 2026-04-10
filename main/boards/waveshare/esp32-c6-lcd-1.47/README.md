# Waveshare ESP32-C6-LCD-1.47

Board support added for the **non-touch** Waveshare ESP32-C6-LCD-1.47.

## Notes

- This board has **display only** in this adaptation.
- The current port uses a **dummy audio codec**, because the board does not provide onboard microphone/speaker hardware.
- The UI can boot on the LCD, but voice capture/playback will only work after adding external audio hardware and mapping the pins.

## Build

```bash
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
idf.py set-target esp32c6
idf.py menuconfig
```

Select:

```text
Xiaozhi Assistant -> Board Type -> Waveshare ESP32-C6-LCD-1.47
```

Then build and flash:

```bash
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```
