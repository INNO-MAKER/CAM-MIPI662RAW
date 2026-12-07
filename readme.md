# CAM-MIPIIMX662 Camera Board

<img src="https://raw.githubusercontent.com/INNO-MAKER/CAM-MIPI662RAW/main/pictures/CAM-MIPI662RAW.png" alt="CAM-MIPIIMX662 camera board" width="600">

## SKU

Both variants use the same IMX662-AAQR sensor and ship with the same wide-angle manual-focus lens. They differ in PCB size, MIPI lane count and FPC connector.

| SKU | PCB size | MIPI CSI-2 | FPC cable (for Pi 5 / CM5 / CM4) |
| --- | --- | --- | --- |
| CAM-MIPIIMX662-39x39 | 39 mm × 39 mm | 2 lanes | 15-pin (1.0 mm) to 22-pin (0.5 mm), same-side contact cable |
| CAM-MIPIIMX662-25x25 | 25 mm × 25 mm | 4 lanes | 22-pin, 0.5 mm pitch, opposite-side contact cable |

A Raspberry Pi compatible MIPI CSI-2 camera board based on the Sony **IMX662-AAQR** CMOS image sensor with second-generation **STARVIS 2** back-illuminated pixel technology. It delivers high sensitivity, enhanced near-infrared (NIR) sensitivity, excellent low-light performance and improved high dynamic range (HDR), making it suitable for surveillance, factory automation, industrial imaging and embedded vision.

- Type 1/2.8" sensor, 2.9 µm × 2.9 µm pixels
- 1920 × 1080 (Full HD) recommended recording resolution, RAW10 / RAW12 output
- DOL HDR and Clear HDR
- 2.8 mm wide-angle manual-focus lens, 135° diagonal field of view
- Works with the Raspberry Pi built-in driver (`starvis2` device tree overlay), libcamera and rpicam-apps

## Features

- **Sony IMX662-AAQR STARVIS 2 sensor** – 1/2.8" back-illuminated CMOS with 2.9 µm pixels, 1965 (H) × 1113 (V) effective pixels and 1920 (H) × 1080 (V) recommended recording pixels. Enhanced near-infrared sensitivity delivers clear images in low light.
- **DOL HDR & Clear HDR** – Digital Overlap HDR preserves detail in high-contrast scenes, while Clear HDR reduces color shift on moving objects.
- **Low-light performance** – Captures crisp, low-noise images down to < 0.1 lux. Enhanced NIR sensitivity ensures reliable night vision with IR illuminators, ideal for 24/7 surveillance and low-light monitoring.
- **Wide-angle manual-focus lens** – 2.8 mm focal length, F2.0 aperture, 135° diagonal / 111° horizontal field of view.
- **Raspberry Pi ready** – Works with the Raspberry Pi built-in driver and supports libcamera / rpicam-apps.

## Specifications

### Sensor (Sony IMX662-AAQR)

| Item | Specification |
| --- | --- |
| Optical size | Type 1/2.8" (6.45 mm diagonal) |
| Effective pixels | 1965 (H) × 1113 (V), approx. 2.18 MP |
| Recommended recording pixels | 1920 (H) × 1080 (V), approx. 2.07 MP |
| Active pixels | 1937 (H) × 1097 (V), approx. 2.12 MP |
| Pixel size | 2.9 µm (H) × 2.9 µm (V) |
| Readout rate | RAW10: 1920 × 1080 up to 90 fps; 960 × 540 up to 90 fps (2/2-line binning). RAW12: 1920 × 1080 up to 60 fps |
| Readout mode | All-pixel scan; horizontal / vertical 2/2-line binning; window cropping; normal / inverted readout |
| Output format | RAW10 / RAW12 over MIPI CSI-2 (2-lane / 4-lane) |
| Wide dynamic range | Digital Overlap HDR (DOL HDR); Clear HDR |
| Gain | 0 dB to 30 dB: analog gain 30 dB (0.3 dB steps). 30.3 dB to 72 dB: analog gain 30 dB + digital gain 0.3 dB to 42 dB (0.3 dB steps) |
| Sensitivity (F5.6) | Typ. 18383 Digit/lx/s (12-bit converted value, Tj = 60 °C) |
| Power supply | Analog 3.3 V, digital 1.1 V, interface 1.8 V (triple supply) |
| Input frequency | 24 MHz |

