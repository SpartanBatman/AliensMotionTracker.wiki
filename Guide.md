Hardware:

Software:

* PiOS Lite Bookworm x32: https://www.raspberrypi.com/software/operating-systems/
* Pi Imager: https://www.raspberrypi.com/software/
* Putty: https://www.putty.org/

Guide:

* Format the SD Card and install the PiOS with Pi Imager.
* Using Imager, configure the Pi with a username and password, enable SSH. Once configured, write the image to disk.
* _Optional - _You can follow this guide for setting up and accessing the device via SSH: https://www.raspberrypi.com/documentation/computers/remote-access.html#passwordless-ssh-access and https://pimylifeup.com/raspberry-pi-ssh-keys/
* Once completed you can then begin updating and upgrading PiOS with `sudo apt-get update && sudo apt-get upgrade -y`
* Enable SPI and I2C in `sudo raspi-config` > `Interfaces` and reboot.