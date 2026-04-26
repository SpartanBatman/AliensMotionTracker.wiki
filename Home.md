![Aliens movie logo.](https://upload.wikimedia.org/wikipedia/commons/c/c6/Aliens-logo.svg)

# M314 Colonial Marine Motion Tracker

Bring the iconic **M314 Motion Tracker** from *Aliens* into the real world! This prop faithfully recreates the look, sound, and compass functionality of the device used by Colonial Marines.

---

## Credits

This project was inspired by the amazing work of **MartinR1000**:  [GitHub Repository](https://github.com/martinr1000/AliensMotionTracker/tree/master)

Additional resources that influenced this project:

- **Weyland-Yutani Logo** created by Marrowbone:  [YouTube Video](https://www.youtube.com/watch?v=Ew5Pk1K_0Z8)  

- **3D Model Remix** by DrMorbius:  [Thingiverse – Colonial Marines Motion Tracker](https://www.thingiverse.com/thing:1733311/files)

- **My Instagram** (https://www.instagram.com/twotailsworkshop) - I have images and videos of the build process here.

---

## Hardware

**Core Components:**

- Raspberry Pi Zero 2 W  
- 16GB MicroSD Card (with PiOS Buster)  
- Adafruit 2.8" PiTFT Plus (Capacitive Touch) – ILI9341 driver  
- GY-271 QMC5883L Magnetometer (Compass)  
- USB Audio Adapter (e.g. Sabrent USB Audio)
- PAM8403 Amplifier (or similar small 5V amp) 
- 40mm 4 Ohm 3W Speaker  
- Physical Control Buttons (wired via GPIO and GPIOzero)  

**Other Electronics:**

- GPIO Extender / T-Board + Ribbon Cable (for easier wiring)  
- Jumper wires / Dupont cables  
- Resistors for buttons (if needed, depending on pull-up configuration)  

---

## Software

The tracker runs on **Raspbian Buster (2021-12-02)** for compatibility with existing libraries and simplicity for a movie prop environment.  

Key software features:

- Touchscreen display and HUD rendering  
- Real-time compass heading with smoothing  
- Button-controlled interactions for “contacts” and calibration  
- Sound effects using I2S amplifier and speaker  
- Automatic startup and shutdown scripts  

---

## Installation & Setup

1. **Flash Raspbian Buster Lite** onto the SD card using Raspberry Pi Imager.  
2. **Enable SPI and I2C** via `raspi-config`.  
3. **Install required Linux and Python packages** (see repo `requirements.txt`).  
4. **Clone this repository** into `/home/pi/AliensMotionTracker/`.  
5. **Wire hardware** according to the instructions provided in the repo.  
6. **Set up auto-start scripts** to launch the tracker and initialize the compass on boot.  
7. **Optional:** Configure a shutdown/reboot button for safe power control.  

> Detailed wiring diagrams, button mapping, and setup instructions can be found in the repository README. I attempted to use the Max amp as MartinR1000 used but I had problems with l2c lines, I switched to an external USB audio amp which worked first time. 

---

## Usage

- Power on the tracker — HUD appears automatically.  
- Press the contact button to add or manipulate “alien” blips on screen.  
- Hold the compass button to enter calibration mode.  
- Short press the shutdown button to reboot, long press to power off.  

---

## What I would do differently

If I was going to build this again, I would:

- Put the speaker in the main body and run the wires to the amp via the rubber hose that connects the screen to the body.
- Add resistors to the magnetometer to smooth it out on the screen.
- Put the LED in the main body, this frees some space in the screen.
- Add a discrete USB A slot that connects to the battery pack so that it can be charged without taking the bottom off. Just plug and charge.
- I scaled this up 40% to accommodate the bigger screen, but this was my first build so I am/was highly inexperienced. I would aim to only increase it by 20% next time as the 3D model feels a bit too small at 100%

## Acknowledgements

For **Jo**, whose memory inspired and drove me to build this.

---