### Board and Lens

| Item | Specification |
| --- | --- |
| Size | CAM-MIPIIMX662-25x25: 25 mm × 25 mm. CAM-MIPIIMX662-39x39: 39 mm × 39 mm |
| Weight | Approx. 4 g (typical) |
| Mounting holes | 4 × Ø2 mm. Refer to the mechanical drawing in the user manual for hole positions and keep-out areas |
| Lens | Wide-angle lens, manual focus |
| Focal length | 2.8 mm |
| Aperture | F2.0 ±10% |
| Field of view | 135° diagonal, 111° horizontal |
| TV distortion | < 20% |
| Software | Raspberry Pi OS: V4L2 / libcamera / rpicam-apps |

## Pin-Out

### CAM-MIPIIMX662-39x39 (15-pin, 2-lane)

| Pin | Symbol | Description |
| --- | --- | --- |
| 1 | GND | Ground |
| 2 | CON_CSI_D0N | Pixel data lane 0 negative |
| 3 | CON_CSI_D0P | Pixel data lane 0 positive |
| 4 | GND | Ground |
| 5 | CON_CSI_D1N | Pixel data lane 1 negative |
| 6 | CON_CSI_D1P | Pixel data lane 1 positive |
| 7 | GND | Ground |
| 8 | CON_CSI_CLKN | Pixel clock output from sensor negative |
| 9 | CON_CSI_CLKP | Pixel clock output from sensor positive |
| 10 | GND | Ground |
| 11 | None | None |
| 12 | None | None |
| 13 | SCL | Clock input, SIO_C of SCCB |
| 14 | SDA | Data input, SIO_D of SCCB |
| 15 | 3.3V Power | Power supply |

### CAM-MIPIIMX662-25x25 (22-pin, 4-lane)

| Pin | Symbol | Description |
| --- | --- | --- |
| 1 | GND | Ground |
| 2 | D0_N | MIPI CSI-2 data lane 0 (negative) |
| 3 | D0_P | MIPI CSI-2 data lane 0 (positive) |
| 4 | GND | Ground |
| 5 | D1_N | MIPI CSI-2 data lane 1 (negative) |
| 6 | D1_P | MIPI CSI-2 data lane 1 (positive) |
| 7 | GND | Ground |
| 8 | C_N | MIPI CSI-2 clock lane (negative) |
| 9 | C_P | MIPI CSI-2 clock lane (positive) |
| 10 | GND | Ground |
| 11 | D2_N | MIPI CSI-2 data lane 2 (negative) |
| 12 | D2_P | MIPI CSI-2 data lane 2 (positive) |
| 13 | GND | Ground |
| 14 | D3_N | MIPI CSI-2 data lane 3 (negative) |
| 15 | D3_P | MIPI CSI-2 data lane 3 (positive) |
| 16 | GND | Ground |
| 17 | GPIO | General-purpose I/O (not connected in schematic) |
| 18 | NC | No connection |
| 19 | GND | Ground |
| 20 | SCL | I2C serial clock |
| 21 | SDA | I2C serial data |
| 22 | VDD | 3.3 V power supply |

## Getting Started on Raspberry Pi OS

The IMX662 sensor driver and the `starvis2` device tree overlay are included in current Raspberry Pi OS / Raspberry Pi kernel releases, so no driver needs to be built manually.

### 1. Flash Raspberry Pi OS

Prepare a TF card of more than 8 GB (16 GB Class 10 recommended) and a card reader, then write the image following the official instructions:

- Installing the operating system: <https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system>
- Raspberry Pi OS download: <https://www.raspberrypi.org/downloads/>

### 2. Enable the camera in config.txt

The `starvis2` overlay tells the system which sensor is connected and defines the I2C, clock and MIPI CSI-2 configuration. Pick the line that matches your SKU and the connector the camera is plugged into:

