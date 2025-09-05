### Hardware:

* Raspberry Pi Zero 2 w (https://thepihut.com/products/raspberry-pi-zero-2)
* 40mm Speaker - 4 Ohm 3w (https://thepihut.com/products/speaker-40mm-diameter-4-ohm-3-watt)
* Adafruit I2S 3w Class D Amp max98357a (https://thepihut.com/products/adafruit-i2s-3w-class-d-amplifier-breakout-max98357a)
* Waveshare 2.4" LCD module 240x320 (https://thepihut.com/products/2-4-lcd-display-module-240x320)
* Ultrasonic distance sensor HCSR04 (https://thepihut.com/products/ultrasonic-distance-sensor-hcsr04)

### Software:

* PiOS Lite Bookworm x64: https://www.raspberrypi.com/software/operating-systems/
* Pi Imager: https://www.raspberrypi.com/software/
* Putty: https://www.putty.org/

### Guide:

* Format the SD Card and install the PiOS Lite with Pi Imager. Once imaged and you have booted into the Pi.

Run:

``sudo apt update && sudo apt upgrade -y \
  sudo raspi-config``

Setup in raspi-config the following


* Git clone my repo to your device, mine was installed to a folder named AliensMotionTracker-master.
* _Optional_ Edit `sudo nano /etc/ssh/ssh_config` and un-comment ConnectionTimeout. This fixed a bug where SSH would randomly disconnect for me. You'll need to restart the ssh service with `sudo service ssh restart` or reboot the device in the next step.
* Follow Martinr1000 guide as directed.
* Martinr1000 instructions until you to use the i2samp.sh script. The URL no longer works in his guide. 
* Instead it's been replaced with .PY file that does the same: https://github.com/adafruit/Raspberry-Pi-Installer-Scripts/blob/main/i2samp.py
* Set to executable `chmod +x i2samp.py` and then ran the file with `sudo ./i2samp.py`. I had to run this twice

### First boot:




### Libraries:

* ``sudo apt-get install -y \
    python3-pip \
    python3-dev \
    python3-numpy \
    python3-pil \
    python3-smbus \
    libopenjp2-7 \
    libatlas-base-dev \
    libtiff5 \
    liblcms2-2 \
    libwebp6 \
    tcl8.6 \
    tk8.6 \
    libharfbuzz0b \
    git \
    omxplayer \
    libsdl1.2debian \
    libsdl-image1.2 \
    libsdl-ttf2.0-0 \
    libsdl-mixer1.2 ``

``sudo apt-get install -y \
    python3-pip \
    python3-dev \
    python3-numpy \
    python3-pil \
    python3-smbus \
    libopenjp2-7 \
    libatlas-base-dev \
    libtiff5 \
    liblcms2-2 \
    libwebp6 \
    tcl8.6 \
    tk8.6 \
    libharfbuzz0b \
    git \
    omxplayer \
    libsdl1.2debian \
    libsdl-image1.2 \
    libsdl-ttf2.0-0 \
    libsdl-mixer1.2 ``