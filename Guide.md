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

### Libraries:

* ``sudo apt install python3-dev python3-pip \
  libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
  libsmpeg-dev libportmidi-dev libavformat-dev libswscale-dev \
  libjpeg-dev libfreetype6-dev``

### Guide:

* Format the SD Card and install the PiOS Lite with Pi Imager.
* Using Imager, configure the Pi with a username and password, enable SSH. Once configured, write the image to disk.
* _Optional_ - You can follow this guide for setting up and accessing the device via SSH: https://www.raspberrypi.com/documentation/computers/remote-access.html#passwordless-ssh-access and https://pimylifeup.com/raspberry-pi-ssh-keys/
* Once completed you can then begin updating and upgrading PiOS with `sudo apt-get update && sudo apt-get upgrade -y`
* Enable SPI and I2C in `sudo raspi-config` > `Interfaces` and reboot.
* Edit `sudo nano /etc/ssh/ssh_config` and un-comment ConnectionTimeout. This fixed a bug where SSH would randomly disconnect for me. You'll need to restart the ssh service with `sudo service ssh restart` or reboot the device in the next step.
* Run `sudo rpi-update` and `sudo apt-get install libraspberrypi-dev raspberrypi-kernel-headers` this corrected an issue with the fbcp commands used later. ([https://raspberrypi.stackexchange.com/questions/36121/fatal-error-bcm-host-h-no-such-file-or-directory-compilation-terminated](https://raspberrypi.stackexchange.com/questions/36121/fatal-error-bcm-host-h-no-such-file-or-directory-compilation-terminated))
* Follow Martinr1000 guide as directed.
* Martinr1000 instructions tell you to use the i2samp.sh script but the URL no longer works. Instead it's been replaced with .PY file that does the same: https://github.com/adafruit/Raspberry-Pi-Installer-Scripts/blob/main/i2samp.py
* Setup a virtual python environment. I did this within the AliensMotionTracker directory, install adafruit-shell.
* I had some issues running the .PY file in the environment so modified it with `#!/home/pi/AliensMotionTracker/Aliens/bin/python` at the top of the file. Set to executable `chmod +x i2samp.py` and then ran the file with `sudo ./i2samp.py`.
* Make sure to install `sudo apt install libsdl2-mixer-2.0-0 && sudo apt install libsdl2-ttf-2.0-0 && sudo apt install libsdl2-image-2.0-0 -y` and then within the virtual environment install pygame as well `pip3 install pygame`