| SKU | Connected to CSI1 (default) | Connected to CSI0 |
| --- | --- | --- |
| CAM-MIPIIMX662-39x39 (2-lane) | `dtoverlay=starvis2` | `dtoverlay=starvis2,cam0` |
| CAM-MIPIIMX662-25x25 (4-lane) | `dtoverlay=starvis2,4lane` | `dtoverlay=starvis2,4lane,cam0` |

Connector notes:

- Raspberry Pi 5 exposes both CSI0 and CSI1. CSI1 is the default camera interface.
- Raspberry Pi 4 exposes CSI1 only.
- Raspberry Pi CM4 exposes both CSI0 and CSI1.

Open the configuration file:

```bash
sudo nano /boot/firmware/config.txt
# Legacy versions of Raspberry Pi OS:
sudo nano /boot/config.txt
```

Disable automatic camera detection and add the overlay line for your SKU:

```text
dtoverlay=starvis2
```

Press `Ctrl+X` to exit and `Y` to save, then reboot:

```bash
sudo reboot
```

To see all overlay options, run `dtoverlay -h starvis2` on the Pi, or read the source: <https://github.com/raspberrypi/linux/blob/rpi-6.18.y/drivers/media/i2c/sony-starvis2.c>

### 3. Verify the camera

```bash
rpicam-hello --list-cameras
```

The `imx662` sensor should appear in the list, together with the modes it supports.

### 4. Capture and preview

Raspberry Pi OS Bookworm renamed the camera applications from `libcamera-*` to `rpicam-*`. Symbolic links allow the old names to be used for now, but the new names are recommended. Releases prior to Bookworm still use `libcamera-*`.

Preview:

```bash
rpicam-hello -t 0
```

Select a camera mode with `--mode` in the format `<width>:<height>:<bit-depth>:<packing>`. If the values do not match exactly, the closest available option is selected. The default bit depth is 12 and the default packing is `P` (packed); `U` selects unpacked.

Set 1936 × 1096 RAW12 at 60 fps:

```bash
rpicam-still --mode 1936:1096:12 --framerate 60 -t 0
```

More information:

- rpicam-apps documentation: <https://www.raspberrypi.com/documentation/computers/camera_software.html#rpicam-apps>
- rpicam-apps source: <https://github.com/raspberrypi/rpicam-apps>
- libcamera: <https://libcamera.org/>

### Camera tuning file

On some Raspberry Pi versions a color cast may occur because of a mismatched camera tuning file. Download `imx662.json` from this repository and point to it when running an rpicam command:

```bash
rpicam-hello -t 0 --tuning-file=./imx662.json
```

The command expects `imx662.json` to be in the same directory by default. If it is elsewhere, give the correct path.

## Third-Party Driver

For systems without built-in `starvis2` driver support, a third-party driver can be used as an alternative. This solution has been tested and works properly. Credit goes to the original author:

- <https://github.com/AraKiLiu/imx662-v4l2-driver>

## Resources

- Sony IMX662-AAQR datasheet: <https://www.sony-semicon.com/files/62/flyer_security/IMX662-AAQR_Flyer.pdf>
- Raspberry Pi camera software documentation: <https://www.raspberrypi.com/documentation/accessories/camera-software.html>

## Contact Us

| Channel | Contact |
| :--- | :--- |
| Web | [www.inno-maker.com](https://www.inno-maker.com) |
| Sales | `sales@inno-maker.com` |
| Support | `support@inno-maker.com` |

<br>

<p align="center">
  <a href="https://github.com/INNO-MAKER/Buy-From-Amazon"><img src="https://img.shields.io/badge/Shop%20on-Amazon-FF9900?style=for-the-badge" alt="Shop on Amazon"></a>
  &nbsp;&nbsp;
  <a href="https://www.inno-maker.com"><img src="https://img.shields.io/badge/Shop%20on-INNOMAKER-FF9900?style=for-the-badge" alt="Shop on INNOMAKER"></a>
</p>
