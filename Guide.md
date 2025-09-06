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

* Next you'll need fbcp

``git clone https://github.com/tasanakorn/rpi-fbcp
cd rpi-fbcp
mkdir build
cd build
cmake ..
make
sudo install fbcp /usr/local/bin/fbcp``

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

``sudo python3 i2samp.py`` > y > y > reboot
Repeat this twice

* Edit the config
``sudo rm /etc/asound.conf
sudo nano /etc/asound.conf``

Paste in

`pcm.!default {`
    `type hw`
    `card 1`
    `device 0`
`}`

`ctl.!default {`
    `type hw`
    `card 1`
`}`

* Git clone my repo to your device, mine was installed to a folder named AliensMotionTracker-master.
* _Optional_ Edit `sudo nano /etc/ssh/ssh_config` and un-comment ConnectionTimeout. This fixed a bug where SSH would randomly disconnect for me. You'll need to restart the ssh service with `sudo service ssh restart` or reboot the device in the next step. You may not have this bug but it is useful to know how to bypass.
* Wire the device up as per the instructions in the repo, the button for the trigger to add an alien blip and enter compass calibration needs to be wired to Pin 36 (GPIO 20).
* To do a speaker test run ``speaker-test -c2 -twav`` you should have audio.
* I had issues with Pygame ignoring the audio so declared it environmental vars 

``SDL_AUDIODRIVER=alsa AUDIODEV=hw:1,0 python3 /home/pi/AliensMotionTracker-master/main.py``

### Screen setup

* [Adafruit Capacitive touch screen](https://learn.adafruit.com/adafruit-2-8-pitft-capacitive-touch/easy-install-2) and follow the installer script, adafruit-pitft.py which is in the Raspberry-Pi-Installer-Scripts directory you cloned earlier.

``git clone https://github.com/adafruit/Raspberry-Pi-Installer-Scripts.git``

* Change into the Raspberry-Pi-Installer-Scripts directory and run the following command. Reboot when done.

``sudo -E env PATH=$PATH python3 adafruit-pitft.py --display=22 --rotation=270 --install-type=mirror``

* I also made sure that the config had the following line instead as the capacitive touch part of the screen interefered with the compass on the i2c.
``dtoverlay=pitft22, rotate=90, speed=32000000,fps=30``

* Finally I created a bash file called auto-start.sh

``nano auto-start.sh``

* Paste in ``SDL_AUDIODRIVER=alsa AUDIODEV=hw:1,0 python3 /home/pi/AliensMotionTracker-master/main.py``
* Set the script to executable ``chmod +x auto-start.sh``
* Create a Cron job to run the script on startup
``crontab -e`` and paste in the following line at the end ``@reboot /home/pi/launch_tracker.sh > /home/pi/tracker.log 2>&1``



