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

``sudo apt update -y && sudo raspi-config``

Setup in raspi-config the following

* System Options > Boot / Auto-Login > Console Autologin 
* Interface > SPI > Yes
* Interface > I2C > Yes
* Advanced Options > Expand Filesystem
* Finish > Reboot > No

* Install the following Linux Libs

``sudo apt-get install -y 
    python3-pip 
    python3-dev 
    python3-numpy 
    python3-pil 
    python3-smbus 
    libopenjp2-7 
    libatlas-base-dev 
    libtiff5 
    liblcms2-2 
    libwebp6 
    tcl8.6 
    tk8.6 
    libharfbuzz0b 
    git 
    cmake
    omxplayer 
    libsdl1.2debian 
    libsdl-image1.2 
    libsdl-ttf2.0-0 
    libsdl-mixer1.2``

* Then
``python3 -m pip install --upgrade pip``

* Then install the following Pip3 libs (I know you shouldn't run these as Sudo but this isn't a production device in a business, it's a movie prop).

``sudo pip3 install smbus2 
    luma.core 
    luma.oled 
    adafruit-blinka 
    adafruit-circuitpython-framebuf 
    adafruit-ili9341 
    adafruit-circuitpython-motor 
    adafruit-circuitpython-ads1x15 
    adafruit-python-shell 
    circuitpython-qmc5883l 
    Click 
    pygame==1.9.4``

* ``sudo reboot now``

* MartinR1000 instructions for i2samp.sh no longer work, the URL is broken. Instead adafruit provide a Pi Installer series of scripts that include i2samp.py.

``git clone https://github.com/adafruit/Raspberry-Pi-Installer-Scripts``

* Once downloaded change into the Raspberry-Pi-Installer-Scripts directory and ``chmod +x i2samp.py``.

``sudo python3 i2samp.py`` > y > n > reboot
Repeat this twice

* Git clone my repo to your device, mine was installed to a folder named AliensMotionTracker.
* Wire the device up as per the instructions in the repo, the button for the trigger to add an alien blip and enter compass calibration needs to be wired to Pin 36 (GPIO 20).
* For the compass I put 2 4.7ohm resistors on the SDA and SCL lines to smooth the screen rotation.
* To do a speaker test run ``speaker-test -c2 -twav`` you should have audio.

* Note, your audio device might be on a different card number, you can use ``aplay -l`` to find out. Change AUDIODEV=hw1,0 to 0,0 or whatever your respective card number is.

### Screen setup

* [Adafruit Capacitive touch screen](https://learn.adafruit.com/adafruit-2-8-pitft-capacitive-touch/easy-install-2) and follow the installer script, adafruit-pitft.py which is in the Raspberry-Pi-Installer-Scripts directory you cloned earlier.

``git clone https://github.com/adafruit/Raspberry-Pi-Installer-Scripts.git``

* Change into the Raspberry-Pi-Installer-Scripts directory and run the following command.

``sudo -E env PATH=$PATH python3 adafruit-pitft.py --display=22 --rotation=270 --install-type=mirror``

* I next ran ``sudo bash pitft-fbcp.sh`` and selected:
* Y > 6 > 1 > 4 (TFT 270 degrees) > reboot

* Finally I created a bash file called auto-start.sh. This was saved to the /home/pi directory.

#!/bin/sh
# launcher.sh
# navigate to home directory, then to this directory, then execute python script, then back home

sleep 10
fbcp &
sudo SDL_AUDIODRIVER=alsa AUDIODEV=hw:0,0 SDL_VIDEODRIVER=fbcon SDL_FBDEV=/dev/fb1 python3 /home/pi/AliensMotionTracker/main.py

* Paste in ``SDL_AUDIODRIVER=alsa AUDIODEV=hw:1,0 python3 /home/pi/AliensMotionTracker-master/main.py``
* Set the script to executable ``chmod +x auto-start.sh``
* Create a Cron job to run the script on startup
``crontab -e`` and paste in the following line at the end ``@reboot /home/pi/launch_tracker.sh > /home/pi/tracker.log 2>&1``

And that is it. You _should_ now have a working tracker.



