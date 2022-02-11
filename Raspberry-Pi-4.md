# Table of Contents
* [Setting up the Raspberry Pi 4](#Setting-up-the-Raspberry-Pi-4) <br>
* [Installed Programs](#Installed-Programs)<br>
  * [Watchdog](#Watchdog)<br>
  * [XRDP](#XRDP)<br>
  * [Docker](#Docker)<br>
  * [Portainer](#Portainer)<br>
  * [Home Assistant](#Home-Assistant)<br>
  * [Grafana](#Grafana)<br>
  * [Pi-Hole](#Pi-Hole)<br>
  * [PiVPN](#PiVPN)<br>
* [Potential Programs](#Potential-Programs)<br>
  * [NGINX](#NGINX)<br>
  * [CUPS](#CUPS)<br>

# Setting up the Raspberry Pi 4

# Installed Programs
The following programs should be installed and configured in the order listed.
## Watchdog 
Reboot the Pi when there is a hardware failure.
## XRDP 
Remote desktop. Everything can be done via SSH terminal, but the option to remote desktop in is nice.
## Docker 
Containerize certain programs for easy removal. Finding guides for docker container programs are harder than finding guides to normally install programs. The benefit for docker is being able to quickly and easily remove the entire program, which is much harder than normally installed programs. Installing docker containers can be easier also as there is a less chance of it conflicting with other programs.
## Portainer 
Provides GUI for docker containers to easily manage.
## Home Assistant 
Can connect anything "smart" into one single app for a unified Smart Home. Main benefit is being able to integrate into Apple HomeKit.
## Grafana 
Monitor the Pi hardware; mainly CPU temp/load and storage.
## Pi-Hole 
Network-wide ad-blocking with recursive DNS and full IPv4/IPv6 support. The Pi 4 acts as the master server, while the Pi Zero 2 W acts as the slave server (i.e., when the master is down, internet traffic will to redirected to the slave).
## PiVPN 
Turn the Pi into a VPN server. When connected to any public network, being able to VPN to the Pi at home provides you with security/privacy and all access to your home network (i.e., essentially connected to your home WiFi network while away from home).

# Potential Programs
These programs are interesting but I do not see any use for it for now.
## NGINX
Create your own website hosted on your Pi.
## CUPS
Turn any wired/old printer into wireless printer.