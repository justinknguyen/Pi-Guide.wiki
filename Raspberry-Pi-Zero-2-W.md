# Table of Contents
* [Setting up the Raspberry Pi Zero 2 W](#Setting-up-the-Raspberry-Pi-Zero-2-W) <br>
* [Installed Programs](#Installed-Programs)<br>
  * [Room Assistant](#Room-Assistant)<br>
  * [Mosquitto](#Mosquitto)<br>
  * [Watchdog](#Watchdog)<br>
  * [XRDP](#XRDP)<br>
  * [Pi-Hole](#Pi-Hole)<br>
* [Potential Programs](#Potential-Programs)<br>
  * [RetroPie](#RetroPie)<br>

# Setting up the Raspberry Pi Zero 2 W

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
Network-wide ad-blocking with recursive DNS and full IPv4/IPv6 support. The Pi 4 acts as the master server, while the Pi Zero 2 W acts as the slave server (i.e., when the master is down, internet traffic will to redirected to the slave).

# Potential Programs
## RetroPie
An emulator that includes a vast library of retro gaming consoles.