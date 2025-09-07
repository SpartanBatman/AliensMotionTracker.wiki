# Aliens Motion Tracker Setup Guide (Raspbian Buster)

This guide walks through hardware, software, and setup steps to get your Aliens Motion Tracker fully operational on **Raspbian Buster**.

---

## Hardware

| Component | Link |
|-----------|------|
| Raspberry Pi Zero 2 W | [The Pi Hut](https://thepihut.com/products/raspberry-pi-zero-2) |
| 40mm Speaker - 4 Ohm 3W | [The Pi Hut](https://thepihut.com/products/speaker-40mm-diameter-4-ohm-3-watt) |
| Adafruit I2S 3W Class D Amp MAX98357A | [The Pi Hut](https://thepihut.com/products/adafruit-i2s-3w-class-d-amplifier-breakout-max98357a) |
| Waveshare 2.4" LCD module 240x320 | [The Pi Hut](https://thepihut.com/products/2-4-lcd-display-module-240x320) |
| Ultrasonic distance sensor HCSR04 | [The Pi Hut](https://thepihut.com/products/ultrasonic-distance-sensor-hcsr04) |

---

## Software

- **Raspbian Buster Lite (10)**: [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspbian/)  
- **Pi Imager**: [Raspberry Pi Imager](https://www.raspberrypi.com/software/)  
- **Putty** (optional SSH client): [Putty](https://www.putty.org/)  

---

## Initial System Setup

1. Format the SD card and install Raspbian Buster Lite using Pi Imager. Boot into the Pi.

2. Run initial configuration:

```bash
sudo apt update -y
sudo raspi-config
```

Raspi-config settings:

System Options → Boot / Auto-Login → Console Autologin

Interface → SPI → Yes

Interface → I2C → Yes

Advanced Options → Expand Filesystem

Finish → Reboot → No

* Install the following Linux Libs
```
sudo apt-get install -y \
python3-pip python3-dev python3-numpy python3-pil python3-smbus \
libopenjp2-7 libatlas-base-dev libtiff5 liblcms2-2 libwebp6 \
tcl8.6 tk8.6 libharfbuzz0b git cmake omxplayer \
libsdl1.2debian libsdl-image1.2 libsdl-ttf2.0-0 libsdl-mixer1.2
```
* Update Pip

```python3 -m pip install --upgrade pip```

* Next install the following Python libraries. Sudo is fine for a movie prop.

```
sudo pip3 install smbus2 \
luma.core luma.oled adafruit-blinka adafruit-circuitpython-framebuf \
adafruit-ili9341 adafruit-circuitpython-motor adafruit-circuitpython-ads1x15 \
adafruit-python-shell circuitpython-qmc5883l Click pygame==1.9.4
```

Reboot when done
`sudo reboot now`

### Audio setup
* Use Adafruit's Pi Installer scripts instead of outdated i2samp.sh
```
git clone https://github.com/adafruit/Raspberry-Pi-Installer-Scripts
cd Raspberry-Pi-Installer-Scripts
chmod +x i2samp.py
sudo python3 i2samp.py
# Follow prompts: Y → y → n → reboot
```
* Once downloaded change into the Raspberry-Pi-Installer-Scripts directory and ``chmod +x i2samp.py``.

```
sudo python3 i2samp.py > y > n > reboot
```
Repeat i2samp.py once more as per Adafruit instructions.
Test audio:

```
speaker-test -c2 -twav
```

### Screen Setup
1. Install Adafruit PiTFT capacitive touch screen:
```
git clone https://github.com/adafruit/Raspberry-Pi-Installer-Scripts.git
cd Raspberry-Pi-Installer-Scripts
chmod +x adafruit-pitft.py
sudo -E env PATH=$PATH python3 adafruit-pitft.py --display=22 --rotation=270 --install-type=mirror
```

2. Run 
```
chmod +x pitft-fbcp.sh
./pitft-fbcp.sh
```
* Select: Y → 6 → 1 → 4 (TFT 270°) → Reboot

### Cloning the repository

```
cd ~
git clone https://github.com/SpartanBatman/AliensMotionTracker.git
```

### Wiring Notes

* Compass calibration button: GPIO 20 (pin 36)

## Push buttons:

* Short press = reboot, long press ≥ 2s = shutdown → GPIO 23 (pin 16)
* Shared ground for compass, buttons, LEDs
* 5V for LEDs, 3V shared for compass
* Compass SDA/SCL smoothing: 2× 4.7kΩ resistors recommended
* Avoid rapid repeated presses on the compass button — multiple fast presses can trigger calibration mode. Not a bug or a problem but you will have to wait for calibration mode to exit.

### Startup scripts

* Located in AliensMotionTracker/scripts
1. Make auto-start.sh executable `chmod +x /home/pi/AliensMotionTracker/scripts/auto-start.sh`
2. Add startup tasks via crontab:
```
crontab -e
```
* Add these lines:
```
@reboot /usr/bin/python3 /home/pi/AliensMotionTracker/scripts/init_compass.py
@reboot /home/pi/AliensMotionTracker/scripts/auto-start.sh &
@reboot /usr/bin/python3 /home/pi/AliensMotionTracker/scripts/shutdown.py &
```

### Audio Device Note

* Your audio card number may differ. Check with:
```
aplay -l
```
* Adjust AUDIODEV=hw:X,Y in auto-start.sh accordingly.