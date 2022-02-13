# Table of Contents
* [Getting Started](#Getting-Started) <br>
  * [Building the Raspberry Pi Zero 2 W](#Building-the-Raspberry-Pi-Zero-2-W)<br>
  * [Setting up the Raspberry Pi Zero 2 W](#Setting-up-the-Raspberry-Pi-Zero-2-W) <br>
* [Installed Programs](#Installed-Programs)<br>
  * [Room Assistant](#Room-Assistant)<br>
  * [Mosquitto](#Mosquitto)<br>
  * [Watchdog](#Watchdog)<br>
  * [XRDP](#XRDP)<br>
  * [Pi-Hole](#Pi-Hole)<br>
* [Potential Programs](#Potential-Programs)<br>
  * [RetroPie](#RetroPie)<br>

***
# Getting Started
The following model was purchased from CanaKit:
## Building the Raspberry Pi Zero 2 W
A good YouTube video for building and setting it up: https://www.youtube.com/watch?v=NjQtP0NVcJ4
## Setting up the Raspberry Pi Zero 2 W
### Setup with Monitor (Recommended)
Use your computer to install Raspberry Pi OS directly, download the Raspberry Pi Imager from https://www.raspberrypi.com/software/. Choose "Raspberry Pi OS (64-bit)". <br>
<ins>Note:</ins> If you want to install [RetroPie](https://retropie.org.uk/), then you'll need to install "Raspberry Pi OS (Legacy)". RetroPie doesn't work on Bullseye (newest version), only on Buster for now. <br><br>
Once imaged onto the MicroSD card, insert it in the Pi and then connect your mouse, keyboard, and HDMI cable to continue setup using a monitor and the Pi desktop. Once done, enable SSH under Preferences>Raspberry Pi Configuration>Interfaces. <br><br>
**Recommendations**<br>
It’s best to connect the Pi by ethernet as the WiFi card is a little slow. You should also set a static IP address for the Pi in your router settings so it doesn’t change. Having the IP address static is essential to keep all your programs working. <br><br>
**Troubleshooting** <br>
In rare cases, connecting to the monitor won't display anything. If so, try [Setup Headless](#Setup-Headless) or follow this website https://windowsreport.com/raspberry-pi-hdmi-not-working/ by uncommenting the following lines in `boot/config.txt` of the MicroSD card:
* hdmi_force_hotplug=1
* hdmi_drive=2 
<br><br>

### Setup Headless
If you want to setup the Pi headless (via SSH terminal instead of a monitor and Pi desktop), you need to enable SSH and Internet prior to inserting the MicroSD card into the Pi. This website provides a good guide on how to enable SSH and Internet headless https://pimylifeup.com/headless-raspberry-pi-setup/. <br><br>
You can download the required files for SSH and Internet here:
* [ssh](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/ssh) <br>
* [wpa_supplicant.conf](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/wpa_supplicant.conf) 
<br><br>
Once you enable SSH through either of the above methods, download a terminal to SSH into the Pi, such as PuTTY https://www.putty.org/. This is how we’ll manage the Raspberry Pi from now on instead of using the Pi desktop.
<br><br>

### Change Password
If you setup the Pi with a monitor, you would have been presented with the option to change your password. If you setup the Pi headless, you will need to SSH into the Pi using PuTTY with the Pi's IP address. The IP address of the Pi can be found under your router settings. <br><br>
The default username is `pi` and the password is `raspberry`. <br>
Once you SSH in, type the following to change your password:
`passwd`

# Installed Programs
The following programs should be installed and configured in the order listed.
## Room Assistant
Using BluetoothLowEnergy (BLE) to detect the distance away from the Pi using a BLE compatible device. This can be used to detect room presence and integrate with Home Assistant to setup smart home automations.
## Mosquitto 
MQTT communication. This is how the Pi Zero 2 W can communicate with the Pi 4 and provide Room Assistant data (on Pi Zero 2 W) to Home Assistant (on Pi 4).
## Watchdog 
Reboot the Pi when there is a hardware failure.
## XRDP
Remote desktop. Everything can be done via SSH terminal, but the option to remote desktop in is nice.
## Pi-Hole
Network-wide ad-blocking with recursive DNS and full IPv4/IPv6 support. The Pi 4 acts as the master server, while the Pi Zero 2 W acts as the slave server (i.e., when the master is down, internet traffic will be redirected to the slave).

# Potential Programs
## RetroPie
An emulator that includes a vast library of retro gaming consoles.