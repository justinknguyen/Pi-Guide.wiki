# Table of Contents
* [Getting Started](#Getting-Started) <br>
  * [Building the Raspberry Pi Zero 2 W](#Building-the-Raspberry-Pi-Zero-2-W) <br>
  * [Setting up the Raspberry Pi Zero 2 W](#Setting-up-the-Raspberry-Pi-Zero-2-W) <br>
* [Installed Programs](#Installed-Programs)<br>
  * [Unattended-Upgrades](#Unattended-Upgrades)<br>
  * [Watchdog](#Watchdog)<br>
  * [Docker](#Docker)<br>
  * [Portainer](#Portainer)<br>
  * [Room Assistant (Retired)](#Room-Assistant)<br>
  * [Mosquitto](#Mosquitto)<br>
  * [Pi-Hole, Gravity Sync, and keepalived](#Pi-Hole-Gravity-Sync-and-keepalived)<br>
  * [Hyperion](#Hyperion)<br>
  * [diyHue](#diyHue)<br>

[Guide for Raspberry Pi 4](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-4)

***
# Getting Started
The following model was purchased from CanaKit: https://www.canakit.com/raspberry-pi-zero-2-w.html
* Raspberry Pi Zero 2 W Board
* 64 GB Samsung EVO+ MicroSD Card
* 2.5A Power Supply
* Self cooling Aluminum Pi Zero Case
* USB OTG Cable
* Mini HDMI Adapter
## Building the Raspberry Pi Zero 2 W
A good YouTube video for building and setting it up: https://www.youtube.com/watch?v=NjQtP0NVcJ4 <br><br>
If you try connecting the included Micro HDMI adapter with the Flirc case on, you'll notice it won't fit. Simply shave down the outer trim of the adapter until it fits.

## Setting up the Raspberry Pi Zero 2 W
### Option 1: Setup Headless (Recommended)
If you want to setup the Pi headless (via SSH terminal instead of a monitor and Pi desktop), in the Raspberry Pi Imager, choose "Raspberry Pi OS Lite (64-bit)". Then in the Advanced options page, enable SSH and Internet.

You could also manually enable SSH and Internet. This website provides a good guide on how to enable SSH and Internet headless https://pimylifeup.com/headless-raspberry-pi-setup/. <br><br>
You can download the required files for SSH and Internet here:
* [ssh](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/ssh) <br>
* [wpa_supplicant.conf](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/wpa_supplicant.conf) 

**Recommendations**<br>
You should set a static IP address for the Pi in your router settings so it doesn’t change. Having the IP address static is essential to keep all your programs working. <br><br>

### Option 2: Setup with Monitor
Use your computer to install Raspberry Pi OS directly, download the Raspberry Pi Imager from https://www.raspberrypi.com/software/. In the Imager, choose "Raspberry Pi OS (64-bit)". <br>

Once imaged onto the MicroSD card, insert it in the Pi and then connect your mouse, keyboard, and HDMI cable to continue setup using a monitor and the Pi desktop. Once done, enable SSH under `Preferences > Raspberry Pi Configuration > Interfaces`. <br><br>
**Recommendations**<br>
You should set a static IP address for the Pi in your router settings so it doesn’t change. Having the IP address static is essential to keep all your programs working. <br><br>
**Troubleshooting** <br>
In rare cases, connecting to the monitor won't display anything. If so, try [Setup Headless](#Setup-Headless) or follow this website https://windowsreport.com/raspberry-pi-hdmi-not-working/ by uncommenting the following lines in `boot/config.txt` of the MicroSD card:
* hdmi_force_hotplug=1
* hdmi_drive=2 
<br><br>
<!-- -->

***********
Once you enable SSH through either of the above methods, download a terminal to SSH into the Pi, such as PuTTY https://www.putty.org/. This is how we’ll manage the Raspberry Pi from now on instead of using the Pi desktop.
***********

### Optional: Change Password
If you setup the Pi with a monitor or headless with the Advanced options, you would have been presented with the option to change your password. If you setup the Pi headless manually, you will need to SSH into the Pi using PuTTY with the Pi's IP address. The IP address of the Pi can be found under your router settings. <br><br>
The default username is `pi` and the password is `raspberry`. <br>
Once you SSH in, type the following to change your password:
`passwd`
<br><br>

### Optional: Change Hostname
This could’ve been set in the Advanced options page of the Imager. The steps to change the hostname after the fact is listed below.
1. SSH into Pi, and open the following file by entering:
    ```
    sudo nano /etc/hosts
    ```
2. At the bottom, change `raspberrypi` to whatever name you want for the Pi.
3. To save the file, press `Ctrl+X` then `Y` then `Enter`.
4. Next, open another file by entering:
    ```
    sudo nano /etc/hostname
    ```
5. Change `raspberrypi` to whatever name you want for the Pi.
6. To save the file, press `Ctrl+X` then `Y` then `Enter`.
7. Reboot:
    ```
    sudo reboot
    ```

***

# Installed Programs
The following programs should be installed and configured in the order listed. On Windows, PuTTY will be used to SSH into the Pi and install everything. On Mac, use Termius. Again, when you SSH into the Pi, the default username is `pi` and the password is `raspberry`.
<br>

## Unattended-Upgrades
Automatically update and upgrade Raspberry Pi.
### Installation
1. Enter:
    ```
    sudo apt-get update
    sudo apt-get install unattended-upgrades
    ```
2. Test with a dry run:
    ```
    sudo unattended-upgrade -d -v --dry-run
    ```
3. Enable by selecting `Yes`:
    ```
    sudo dpkg-reconfigure --priority=low unattended-upgrades
    ```
### Sources
* https://www.seancarney.ca/2021/02/06/secure-your-raspberry-pi-by-enabling-automatic-software-updates/
<br>

## Watchdog 
Reboot the Pi when there is a hardware failure. The Raspberry Pi has a hardware watchdog built in that will power cycle it if the chip is not refreshed within a certain interval.
### Configuration
1. Check if you have `/dev/watchdog` by entering:
    ```
    ls -al /dev/watchdog*
    ```
    You should see something similar below:
    ```
    pi@pi4:~ $ ls -al /dev/watchdog*
    crw------- 1 root root  10, 130 Feb  9 23:22 /dev/watchdog
    crw------- 1 root root 250,   0 Feb  9 23:22 /dev/watchdog0
    ```
2. Enter: 
    ```
    sudo nano /etc/systemd/system.conf
    ```
    Then uncomment and set the following lines to:
    ```
    RuntimeWatchdogSec=10
    ShutdownWatchdogSec=10min
    ```
    What the lines above say is:
    * Refresh the hardware watchdog every 10 seconds. If for some reason the refresh fails (I believe after 3 intervals; i.e. 30s) power cycle the system.
    * On shutdown, if the system takes more than 10 minutes to reboot, power cycle the system.
3. Reboot:
    ```
    sudo reboot
    ``` 
### Testing
_Optional:_ run a "fork bomb" on your shell:
```
:(){ :|:& };:
```
Running this code will render your Raspberry Pi inaccessible until it’s reset by the watchdog. The Pi should be back up and running after a few minutes. If you notice your Pi is a little slow try rebooting it again with `sudo reboot`.
### Sources
* https://raspberrypi.stackexchange.com/questions/99584/rpi-freezes-every-now-and-then-how-to-fix-it-with-a-watchdog
* https://diode.io/raspberry%20pi/running-forever-with-the-raspberry-pi-hardware-watchdog-20202/
<br>

## Docker 
Containerize certain programs for easy removal. Finding guides for docker container programs are harder than finding guides to normally install programs. The benefit for docker is being able to quickly and easily remove the entire program, which is much harder than normally installed programs. Installing docker containers can also be easier as there is a less chance of it conflicting with other programs.
### Installation
1. Update and Upgrade:
    ```
    sudo apt-get update && sudo apt-get upgrade
    ```
2. Install Docker:
    ```
    curl -sSL https://get.docker.com | sh
    ```
3. Add a Non-Root User to the Docker Group:
    ```
    sudo usermod -aG docker pi
    ```
4. Then add permissions to the current user:
    ```
    sudo usermod -aG docker ${USER}
    ```
5. Check it running with:
    ```
    groups ${USER}
    ```
6. Reboot:
    ```
    sudo reboot
    ```
7. Install Docker-Compose:
    ```
    sudo apt-get install libffi-dev libssl-dev
    sudo apt install python3-dev
    sudo apt-get install -y python3 python3-pip
    ```
8. Once python3 and pip3 are installed, run:
    ```
    sudo pip3 install docker-compose
    ```
9. Enable the Docker system service to start your containers on boot:
    ```
    sudo systemctl enable docker
    ```
### Testing
Test by running the Hello World container:
```
docker run hello-world
```
### Sources
* https://dev.to/elalemanyo/how-to-install-docker-and-docker-compose-on-raspberry-pi-1mo
<br>

## Portainer 
Provides GUI for docker containers to easily manage.
### Installation
1. Update and Upgrade:
    ```
    sudo apt update
    sudo apt upgrade
    ```
2. Install Portainer
    ```
    sudo docker pull portainer/portainer-ce:latest
    ```
3. Run Portainer
    ```
    sudo docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
    ```
A few of the big things we do here is first define the ports we want Portainer to have access to. In our case, this will be port 9000. 
We assign this docker container the name “portainer” so we can quickly identify it if we ever needed.
Additionally, we also tell the Docker manager that we want it to restart this Docker if it is ever unintentionally offline.
### Testing
You can now access the WebUI by typing `[PIIPADDRESS]:9000` into your search bar. Follow the link under Sources to learn how to use Portainer.
### Sources
* https://pimylifeup.com/raspberry-pi-portainer/
<br>

## Room Assistant
Using BluetoothLowEnergy (BLE) to detect the distance away from the Pi using a BLE compatible device. This can be used to detect room presence and integrate with Home Assistant to setup smart home automations.
### Installation
You may want to disable Pi-Hole temporarily before proceeding.
1. Create a new folder to store your room-assistant files in with:
    ```
    mkdir -p ~/room-assistant/config
    ```
2. Create a new config file with:
    ```
    nano ~/room-assistant/config/local.yml
    ```
3. Paste the following in with the proper replacements (click on the second link under Sources to learn how to use BLE and configure with your iPhone):
    ```
    global:
    integrations:
        - homeAssistant
        - bluetoothClassic
    homeAssistant:
    mqttUrl: 'mqtt://homeassistant.local:1883'
    mqttOptions:
        username: youruser
        password: yourpass
    bluetoothClassic:
    addresses:
        - <bluetooth-mac-of-device-to-track>
    ```
4. To save the file, press `Ctrl+X` then `Y` then `Enter`. You can now follow the steps outlined under [How to Setup Room Assistant (on Pi Zero 2 W) with Home Assistant (on Pi 4)](#How-to-Setup-Room-Assistant-on-Pi-Zero-2-W-with-Home-Assistant-on-Pi-4).
5. Create the docker-compose file with:
    ```
    nano ~/room-assistant/docker-compose.yml
    ```
6. Paste the following in and save: 
    ```
    version: '3'
    services:
    room-assistant:
        image: mkerix/room-assistant
        restart: unless-stopped
        network_mode: host
        privileged: true
        volumes:
        - /var/run/dbus:/var/run/dbus
        - /home/pi/room-assistant/config:/room-assistant/config
    ```
7. cd into the room-assistant directory:
    ```
    cd ~/room-assistant
    ```
8. Install Room Assistant:
    ```
    docker-compose up
    ```
9. Check Portainer if Room Assistant is running correctly.
### How to Setup Room Assistant (on Pi Zero 2 W) with Home Assistant (on Pi 4)
Head to [Mosquitto](#Mosquitto) and complete the steps. After completing, login to the WebUI of Home Assistant and head over to Configuration>Devices & Services. Next, add the "MQTT" integration and set the following fields to:
* Broker: [PIIPADDRESS]
  * IP address of Pi 4.
* Port: 1883
* Username: [USERNAME]
  * What you created while setting up Mosquitto.
* Password: [PASSWORD]
  * What you created while setting up Mosquitto.
<!-- -->
Within your Room Assistant config file (Step 3 of Configuration), replace `homeassistant.local` with the IP address of Pi 4. <br><br>
Finally, follow this YouTube video to learn how to setup simple cards and automations in Home Assistant with Room Assistant: https://www.youtube.com/watch?v=x5ublCxDDWE&t=379s.
### Optional: Install Beta Version
1. Edit `docker-compose.yml` to:
    ```
    sudo nano ~/room-assistant/docker-compose.yml
    ```
    ```
    version: '3'
    services:
    room-assistant:
        image: mkerix/room-assistant:beta
        restart: unless-stopped
        network_mode: host
        privileged: true
        volumes:
        - /var/run/dbus:/var/run/dbus
        - /home/pi/room-assistant/config:/room-assistant/config
    ```
2. cd to where the `docker-compose.yml` is and enter:
    ```
    docker-compose stop && docker-compose up
    ```
### Troubleshooting
Sometimes Room Assistant bluetooth communication stops working (perhaps due to updating/reinstalling NodeJS). Run the following command to fix it:
```
sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```
you may also rerun the following commands:
```
sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
sudo setcap cap_net_raw+eip $(eval readlink -f `which hcitool`)
sudo setcap cap_net_admin+eip $(eval readlink -f `which hciconfig`)
```
Restart the Pi once finished.
### Sources
* https://www.room-assistant.io/guide/quickstart-docker.html
* https://www.room-assistant.io/guide/quickstart-pi.html#configuring-room-assistant
* https://www.room-assistant.io/integrations/bluetooth-low-energy.html#settings
* https://www.youtube.com/watch?v=x5ublCxDDWE&t=379s
<br>

## Mosquitto 
MQTT communication. This is how the Pi Zero 2 W can communicate with the Pi 4 and provide Room Assistant data (on Pi Zero 2 W) to Home Assistant (on Pi 4). <br><br>
**Disclaimer** <br>
This will NOT be installed on the Pi Zero 2 W, instead it will be installed on the Pi 4. This guide is placed here for convenience with setting up with Room Assistant.
### Installation
1. SSH into Pi 4 and enter:
    ```
    sudo apt update
    sudo apt upgrade
    ```
2. Install Mosquitto:
    ```
    sudo apt install mosquitto mosquitto-clients
    ```
3. Check status:
    ```
    sudo systemctl status mosquitto
    ```
### Configuration
1. Create a username and password. This will be used for Home Assistant:
    ```
    mosquitto_passwd -c passwordfile [USERNAME]
    ```
2. Edit the config file:
    ```
    sudo nano /etc/mosquitto/mosquitto.conf
    ```
3. Add the following lines to the bottom. This will allow you to use your Pi's IP address when testing.
    ```
    listener 1883
    allow_anonymous true
    ```
4. Reboot:
    ```
    sudo reboot
    ```
### Testing
1. On the Pi 4, enter the following:
    ```
    mosquitto_sub -h [PIIPADDRESS] -t "mqtt/pimylifeup"
    ```
2. Open up another SSH terminal into the Pi 4 (keep the other one open still), and enter the following:
    ```
    mosquitto_pub -h [PIIPADDRESS] -t "mqtt/pimylifeup" -m "Hello world"
    ```
3. You should see `Hello World` in your original terminal.
### Sources
* https://pimylifeup.com/raspberry-pi-mosquitto-mqtt-server/
* http://www.steves-internet-guide.com/mqtt-username-password-example/
<br>

## Pi-Hole, Gravity Sync, and keepalived
Network-wide ad-blocking with recursive DNS and full IPv4/IPv6 support. The Pi 4 acts as the master server, while the Pi Zero 2 W acts as the slave server (i.e., when the master is down, internet traffic will be redirected to the slave). <br><br>
**Disclaimer**<br>
To install and setup Pi-Hole follow the guide outlined under Raspberry Pi 4 here, [Pi 4: Pi-Hole](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-4#Pi-Hole). If you have Unbound on your primary Pi, install and configure Unbound on your second Pi also. One thing you should keep in mind when installing Unbound on the second Pi is the port. In the Unbound config file, change the port to `5353`. <br>

The following guide will show how to setup a second Pi as a slave server and sync between the two Pi's.
### Installation (Gravity Sync)
This install guide will begin by setting up syncing between the two Pi's. Adding adlists or whitelists in one Pi will automatically add them to the other Pi.
1. Match your settings in Pi-Hole in your second Pi with your primary Pi.
2. Disable DHCP in Pi-Hole settings.
3. SSH into second Pi and enter:
    ```
    sudo apt update && sudo apt install sqlite3 sudo git rsync ssh
    ```
4. Ensure passwordless sudo. On secondary Pi, enter:
    ```
    sudo EDITOR=nano visudo
    ```
5. Scroll down to where you see `%sudo ALL=(ALL:ALL) ALL` and comment it out with `#`. Enter the following underneath it:
    ```
    %sudo ALL=(ALL:ALL) NOPASSWD:ALL
    ```
6. To save the file, press `Ctrl+X` then `Y` then `Enter`.
7. Reboot:
    ```
    sudo reboot
    ```
8. Repeat Steps 3-7 on your primary Pi.
9. On both Pi's, enter:
    ```
    curl -sSL https://gravity.vmstan.com | bash
    ```
10. You will receive prompts to enter an IP Address and host name. On the primary Pi, enter the secondary Pi's IP Address and host name (pi), if it says the authenticity of the host can't be established, enter `yes` in the following prompt. On the secondary Pi, enter the primary Pi's IP Address and host name (pi).
### Configuration (Gravity Sync)
1. Check if there are any differences between the two Pi's in Pi-Hole by entering in the second Pi:
    ```
    gravity-sync compare
    ```
2. Pull settings from primary Pi to secondary Pi by entering in the second Pi:
    ```
    gravity-sync pull
    ```
3. You should now see adlists and whitelists synchronised between the two Pi's.
4. Next is to automate this syncing between the two Pi's on a schedule:
    ```
    gravity-sync auto
    ```
5. Optional: set sync frequency to 15 mins.
    ```
    gravity-sync auto quad
    ```
### Installation (keepalived)
keepalived is to have a High Availability setup between two Pi's, meaning, one Pi will act as the master server and the other will act as the slave server. When the master server shuts down, internet traffic will be redirected to the slave server until the master server comes back online.
1. Update:
    ```
    sudo apt update
    ```
2. Install keepalived on both Pi's:
    ```
    sudo apt install keepalived
    ```
3. Install libipset13 on both Pi's:
    ```
    sudo apt install libipset13
    ```
4. Enable keepalived on both Pi's:
    ```
    sudo systemctl enable keepalived.service
    ```
5. We will now create the pihole-FTL service check script. Run the following commands on both Pi's:
    ```
    sudo mkdir /etc/scripts
    sudo nano /etc/scripts/chk_ftl
    ```
6. Copy and paste the following in:
    ```
    #!/bin/sh

    STATUS=$(ps ax | grep -v grep | grep pihole-FTL)

    if [ "$STATUS" != "" ]
    then
        exit 0
    else
        exit 1
    fi
    ```
7. To save the file, press `Ctrl+X` then `Y` then `Enter`.
8. Enter on both Pi's:
    ```
    sudo chmod 755 /etc/scripts/chk_ftl
    ```
9. Now we will add the keepalived configuration on the primary Pi-hole machine, the Master/Active server. Change the settings according to your setup.
    ```
    sudo nano /etc/keepalived/keepalived.conf
    ```
10. Copy and paste the following in (<ins>IMPORTANT:</ins> the password you enter below has a maximum of 8 characters):
    ```
    global_defs {
        router_id pihole-dns-01
        script_user root
        enable_script_security
    }
    
    vrrp_script chk_ftl {
        script "/etc/scripts/chk_ftl"
        interval 1
        weight -10
    }
    
    vrrp_instance PIHOLE {
        state MASTER
        interface eth0
        virtual_router_id 55
        priority 150
        advert_int 1
        unicast_src_ip [PRIMARYPIIPADDRESS]
        unicast_peer {
            [SECONDARYPIIPADDRESS]
        }
    
        authentication {
            auth_type PASS
            auth_pass xxXXxxXX
        }
    
        virtual_ipaddress {
            [LANIPv4PREFIX].20/24
        }
    
        track_script {
            chk_ftl
        }
    }
    ```
Explanation of the options:
* router_id: should be an unique name, for instance your Pi-hole hostname
* state: describes which server is the Master/Active and which is the Backup/Standby server.
* interface: change this according to your network interface (e.g. eth0, ens3 etc)
* virtual_router_id: this can be any number between 0 and 255. Must be the same on the Master and Backup configs.
* priority: the master server should have a higher priority than the backup server.
* unicast_src_ip: should be the IP address of the (source) server.
* unicast_peer: should be the IP address of the other (peer) server.
* auth_pass: create your own (max 8 character) password. Must be the same on the Master and Backup configs.
* virtual_ipaddress: this will be the High Availability IP address.
11. If you have IPv6 enabled on Pi-Hole, enter the following after everything above. I suggest you double-check your IPv6 address' with `ifconfig`. (<ins>IMPORTANT:</ins> the password you enter below has a maximum of 8 characters):
    ```
    vrrp_instance PIHOLEv6 {
        state MASTER
        interface eth0
        virtual_router_id 65
        priority 150
        advert_int 1
        unicast_src_ip [PRIMARYPIIPv6ADDRESS]
        unicast_peer {
            [SECONDARYPIIPv6ADDRESS]
        }
    
        authentication {
            auth_type PASS
            auth_pass xxXXxxXX
        }
    
        virtual_ipaddress {
            [LANIPv6PREFIX]::20/64
        }
    
        track_script {
            chk_ftl
        }
    }
    ```
12. Now we will add the keepalived configuration on the secondary Pi-hole machine, the Backup/Standby server.
    ```
    sudo nano /etc/keepalived/keepalived.conf
    ```
13. Copy and paste the following in (<ins>IMPORTANT:</ins> the password you enter below has a maximum of 8 characters):
    ```
    global_defs {
        router_id pihole-dns-02
        script_user root
        enable_script_security
    }
    
    vrrp_script chk_ftl {
        script "/etc/scripts/chk_ftl"
        interval 1
        weight -10
    }
    
    vrrp_instance PIHOLE {
        state BACKUP
        interface wlan0
        virtual_router_id 55
        priority 100
        advert_int 1
        unicast_src_ip [SECONDARYPIIPADDRESS]
        unicast_peer {
            [PRIMARYPIIPADDRESS]
        }
        
        authentication {
            auth_type PASS
            auth_pass xxXXxxXX
        }
        
        virtual_ipaddress {
            [LANIPv4PREFIX].20/24
        }
        
        track_script {
            chk_ftl
        }
    }
    ```
14. If you have IPv6 enabled on Pi-Hole, enter the following after everything above. I suggest you double-check your IPv6 address' with `ifconfig`. (<ins>IMPORTANT:</ins> the password you enter below has a maximum of 8 characters):
    ```
    vrrp_instance PIHOLEv6 {
        state BACKUP
        interface wlan0
        virtual_router_id 65
        priority 100
        advert_int 1
        unicast_src_ip [SECONDARYPIIPv6ADDRESS]
        unicast_peer {
            [PRIMARYPIIPv6ADDRESS]
        }
        
        authentication {
            auth_type PASS
            auth_pass xxXXxxXX
        }
        
        virtual_ipaddress {
            [LANIPv6PREFIX]::20/64
        }
        
        track_script {
            chk_ftl
        }
    }
    ```
15. Restart keepalived on both Pi's:
    ```
    sudo systemctl restart keepalived.service
    ```
### Configuration (keepalived)
Head into your router settings and replace the DNS servers for Pi-Hole with the virtual IP address you configured with keepalived.
### Testing (keepalived)
1. Check the status of keepalived on both Pi's:
    ```
    sudo systemctl status keepalived.service
    ```
2. In your command terminal on Windows, check if both Pi's are responding by pinging them:
    ```
    ping [PRIMARYPIIPADDRESS]
    ping [SECONDARYPIIPADDRESS]
    ```
3. Now, ping the virtual IP address:
    ```
    ping [VIRTUALIPADDRESS]
    ```
4. In our case, there is a noticeable time difference between the ping from Pi 4 and Pi Zero 2 W. This is because the Pi 4 is connected by ethernet, whereas the Pi Zero 2 W is not. This makes it easy to see the switching between the two Pi's in real time. If you can't tell the difference between the two Pi's by this method, you can manually check the logs of each by entering `sudo systemctl status keepalived.service`. Start by pinging our virtual IP address constantly by entering:
    ```
    ping [VIRTUALIPADDRESS] -t
    ```
5. Now, `sudo reboot` the primary Pi and you can see the time jump up randomly; the virtual IP address switched to our secondary Pi. Once the primary Pi boots back up, we can see the time lower and become consistent. If your virtual IP address does not switch back to the primary Pi, follow the Troubleshooting steps below. 
6. Instead of rebooting to test, you could also stop and start the service on either Pi's:
    ```
    sudo systemctl stop keepalived.service
    ```
    ```
    sudo systemctl start keepalived.service
    ```
### Troubleshooting
In my case, the virtual IP address does not switch back to the primary Pi after a reboot without restarting keepalived with `sudo systemctl restart keepalived.service`. So, all we have to do is make a crontask to automate this restart when the Pi boots back up.
1. Enter on both Pi's (try without `sudo` also as files are different between the two for somereason):
    ```
    sudo crontab -e
    ```
2. Copy and paste the following in at the bottom:
    ```
    @reboot sleep 60 && sudo systemctl restart keepalived.service
    ```
3. To save the file, press `Ctrl+X` then `Y` then `Enter`.
<!-- -->
<br>

Unsure if this is needed, but I've also set a delay for when Pi-Hole starts up after a reboot by going into:
```
sudo nano /etc/pihole/pihole-FTL.conf
```
1. Then copy and paste the following in:
    ```
    DELAY_STARTUP=5
    ```
2. Another delay was added inside the keepalived config file:
    ```
    sudo nano /etc/keepalived/keepalived.conf
    ```
3. Then copy and paste the following in under `enable_script_security` at the top:
    ```
    vrrp_startup_delay 5.5
    ```
4. Finally, restart services:
    ```
    sudo service pihole-FTL restart 
    sudo systemctl restart dhcpcd 
    sudo service unbound restart
    sudo systemctl restart keepalived.service
    ```
**Important Note** <br>
I sometimes experience a problem where the second Pi gets queries even if the keepalived service is stopped. Try removing the IPv6 vrrp block from the keepalived config file, then test for any more queries. If you see no more queries, then add it back and see if it happens again. <br><br> 
If it happens again, then it’s definitely an IPv6 problem and the reason is because of the file in our router when setting up Unbound [here](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-4#getting-ipv6-to-work-with-unbound). The fix would be to keep the file but instead of the IP addresses of the Pi's, enter the IPv6 vrrp address when we setup keepalived. You should also disable router advertisement for IPv6 in router settings (this will render IPv6 unusable) then renable it after applying the IPv6 vrrp in the router file and seeing if everything seems ok.

### Sources
* https://www.youtube.com/watch?v=IFVYe3riDRA
* https://github.com/vmstan/gravity-sync
* https://www.youtube.com/watch?v=hPfk0qd4xEY&t=675s
* https://www.reddit.com/r/pihole/comments/d5056q/tutorial_v2_how_to_run_2_pihole_servers_in_ha/?sort=new
<br>

## Hyperion
Used to sync smart lights to picture on display. Far cheaper alternative to the Hue Sync Box (~$300).

### Installation
1. First we import the public key from Hyperion:
    ```
    wget -qO- https://apt.hyperion-project.org/hyperion.pub.key | sudo gpg --dearmor -o /usr/share/keyrings/hyperion.pub.gpg
    ```
2. After that we enter Hyperion-Project as source of Hyperion:
    ```
    echo "deb [signed-by=/usr/share/keyrings/hyperion.pub.gpg] https://apt.hyperion-project.org/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hyperion.list
    ```
3. Lastly, we update the package list and install Hyperion:
    ```
    sudo apt-get update && sudo apt-get install hyperion
    ```

### Parts List
* [USB 2.0 1080p 30Hz Capture Card](https://www.amazon.ca/gp/product/B08F6ZD2RK/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [HDMI Splitter, 1-in-2-out, 4k 60Hz Simultaneous Output](https://a.co/d/fNABOwW)
* 3 HDMI Cables

Total cost: ~$50 <br><br>
One HDMI cable will go from the input device (e.g., PS5 or PC) to the input port of the HDMI splitter. This is so it can output it’s video feed to both the monitor/tv and the Raspberry Pi simultaneously (that’s why we need two output ports on the splitter). The second HDMI cable will be connected from one of the output ports of the splitter to the monitor/tv. The third HDMI cable will be connected from the other output port of the splitter to the USB Capture Card, and the USB Capture Card will then be connected to the Raspberry Pi. <br><br>

### Configuration
Once, Hyperion is installed on the pi, you can access the Hyperion website using `[PIIPADDRESS]:8090`. 
1. Go to LED Instances > LED Output, and choose the controller type depending on your smart lights (e.g., philipshue), then proceed with the setup.
2. Go to Capturing Hardware and activate the USB Capture option.
3. To reduce the delay captured, I suggest changing device resolution to 640x480 and FPS to 30.
<br><br>
If you want to make it so it turns off when it detects rainbow bars, use the following settings under `Capturing Hardware`,
* Signal detection - checked
* Red signal threshold - 0
* Green signal threshold - 100
* Blue signal threshold - 0
* Signal Counter Threshold - 200
* Signal Detection VMin - 0
* Signal Detection VMax - 1
* Signal Detection HMin - 0.4
* Signal Detection HMax - 0.45

### Sources
* https://docs.hyperion-project.org/en/user/Installation.html#raspberry-pi
* https://www.youtube.com/watch?v=JvcR2td1Cso
* https://hyperion-project.org/forum/index.php?thread/11231-new-1080p-grabber-possibly-causing-delay/
* https://hyperion-project.org/forum/index.php?thread/12170-how-to-turn-off-the-rainbow-signal-when-there-is-no-signal-on-the-hdmi-grabber/

## diyHue
Turn the Raspberry Pi into another Hue Bridge for multiple entertainment areas/hue sync instances.
### Prerequisites
If you have Pi-Hole installed, you will need to change the port as diyHue will now need to use the default port (80).
1. Go to:
    ```
    sudo nano /etc/lighttpd/lighttpd.conf
    ```
2. Change the line that says `server.port = 80` to `server.port = 8080`.
3. Restart the service:
    ```
    sudo service lighttpd restart
    ```
4. You can test and access Pi-Hole's webui using `[PIIPADDRESS]:8080`.
### Installation
1. Enter the below and replace the X's with the Pi's MAC address:
    ```
    docker run -d --name diyHue --restart=always --network=host -e MAC=XX:XX:XX:XX:XX:XX -v /mnt/hue-emulator/config:/opt/hue-emulator/config diyhue/core:latest
    ```
2. Check the container is running using Portainer.
### Configuration
1. Access the webui using `[PIIPADDRESS]`.
2. Open up the Hue App on your phone, and go to `Settings` > `My Hue System`, and then add your diyHue bridge. When it prompts to press the link button, go to the diyHue webui and click on `Link Button` tab and press Link App.
3. If the Hue App says the bridge needs to be updated, go back to the webui and click on `Bridge` tab, and from there, you can emulate the diyHue bridge's software version to trick the Hue App.
4. If the Hue App says the bridge cannot be found, try manually entering the Pi's IP Address to search for it.
5. Once the diyHue bridge is setup in the app, go back to the webui and click on `Hue Bridge` tab, and enter the official Hue Bridge's IP Address, then pair it.
6. Once paired, you can then click on the `Lights` tab and scan for lights. Once it's able to search for all of your lights connected to the official Hue Bridge, you can finally go back to the Hue App, and scan for lights to make your rooms/entertainment areas.
### Sources
* https://diyhue.readthedocs.io/en/latest/getting_started.html#docker-install
* https://diyhue.discourse.group/t/app-requires-update-of-hue-bridge-update-fails/233
* https://raspberrypi.stackexchange.com/questions/52090/how-do-i-change-pi-holes-url-path#:~:text=There%20are%20many%20ways%20that,port%20number%20such%20as%208080%20.

***

[Guide for Raspberry Pi 4](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-4) <br>
[Back to the top](#Table-of-Contents)