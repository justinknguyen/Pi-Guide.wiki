# Table of Contents
* [Getting Started](#Getting-Started) <br>
  * [Building the Raspberry Pi 4](#Building-the-Raspberry-Pi-4)<br>
  * [Setting up the Raspberry Pi 4](#Setting-up-the-Raspberry-Pi-4)<br>
* [Installed Programs](#Installed-Programs)<br>
  * [Unattended-Upgrades](#Unattended-Upgrades)<br>
  * [Watchdog](#Watchdog)<br>
  * [XRDP](#XRDP)<br>
  * [Docker](#Docker)<br>
  * [Portainer](#Portainer)<br>
  * [Home Assistant](#Home-Assistant)<br>
  * [Rclone (Retired)](#Rclone)<br>
  * [Grafana (Retired)](#Grafana)<br>
  * [Pi-Hole](#Pi-Hole)<br>
  * [Unbound](#Unbound)<br>
  * [PiVPN](#PiVPN)<br>
  * [NGINX](#NGINX)<br>
  * [GoAccess](#GoAccess)<br>
  * [Netatalk](#Netatalk)<br>
  * [AltServer](#AltServer)<br>

[Guide for Raspberry Pi Zero 2 W](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-Zero-2-W)
***

# Getting Started
The following model was purchased from CanaKit: https://www.canakit.com/raspberry-pi-4-starter-kit.html
* Raspberry Pi 4 Model B with 1.5GHz 64-bit quad-core ARMv8 CPU
* 4GB RAM
* CanaKit 3.5A USB-C Power Supply with Noise Filter (UL Listed) specially designed for the Raspberry Pi 4 (5-foot cable)
* CanaKit Premium Black Case (High Gloss), Set of 3 Aluminum Heat Sinks
* CanaKit Fan
* Micro HDMI to HDMI Cable (6-foot cable)
* 32 GB Samsung EVO+ MicroSD Card
* USB Card Reader Dongle

## Building the Raspberry Pi 4
A good YouTube video for building and setting it up: https://www.youtube.com/watch?v=7rcNjgVgc-I <br>
### Modifying the Case Fan
The provided case fan outputs too much noise running at 100% constantly. <br>

Installing a 30 Ohm resistor in series between the power pin of the Pi and the case fan lowers the noise, while providing adequate cooling. Wrap the resistor with electrical tape. Make sure the wires are tucked away from the fan.
<br><br>

## Setting up the Raspberry Pi 4
### Option 1: Setup with Monitor (Recommended)
The above YouTube link shows how to setup the Pi 4, however, this assumes you bought from CanaKit. CanaKit pre-installs "Noobs" on the provided MicroSD card; it provides a GUI to install the Raspberry Pi OS without an additional computer. You still require a monitor to setup the Pi. <br><br>
If you rather use your computer to install Raspberry Pi OS directly, or have your own MicroSD card, download the Raspberry Pi Imager from https://www.raspberrypi.com/software/. In the Imager, choose "Raspberry Pi OS (64-bit)". <br>

Once imaged onto the MicroSD card, insert it in the Pi and then connect your mouse, keyboard, and HDMI cable (connect to the port closest to the power port) to continue setup using a monitor and the Pi desktop. Once done, enable SSH under `Preferences > Raspberry Pi Configuration > Interfaces`. <br><br>
**Recommendations**<br>
It’s best to connect the Pi by ethernet as the WiFi card is a little slow. If you do so, I recommend to disable WiFi on the Pi by following the guides on this website https://pimylifeup.com/raspberry-pi-disable-wifi/.

You should also set a static IP address for the Pi in your router settings so it doesn’t change. Having the IP address static is essential to keep all your programs working. <br><br>
**Troubleshooting** <br>
In rare cases, connecting to the monitor won't display anything. If so, try [Setup Headless](#Setup-Headless) or follow this website https://windowsreport.com/raspberry-pi-hdmi-not-working/ by uncommenting the following lines in `boot/config.txt` of the MicroSD card:
* hdmi_force_hotplug=1
* hdmi_drive=2 
<br><br>

### Option 2: Setup Headless
If you want to setup the Pi headless (via SSH terminal instead of a monitor and Pi desktop), in the Raspberry Pi Imager, choose "Raspberry Pi OS Lite (64-bit)". Then in the Advanced options page, enable SSH and Internet.

You could also manually enable SSH and Internet. This website provides a good guide on how to enable SSH and Internet headless https://pimylifeup.com/headless-raspberry-pi-setup/. <br><br>
You can download the required files for SSH and Internet here:
* [ssh](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/ssh) <br>
* [wpa_supplicant.conf](https://github.com/justinknguyen/PiGuide/blob/349dbb43f6d59b7d5426713397d484182c751744/wpa_supplicant.conf) 
<!-- -->
**Recommendations**<br>
It’s best to connect the Pi by ethernet as the WiFi card is a little slow. If you do so, I recommend to disable WiFi on the Pi by following the guides on this website https://pimylifeup.com/raspberry-pi-disable-wifi/.

You should also set a static IP address for the Pi in your router settings so it doesn’t change. Having the IP address static is essential to keep all your programs working. <br><br>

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

## XRDP 
Remote desktop. Everything can be done via SSH terminal, but the option to remote desktop in is nice.
### Prerequisites
1. Enter:
    ```
    sudo raspi-config
    ```
2. Go to (1) System Options -> S5 Boot/Auto Login -> select "B3 Desktop GUI - requiring user to login".
3. Exit back to the terminal and run the following commands:
    ```
    sudo apt update
    sudo apt-get install raspberrypi-ui-mods xinit xserver-xorg
    ```
4. Reboot:
    ```
    sudo reboot
    ```
### Installation
1. Install XRDP:
    ```
    sudo apt install xrdp
    ```
2. When the installation process is complete, the XRDP service will automatically start. You can verify that XRDP is running by typing:
    ```
    systemctl show -p SubState --value xrdp
    ```
3. By default XRDP uses the `/etc/ssl/private/ssl-cert-snakeoil.key` file which is readable only by users that are members of the “ssl-cert” group. You’ll need to add the user that runs the XRDP server to the ssl-cert group by entering:
    ```
    sudo adduser pi ssl-cert
    ```
<ins>Note:</ins> replace "pi" with the name of your login username if you changed it.
### Testing
Type "rdp" into your Windows search bar and open "Remote Desktop Connection". Once opened, you can enter the IP address of the Pi to login and view the desktop. 
### Troubleshooting
If you get a blue screen and cannot connect to the RDP, just create a second user by:
1. Entering:
    ```
    sudo adduser <username>
    ```
2. Choose and confirm password.
3. Hit enter for defaults.
4. Try RDP again with that login.
5. Add user to ssl-cert group:
    ```
    sudo adduser <username> ssl-cert
    ```
### Sources
* https://linuxize.com/post/how-to-install-xrdp-on-raspberry-pi/
* https://stackoverflow.com/questions/70146297/raspberry-pi-remote-desktop-connection-problem-giving-up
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
### Updating
1. Stop Portainer
    ```
    docker stop portainer
    ```
2. Remove Portainer
    ```
    docker rm portainer
    ```
3. Repeat steps 2-3 under `Installation`.
### Sources
* https://pimylifeup.com/raspberry-pi-portainer/
<br>

## Home Assistant 
Can connect anything "smart" into one single app for a unified Smart Home. Main benefit is being able to integrate into Apple HomeKit. 
### Installation
1. Create a `docker-compose.yml` file by typing:
    ```
    sudo nano docker-compose.yml
    ```
2. Inside the nano editor, copy and paste the following:
    ```
    version: '3'
    services:
    homeassistant:
        container_name: homeassistant
        image: "ghcr.io/home-assistant/home-assistant:stable"
        volumes:
        - /home/pi/homeassistant:/config
        - /etc/localtime:/etc/localtime:ro
        restart: unless-stopped
        privileged: true
        network_mode: host
    ```
3. To save the file, press `Ctrl+X` then `Y` then `Enter`.
4. Install Home Assistant:
    ```
    docker-compose up -d
    ```
### Testing
You can now access the WebUI by typing `[PIIPADDRESS]:8123` into your search bar. Follow the second link under Sources to learn how to use Home Assistant.
### Backing up Home Assistant
1. Stop the Home Assistant service by logging into Portainer.
2. Create a .tar file of the Home Assistant folder (mine is located at `/home/pi/homeassistant`):
    ```
    sudo tar -cf ha-backup.tar homeassistant/
    ```
3. Download WinSCP from https://winscp.net/eng/download.php. This is to easily transfer files between your computer and the Pi.
4. Transfer the `ha-backup.tar` file to your computer using WinSCP.
5. You can start up Home Assistant again with Portainer.
<!-- -->
To restore from a backup:
1. On your new Pi install, use WinSCP to transfer the .tar file from your computer to the Pi `/home/pi` directory, then unpack the .tar with (ensure Home Assistant is not running on the new Pi):
    ```
    sudo tar -xvf ha-backup.tar
    ```
2. Extracting the .tar should automatically overwrite the Home Assistant config folder. Now, start Home Assistant back up.

### Sources
* https://www.home-assistant.io/installation/raspberrypi/
* https://www.home-assistant.io/getting-started/onboarding/
* https://www.youtube.com/watch?v=u8vOxg-SI74
<br>

## Rclone
Rclone is to backup anything to any cloud service.
### Installation
1. Update and Upgrade:
    ```
    sudo apt update
    sudo apt upgrade
    ```
2. Install Rclone:
    ```
    sudo apt install rclone
    ```
### Configuration
1. Setup Google Drive as remote:
    ```
    rclone config
    ```
2. Type in `n` for New remote.
3. Type in a name for the remote (e.g., gdrive).
4. Type in `13` for Google Drive.
5. Leave application client id and secret empty.
6. Type in `1` for Full access, or to your preference.
7. Leave the next couple steps empty.
8. Choose default config and enter `N` to auto config.
9. Copy the link given and paste in your web browser. Then paste this verification code back into your terminal.
10. Verify that the configuration is correct and Quit.
11. Backup a folder:
    ```
    rclone copy [FOLDERDIRECTORY] "gdrive:backups"
    ```
12. _Optional:_ Automate backups everyday at midnight:
    ```
    crontab -e
    ```
13. Add the following line:
    ```
    0 0 * * * rclone copy [FOLDERDIRECTORY] "gdrive:backups"
    ```
### Sources
* https://gist.githubusercontent.com/sissbruecker/c9263e237f5972e25d9d84b71dd89292/raw/031ef6a4b81cc02f20527a69a46a420ac5afcb16/setup-rclone-gdrive-backup.sh
<br>

## Grafana 
Monitor the Pi hardware. Most important information to me are CPU temp/load and storage.
### Installation
1. Run everything as sudo:
    ```
    sudo su
    ```
2. Install Node Exporter:
    ```
    docker run -d  --net="host"  --pid="host"  -v "/:/host:ro,rslave"  quay.io/prometheus/node-exporter:latest  --path.rootfs=/host
    ```
3. You can test if Node Exporter is running by entering `[PIIPADDRESS]:9100` into your search bar.
4. Make a directory for Prometheus:
    ```
    mkdir Prometheus
    ```
5. cd into Prometheus:
    ```
    cd Prometheus/
    ```
6. Create a `prometheus.yml` file by entering:
    ```
    nano prometheus.yml
    ```
7.  Copy and paste the following in then replace `PIIPADDRESS`:
    ```
    global:
    scrape_interval: 5s
    external_labels:
        monitor: 'node'
    scrape_configs:
    - job_name: 'prometheus'
        static_configs:
        - targets: ['PIIPADDRESS:9090'] ## IP Address of the localhost. Match the port to your container port
    - job_name: 'node-exporter'
        static_configs:
        - targets: ['PIIPADDRESS:9100'] ## IP Address of the localhost
    ```
8. To save the file, press `Ctrl+X` then `Y` then `Enter`.
9. Install Prometheus:
    ```
    docker run -d --name prometheus -p 9090:9090 -v /home/pi/Prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
    ```
10. Install Grafana:
    ```
    docker run -d --name=grafana -p 3000:3000 grafana/grafana
    ```
### Configuration
1. Login to Grafana by typing `[PIIPADDRESS]:3000` into your search bar. The default username and password is `admin`. Click on "Add your first data source" then select "Prometheus".
2. In the "URL" box, type in `http://[PIIPADDRESS]:9090` then click "Save & Test".
3. Google "Node Exporter Grafana Dashboards" and choose one (e.g., https://grafana.com/grafana/dashboards/11074).
4. Copy the ID (in this case, 11074).
5. Go back to Grafana, hover over the "+" icon on the left, and click "Import".
6. Paste in the ID and click "Load".
7. Under "VictoriaMetrics", select "Prometheus" and then import.
8. <ins>IMPORTANT:</ins> login to Portainer and click on your "Local" environment then "Containers". You should see node exporter, prometheus, and grafana installed. Click on each one and scroll down until you see "RESTART POLICIES" then set each to "Always". They will now start on their own whenever the Pi is rebooted.
### Testing
Gathering data metrics will take some time, so check back later and see if the data metrics are registering in your dashboard.
### Sources
* https://www.youtube.com/watch?v=83LWo7h_hvs&t=54s
<br>

## Pi-Hole 
Network-wide ad-blocking with recursive DNS (Unbound) and full IPv4/IPv6 support. The Pi 4 acts as the master server, while the Pi Zero 2 W acts as the slave server (i.e., when the master is down, internet traffic will be redirected to the slave). <br><br>
**Disclaimer**<br>
This Pi-Hole guide will not show how to configure with a second Pi. Detailed instructions on how to do that will be here, [Pi Zero 2 W: Pi-Hole, Gravity Sync, and keepalived](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-Zero-2-W#Pi-Hole-Gravity-Sync-and-keepalived).
### Installation 
1. Install Pi-Hole:
```
sudo curl -sSL https://install.pi-hole.net | bash
```
2. Go through the install wizard using default settings (just keep pressing Enter/Yes). 
3. Once installed, take note of the IPv4 and (if enabled) IPv6 address. This will be used in your router settings.
4. Change the Pi-Hole login password by entering:
```
pihole -a -p [NEWPASSWORD]
```
### Configuration 
**Router Settings**<br>
Using an Asus router,
1. Under "WAN" and "WAN DNS Setting", ensure "Connect to DNS Server automatically" is set to `Yes`.
2. For IPv4: <br>
Under "LAN" and "DHCP Server", enter the IPv4 address you took note of earlier under "DNS Server 1" and disable Router advertisement, then hit "Apply".
3. For IPv6: <br>
Under "IPv6", enter the IPv6 address you took note of earlier under "IPv6 DNS Server 1", then hit "Apply".
<!-- -->
<br>

**Pi-Hole DNS Settings**<br>
Login to Pi-Hole by typing `[PIIPADDRESS]/admin` into your search bar. Head to "Settings" then "DNS". Here you'll see the upstream DNS server you're using. I recommend using "Quad9 (filtered, DNSSEC)". Ensure you check both boxes under the "IPv4" column. Same applies to IPv6 if you have it enabled. <br><br>
For "Interface settings", I have "Allow only local requests" checked, but if you notice any devices not being ad-blocked, select "Permit all origins". <br><br>
For "Advanced DNS settings", I enabled the first two check boxes and also enabled conditional forwarding. Conditional forwarding allows me to view the name of devices in the client list of Pi-Hole. Depending on your router, your IP address will look a little different, but it should be similar to something like this:
* Local network in CIDR notation: 192.168.50.0/24
  * the format is your router's IP address but with a 0 as the last digit, then add /24.
* IP address of your DHCP server (router): 192.168.50.1
  * the format is just your router's IP address.
* Local domain name (optional): router.asus.com
  * the format is the domain you use to sign into your router's settings. 
<br>

**Adding Adlists**<br>
Click on "Group Management" then "Adlists" and add any adlist you want. I recommend adding the links in green here, https://firebog.net/. You can copy and paste multiple links at a time. <br><br>
Once added, either enter `pihole -g` into PuTTY or within the WebUI, go to "Tools" then "Update Gravity". Finally, click on "Update".<br><br>

**Adding Whitelists**<br>
1. Install python3:
    ```
    sudo apt install python3
    ```
2. Install whitelist:
    ```
    git clone https://github.com/anudeepND/whitelist.git
    sudo python3 whitelist/scripts/whitelist.py
    ```
An important whitelist you need to add manually within the WebUI is `codeload.github.com`. This is to prevent future program installs from being blocked.<br><br>

**Multiple Upstream DNS Servers**<br>
If you wish to use multiple DNS servers but have the second one only as backup incase the primary server is unresponsive, follow the steps below:
1. Select the two upstream providers you want in Pi-Hole's settings.
2. Create a file and enter `strict-order` in it here:
    ```
    sudo nano /etc/dnsmasq.d/99-custom.conf
    ```
3. /etc/resolv.conf should still only be `nameserver 127.0.0.1`:
    ```
    sudo nano /etc/resolv.conf
    ```
4. Ensure that the primary DNS server you want to use is listed first under:
    ```
    sudo nano /etc/dnsmasq.d/01-pihole.conf
    ```
5. Restart the DNS:
    ```
    pihole restartdns
    ```
- Doing this results in odd behaviour if you were to restart the Pi or update Pi-Hole using `pihole -up` (possibly). <br>
- Upon restarting, 
  - Pi-Hole will create a new config file named `01-pihole.conf.save` and DNS will not start. This happened on my Pi 4, but did not on my Pi Zero 2 W.
  - To fix this, delete everything within the original `01-pihole.conf` file and it will work from now on. Restarting the Pi should no longer create more config files.
- Upon updating, 
  - update fails as it repopulates `01-pihole.conf` again. This happened on my Pi 4, but did not on my Pi Zero 2 W. <br>
  - To fix this, delete the contents again and attempt to update. (Note: successful update may rearrange/repopulate `01-pihole.conf` once again.)
### Testing
Go to any site you know with ads and check if they're blocked. Make sure you turn off any ad-blocking extensions you may have. A site I recommend is https://www.speedtest.net/. <br><br>
If you have IPv6 enabled, you can test if IPv6 is working by going to https://test-ipv6.com/, then making sure ad-block works.

### Troubleshooting
If you're getting "Rate Limit" errors in Pi-Hole, perform the following:
1. Enter:
    ```
    sudo nano /etc/pihole/pihole-FTL.conf
    ```
2. Type the following line in:
    ```
    RATE_LIMIT=0/0
    ```
This will uncap the Rate Limit, however, it's better to simply raise the limit. I have mine at 2000/600. To find a limit tailored to you, login to Pi-Hole and hover over the highest bar under “Client activity over last 24 hours”. Take note of the highest number then add +25% to it. This number will be your first number, and 600 should be your second number representing 10 mins. <br><br>
**------------------------------------------------------------ <br>
If you have an Asus router and you suspect IPv6 is breaking Pi-Hole, perform the second half of the steps outlined here, [Getting IPv6 to Work with Unbound](#Getting-IPv6-to-Work-with-Unbound). <br><br>
**------------------------------------------------------------ <br>
If your ad-blocking does not work in the future, try updating Pi-Hole with `pihole -up` or changing Interface settings to "Permit all origins". <br><br>
**------------------------------------------------------------ <br>
If you changed your port for Pi-Hole, you will have to change it again if you update Pi-Hole with `pihole -up`. Follow the steps outlined at the top in the following link. <br>
https://github.com/justinknguyen/Pi-Guide/wiki/Raspberry-Pi-Zero-2-W#diyHue <br><br>

### Sources
* https://www.youtube.com/watch?v=FnFtWsZ8IP0&t=851s
* https://github.com/anudeepND/whitelist
* https://firebog.net/
* https://discourse.pi-hole.net/t/using-redundant-upstream-dns-servers-w-cloudflared-lost-connection-to-api/18197
<br>

## Unbound 
Recursive DNS for Pi-Hole. Tends to resolve faster than iterative queries and also provides privacy by getting rid of the third party, such as Google, Cloudflare, OpenDNS, etc.
### Installation
1. Update:
    ```
    sudo apt update
    ```
2. Install Unbound:
    ```
    sudo apt install unbound
    ```
3. Download the current root hints file:
    ```
    wget https://www.internic.net/domain/named.root -qO- | sudo tee /var/lib/unbound/root.hints
    ```
### Configuration
1. Create the unbound config file:
    ```
    sudo nano /etc/unbound/unbound.conf.d/pi-hole.conf
    ```
2. Paste the following in (IMPORTANT: if you have IPv6 for your network change line below to `do-ip6: yes`. Also, if you’re configuring this for a second Pi, you should change the port to `5353` to avoid conflict.):
    ```
    server:
        # If no logfile is specified, syslog is used
        # logfile: "/var/log/unbound/unbound.log"
        verbosity: 0

        interface: 127.0.0.1
        port: 5335
        do-ip4: yes
        do-udp: yes
        do-tcp: yes

        # May be set to yes if you have IPv6 connectivity
        do-ip6: no

        # You want to leave this to no unless you have *native* IPv6. With 6to4 and
        # Terredo tunnels your web browser should favor IPv4 for the same reasons
        prefer-ip6: no

        # Use this only when you downloaded the list of primary root servers!
        # If you use the default dns-root-data package, unbound will find it automatically
        #root-hints: "/var/lib/unbound/root.hints"

        # Trust glue only if it is within the server's authority
        harden-glue: yes

        # Require DNSSEC data for trust-anchored zones, if such data is absent, the zone becomes BOGUS
        harden-dnssec-stripped: yes

        # Don't use Capitalization randomization as it known to cause DNSSEC issues sometimes
        # see https://discourse.pi-hole.net/t/unbound-stubby-or-dnscrypt-proxy/9378 for further details
        use-caps-for-id: no

        # Reduce EDNS reassembly buffer size.
        # IP fragmentation is unreliable on the Internet today, and can cause
        # transmission failures when large DNS messages are sent via UDP. Even
        # when fragmentation does work, it may not be secure; it is theoretically
        # possible to spoof parts of a fragmented DNS message, without easy
        # detection at the receiving end. Recently, there was an excellent study
        # >>> Defragmenting DNS - Determining the optimal maximum UDP response size for DNS <<<
        # by Axel Koolhaas, and Tjeerd Slokker (https://indico.dns-oarc.net/event/36/contributions/776/)
        # in collaboration with NLnet Labs explored DNS using real world data from the
        # the RIPE Atlas probes and the researchers suggested different values for
        # IPv4 and IPv6 and in different scenarios. They advise that servers should
        # be configured to limit DNS messages sent over UDP to a size that will not
        # trigger fragmentation on typical network links. DNS servers can switch
        # from UDP to TCP when a DNS response is too big to fit in this limited
        # buffer size. This value has also been suggested in DNS Flag Day 2020.
        edns-buffer-size: 1232

        # Perform prefetching of close to expired message cache entries
        # This only applies to domains that have been frequently queried
        prefetch: yes

        # One thread should be sufficient, can be increased on beefy machines. In reality for most users running on small networks or on a single machine, it should be unnecessary to seek performance enhancement by increasing num-threads above 1.
        num-threads: 1

        # Ensure kernel buffer is large enough to not lose messages in traffic spikes
        so-rcvbuf: 1m

        # Ensure privacy of local IP ranges
        private-address: 192.168.0.0/16
        private-address: 169.254.0.0/16
        private-address: 172.16.0.0/12
        private-address: 10.0.0.0/8
        private-address: fd00::/8
        private-address: fe80::/10
    ```
3. To save the file, press `Ctrl+X` then `Y` then `Enter`.
4. Restart Unbound:
    ```
    sudo service unbound restart
    ```
5. Go to the WebUI for Pi-Hole and head to "Settings" then "DNS", and uncheck whatever is checked under "Upstream DNS Servers".
6. Under "Custom 1 (IPv4)" enter:
    ```
    127.0.0.1#5335
    ```
7. If you have IPv6, under "Custom 3 (IPv6)" enter:
    ```
    ::1#5335
    ```
### Testing
1. Query the following:
    ```
    dig pi-hole.net @127.0.0.1 -p 5335
    ```
2. You should see something similar below (look for `status: NOERROR`). If you have IPv6 enabled, it's likely this will fail and you'll get `SERVFAIL`. The solution to fix that is provided in the next section.
    ```
    pi@pi4:~ $ dig pi-hole.net @127.0.0.1 -p 5335

    ; <<>> DiG 9.16.22-Raspbian <<>> pi-hole.net @127.0.0.1 -p 5335
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 25728
    ;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags:; udp: 1232
    ;; QUESTION SECTION:
    ;pi-hole.net.                   IN      A

    ;; ANSWER SECTION:
    pi-hole.net.            300     IN      A       3.18.136.52

    ;; Query time: 59 msec
    ;; SERVER: 127.0.0.1#5335(127.0.0.1)
    ;; WHEN: Sat Feb 12 17:42:12 MST 2022
    ;; MSG SIZE  rcvd: 56
    ```
3. You can test DNSSEC validation using the commands below. The first command should give a status report of `SERVFAIL` and no IP address. The second should give `NOERROR` plus an IP address.
    ```
    dig sigfail.verteiltesysteme.net @127.0.0.1 -p 5335
    dig sigok.verteiltesysteme.net @127.0.0.1 -p 5335
    ```

### Getting IPv6 to Work with Unbound
IPv6 is tricky to get working with Unbound, with an Asus router at least. If your IPv6 is breaking Pi-Hole and Unbound, then perform the following:
1. Edit file `resolvconf.conf` and comment out the last line which should read, `unbound_conf=/etc/unbound/unbound.conf.d/resolvconf_resolvers.conf`.
    ```
    sudo nano /etc/resolvconf.conf
    ```
2. Delete the unwanted unbound configuration file:
    ```
    sudo rm /etc/unbound/unbound.conf.d/resolvconf_resolvers.conf
    ```
3. Restart unbound:
    ```
    sudo service unbound restart
    ```
**This MAY Help** <br>
If the above steps still do not work, the below can be performed on an Asus router, however, if you have keepalived installed, you will want to put in the IPv6 vrrp address instead of your two Pi’s addresses.
1. SSH into your router (for an Asus router, enable SSH and SSH Port Forwarding by going to "Administration" then "System". Set "Enable JFFS custom scripts and configs" also.) and enter:
    ```
    nano /jffs/scripts/dnsmasq.postconf 
    ```
2. Paste the following in. Make sure you enter your IPv6 address within the square brackets below. You can get rid of
`,[IPv6 address of second Pi]` if you don't have a second Pi.
    ```
    #!/bin/sh
    CONFIG=$1
    source /usr/sbin/helper.sh
    pc_replace "dhcp-option=lan,option6:23,[::]" "dhcp-option=lan,option6:23,[IPv6 address of first Pi],[IPv6 address of second Pi]" $CONFIG
    ```
3. Enter:
    ```
    chmod 755 /jffs/scripts/dnsmasq.postconf
    ```
4. Reboot the router.
5. SSH into Pi and enter:
    ```
    sudo nano /etc/dhcpcd.conf
    ```
6. Scroll down to the bottom and you should set the lines similar to below.
    ```
    interface eth0
        static ip_address= [IPv4 Address of the Pihole]/24
        static ip6_address= [IPv6 Address of the Pihole]/64
        static routers=[IP Address of the router]
        static domain_name_servers=[IP Address of the router] [LAN IPv6 Address of the router]
    ```
7. Restart services:
    ```
    sudo service pihole-FTL restart 
    sudo systemctl restart dhcpcd 
    sudo service unbound restart
    ```
### Sources
* https://www.youtube.com/watch?v=FnFtWsZ8IP0&t=851s
* https://docs.pi-hole.net/guides/dns/unbound/
* https://www.snbforums.com/threads/asuswrt-merlin-serving-ipv6-router-ip-instead-of-ipv6-dns-server-ip-f-w-384-19.67225/
* https://discourse.pi-hole.net/t/the-client-pi-hole-triggers-a-warning-in-dnsmasq-core-that-the-maximum-number-of-concurrent-dns-requests-has-been-reached/52475/3
<br>

## PiVPN 
Turn the Pi into a VPN server. When connected to any public network, being able to VPN to the Pi at home provides you with security/privacy and all access to your home network (i.e., essentially connected to your home WiFi network while away from home).
### Installation
1. Update and Upgrade:
    ```
    sudo apt update
    sudo apt full-upgrade
    ```
2. Install curl:
    ```
    sudo apt install curl -y
    ```
3. Install PiVPN:
    ```
    sudo curl -L https://install.pivpn.io | bash
    ```
4. Go through the install wizard and make sure you select WireGuard. If you have Pi-Hole, make sure you select Yes when it asks to use Pi-Hole's DNS server for the VPN.

### Configuration
1. In your router settings, port forward the port `51820` to your Pi's IP address.
2. Create your WireGuard profile:
    ```
    sudo pivpn add
    ```

**To connect to the VPN from your Windows computer** <br>
Install WireGuard on your computer from https://www.wireguard.com/install/. Next, enter the following into your SSH terminal. Remember to replace the section below with the profile name you created:
    ```
    sudo nano /home/pi/configs/[PROFILENAME].conf
    ```
Copy everything in this config file and make the same .conf file on your Windows computer by pasting everything in it. Now open WireGuard and open this .conf that you just created. You can now connect to the VPN. <br><br>

**To connect to the VPN from your phone** <br>
Install the WireGuard app. Next, enter the following into your SSH terminal:
```
pivpn -qr PROFILENAME
``` 
Then scan the QR code with your phone. You can now connect to the VPN.
### Testing
Once activating the VPN, you should have internet access. If you are on a public WiFi network, go to https://www.dnsleaktest.com/ and take note of the IP address. Next, activate the VPN and run the test again. You should now see your home network's public IP address. <br><br>
I recommend setting up a dynamicDNS for your router so your public IP address doesn't change.
### Troubleshooting
If you are able to connect to WiFi but unable to access devices on the LAN, you need to disable "Block untunneled traffic" within Wireguard client settings if you are on Windows. <br>
If on your phone, you need to manually edit the "Allowed IPs" to `0.0.0.0/1, 128.0.0.0/1, ::/1, 8000::/1`. This broke the WiFi connection later on, so I changed it back to `0.0.0.0/0, ::/0` and it worked again, including accessing devices on LAN. If it still does not work, you might want to try enabling “Exlude private IPs” within Wireguard app settings.
### Sources
* https://www.pivpn.io/
* https://pimylifeup.com/raspberry-pi-wireguard/
* https://blog.crankshafttech.com/2021/03/how-to-setup-pihole-pivpn-unbound.html?m=1 

## NGINX
Create your own website hosted on your Pi.
### Installation
1. Update and upgrade:
    ```
    sudo apt update
    sudo apt upgrade
    ```
2. Remove apache2:
    ```
    sudo apt remove apache2
    ```
3. Install NGINX:
    ```
    sudo apt install nginx
    ```
4. Start the service:
    ```
    sudo systemctl start nginx
    ```
### Editing the Website
1. To start editing the website, go to:
    ```
    sudo nano /var/www/html/index.html
    ```
    - Main Config: 
        ```
        sudo nano /etc/nginx/nginx.conf
        ```
    - Site Config: 
        ```
        sudo nano /etc/nginx/sites-available/default
        ```
2. After editing, make sure to run the below to verify the config works.
    ```
    sudo nginx -t
    ``` 
3. Finally, run the below to put the config into action.
    ```
    sudo /etc/init.d/nginx reload
    ```
### DDoS Protection
1. Edit the main config:
    ```
    sudo nano /etc/nginx/nginx.conf
    ```
2. Inside of http{}, enter the following at the bottom:
    ```
            limit_req_zone $binary_remote_addr zone=global:10m rate=1r/m;
            limit_conn_zone $binary_remote_addr zone=addr:10m;
            server {
            location / {
                limit_req zone=global burst=10 nodelay;
                limit_conn addr 1;
                limit_rate 100k;
            }
            }
    ```
3. After editing, make sure to run the below to verify the config works.
    ```
    sudo nginx -t
    ``` 
4. Finally, run the below to put the config into action.
    ```
    sudo /etc/init.d/nginx reload
    ```
### Enable HTTPS
_DISCLAIMER 1_: If you have another app installed that uses port 80, try to see if you can change it's port to something else. If not, then HTTPS will not work as NGINX needs port 80.

_DISCLAIMER 2_: Set up the `Host Record` on your domain provider as so:
- Record 1 (allows users to reach your website with the address format: https://example.com):
    - Hostname: @
    - Address: your network's public IP address (https://whatismyipaddress.com/)
    - Record Type: if you chose your public IPv4 address, choose A. If you chose your IPv6, choose AAAA.
- Record 2 (allows users to reach your website with the address format: https://www.example.com):
    - Hostname: www
    - Address: your network's public IP address (https://whatismyipaddress.com/)
    - Record Type: if you chose your public IPv4 address, choose A. If you chose your IPv6, choose AAAA.

1. Ensure `server_name` is set:
    ```
    sudo nano /etc/nginx/sites-available/default
    ```
    ```
    server_name example.com www.example.com
    ```
    ```
    sudo nginx -t
    ``` 
    ```
    sudo /etc/init.d/nginx reload
    ```
2. Install certbot:
    ```
    sudo apt-get install certbot python3-certbot-nginx
    ```
3. Do a dry run to make sure it works before proceeding:
    ```
    sudo certbot certonly --nginx --dry-run -d example.com -d www.example.com
    ```
4. If there are no errors, proceed:
    ```
    sudo certbot --nginx -d example.com -d www.example.com
    ```
5. Create crontab to schedule renewable of certificates (do `sudo crontab -e` in addition to below):
    ```
    crontab -e
    ```
    ```
    0 12 * * * /usr/bin/certbot renew --quiet
    ```
### Blocking IP's
If you notice a suspicious IP traffic, perform the following to block access from that IP.
1. Open the site config:
    ```
    sudo nano /etc/nginx/sites-available/default
    ```
2. Enter the following under `location`:
    ```
            location / {
                    deny [IP ADDRESS];
            }
    ```
3. Confirm config and reload:
    ```
    sudo nginx -t
    ```
    ```
    sudo /etc/init.d/nginx reload
    ```
### Troubleshooting
If you can't install NGINX, it's likely because you have something installed that is currently using port 80 on the Pi. Follow the below steps to change NGINX's port, however, doing so will render you unable to enable HTTPS on the website.
1. Edit the default configuration so NGINX listens to a different port (default is 80) to avoid conflicts:
    ```
    sudo nano /etc/nginx/sites-enabled/default
    ```
2. Edit the first two lines from 80 to 81 as shown below:
    ```
    listen 81 default_server;
    listen [::]:81 default_server;
    ```
### Testing
1. Visit `http://[PIIPADDRESS]`
### Sources
* https://pimylifeup.com/raspberry-pi-nginx/
* https://stackoverflow.com/questions/10829402/how-to-start-nginx-via-different-portother-than-80
* https://medium.com/l0rd/how-to-host-a-nginx-website-with-raspberry-pi-ddos-protected-1a166e36cce
* https://developpaper.com/compiling-sass-and-scss-with-nginx/
* https://varhowto.com/how-to-enable-https-for-nginx-websites-on-raspbian-raspberry-pi-certbot-python-certbot-nginx-automatic-raspbian/
* https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/

## GoAccess
View NGINX access log in a UI/dashboard
### Installation
1. Install GoAccess:
    ```
    sudo apt-get install goaccess
    ```
### Configuration
1. Open the config file for GoAccess:
    ```
    sudo nano /etc/goaccess/goaccess.conf
    ```
2. Uncomment the following lines:
    ```
    time-format %H:%M:%S
    date-format %d/%b/%Y
    ```
3. Under the `Log Format Options` section, enter the following line:
    ```
    log-format %h %^[%d:%t %^] "%m %U" %s %b "%R" "%u"
    ```
### Usage
To output to a terminal and generate an interactive report:
```
goaccess /var/log/nginx/access.log
```

### Sources
* https://hub.docker.com/r/allinurl/goaccess
* https://github.com/allinurl/goaccess/issues/1635

## Netatalk
Transfer files between your computer and Raspberry Pi.
### Installation
1. Install Netatalk:
    ```
    sudo apt-get install netatalk
    ```
2. Edit the config file by deleting the preceding semicolons `;` and replacing `/xxxx` with `/home`:
    ```
    sudo nano /etc/netatalk/afp.conf
    ```
    ```
    [Homes]
    basedir regex = /home
    ```
3. You can add a custom directory by adding similar lines as below:
    ```
    [HTML]
    path = /var/www/html/
    ```
4. Restart the service:
    ```
    sudo systemctl restart netatalk
    ```
### Testing
For Mac's, open Finder and click on Network. There you should see your Raspberry Pi listed, connect to your pi with the same credentials you use to SSH in.
### Troubleshooting
If the directory you are trying to write to is protected, enter the following command:
```
sudo chmod -R 777 [YOUR PATH HERE]
```
If it doesn't seem like Netatalk is working, just restart the service:
```
sudo systemctl restart netatalk
```
### Sources
* https://gallaugher.com/makersnack-set-up-your-raspberry-pi-so-that-you-can-use-it-with-the-mac-finders-file-system/
* https://forums.raspberrypi.com/viewtopic.php?t=155067

## AltServer
AltServer running on your Raspberry Pi for consistent AltStore refreshing! 

If you have any trouble, read the tutorial that this guide is based on. It provides more detail on certain parts that I skipped over: https://gist.github.com/jschiefner/95a22d7f4803e7ad32a95b0f3aa655dc
## Prerequisites
1. Create a folder on your Pi to store the files we'll be downloading. We'll make one at the default path, which is `/home/pi`:
    ```
    mkdir alt-server
    ```
2. cd to your folder. You can double-check if your folder path is `/home/pi/alt-server` by entering `pwd`:
    ```
    cd alt-server
    ```
3. Install some things before getting started:
    ```
    sudo apt install -y \
      libavahi-compat-libdnssd-dev \
      usbmuxd \
      ninja-build \
      ldc \
      libplist-dev \
      libimobiledevice-dev \
      libgtk-3-0 \
      dub \
      openssl
    ```
4. Install `libplist` from source by first installing dependencies and build tools:
    ```
    sudo apt-get install \
        build-essential \
        checkinstall \
        git \
        autoconf \
        automake \
        libtool-bin
    ```
5. Clone and cd to the repository (this is all still inside of your alt-server folder):
    ```
    git clone https://github.com/libimobiledevice/libplist.git
    cd libplist
    ```
6. Build and install it:
    ```
    ./autogen.sh
    make
    sudo make install
    ```
7. You should currently by in the `libplist` folder, so after finishing, go back to the `alt-server` folder:
    ```
    cd ..
    ```
8. Next we need to do a similar process and install `libimobiledevice-glue` from source:
    ```
    sudo apt-get install \
        build-essential \
        pkg-config \
        checkinstall \
        git \
        autoconf \
        automake \
        libtool-bin \
        libplist-dev
    ```
    ```
    git clone https://github.com/libimobiledevice/libimobiledevice-glue.git
    cd libimobiledevice-glue
    ```
    ```
    ./autogen.sh
    make
    sudo make install
    ```
    ```
    cd ..
    ```
9. Next we need to do a similar process again and install `libimobiledevice` from source:
    ```
    sudo apt-get install \
        build-essential \
        pkg-config \
        checkinstall \
        git \
        autoconf \
        automake \
        libtool-bin \
        libplist-dev \
        libusbmuxd-dev \
        libimobiledevice-glue-dev \
        libssl-dev \
        usbmuxd
    ```
    ```
    git clone https://github.com/libimobiledevice/libimobiledevice.git
    cd libimobiledevice
    ```
    ```
    ./autogen.sh
    make
    sudo make install
    ```
    ```
    cd ..
    ```
10. Run the command to update the links and cache:
    ```
    sudo ldconfig
    ```
11. Time to install `rustup`. Just enter `1` for the default installation when prompted:
    ```
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    ```
12. Reboot your Pi and then cd back to your `alt-server` folder:
    ```
    sudo reboot
    ```
    ```
    cd alt-server
    ```
13. Setup the toolchain:
    ```
    rustup toolchain install stable
    rustup default stable
    ```
14. Edit the `usbmuxd` service file:
    ```
    sudo nano /lib/systemd/system/usbmuxd.service
    ```
15. Enter the following at the end of the service file so it can be enabled with systemctl:
    ```
    # Taken from https://bugs.archlinux.org/task/31056
    [Install]
    WantedBy=multi-user.target
    ```
16. Enable the services:
    ```
    sudo systemctl enable --now avahi-daemon.service
    sudo systemctl enable --now usbmuxd
    ```
## Installation
1. Head to the AltServer-Linux release page [here](https://github.com/NyaMisty/AltServer-Linux/releases) and download the `AltServer-aarch64` binary.
2. Next, head to the netmuxd release page [here](https://github.com/jkcoxson/netmuxd/releases) and download the `aarch64-linux-netmuxd` binary.
3. Place the two binarys within our `alt-server` folder. You can do this easily if you have Netatalk installed or an alternative method of your choice.
4. While in our `alt-server` folder inside the terminal, enter the following to make the binarys executable:
    ```
    chmod +x AltServer-aarch64
    chmod +x aarch64-linux-netmuxd
    ```
5. Have `Docker` installed on your Pi. If you don't have it installed, follow my guide for it. Run the following command to create the Docker container:
    ```
    docker run -d -v lib_cache:/opt/lib/ --restart=always -p 6969:6969 --name anisette dadoum/anisette-server:latest
    ```
## Configuration
Note: you can do this with multiple devices at a time.
1. Connect your device (iPhone/iPad) to your Mac/PC with a USB cable, and enable "Show this iPhone/iPad when on Wi-Fi" in the Finder or in iTunes, then hit `Sync/Apply`.
2. Disconnect your device from USB, and make sure your device is broadcasting itself by checking if your Mac/PC can still see the device in Finder or in iTunes. 
    - If you don't see it, you can check if your device is broadcasting itself to your network by entering the following on your Pi:
        ```
        sudo apt-get install avahi-utils
        ```
        ```
        avahi-browse -a
        ```
3. Once your device is broadcasting itself, connect your device to your Pi via USB, and tap `Trust` on the device to trust the Pi.
4. Verify that the device was paired by entering the following command:
    ```
    idevicepair validate
    ```
    - If you get an error: `idevicepair: error while loading shared libraries...`, enter the following again:
        ```
        sudo ldconfig
        ```
5. Disconnect your device from the Pi, and run `netmuxd`:
    ```
    sudo ./aarch64-linux-netmuxd
    ```
    - You should see an output like this if it's successful:
        ```
        Starting netmuxd
        Starting mDNS discovery for _apple-mobdev2._tcp.local with mdns
        Listening on /var/run/usbmuxd
        Adding device 00008110-0123A456B789D012 # or similar, this should appear after a few seconds
        ```
    - If it's not "Adding device", then your device isn't properly broadcasting itself or paired. Retrace your steps and troubleshoot the problem.
6. While `netmuxd` is running, open another terminal tab for your Pi, and install the `AltStore` app to your devices (note: replace `00008110-0123A456B789D012` with your device code from the above step):
    ```
    curl -L https://cdn.altstore.io/file/altstore/apps/altstore/1_6_3.ipa > AltStore.ipa # replace 1_6_3 with the most recent version
    sudo ALTSERVER_ANISETTE_SERVER=http://127.0.0.1:6969 ./AltServer-aarch64 -u 00008110-0123A456B789D012 -a <apple-id-email> -p <apple-id-password> AltStore.ipa
    ```
7. For the first time, you'll likely need to enter a 2FA code. Enter it in the terminal when prompted.
8. AltStore should now be installed on your device from your Raspberry Pi!
9. We need to make `netmuxd` and `AltServer` run on start if the Pi is rebooted. Open up crontab:
    ```
    sudo crontab -e
    ```
10. Then add the following lines:
    ```
    @reboot sleep 20 && /home/pi/alt-server/aarch64-linux-netmuxd > /home/pi/alt-server/log/netmuxd.log 2>&1
    @reboot sleep 20 && ALTSERVER_ANISETTE_SERVER=http://127.0.0.1:6969 /home/pi/alt-server/AltServer-aarch64 > /home/pi/alt-server/log/altserver.log 2>&1
    ```
11. In your `alt-server` folder, make a log folder:
    ```
    mkdir log
    ```
12. Do a `sudo reboot` and make sure `netmuxd` and `AltServer` are running with the following lines:
    ```
    ps aux | grep netmuxd
    ps aux | grep AltServer
    ```
## Sources
* https://gist.github.com/jschiefner/95a22d7f4803e7ad32a95b0f3aa655dc
* https://github.com/libimobiledevice/libplist
* https://github.com/libimobiledevice/libimobiledevice-glue#debian--ubuntu-linux
* https://github.com/libimobiledevice/libimobiledevice#debian--ubuntu-linux
* https://rustup.rs/
* https://github.com/NyaMisty/AltServer-Linux
* https://github.com/jkcoxson/netmuxd


***
[Guide for Raspberry Pi Zero 2 W](https://github.com/justinknguyen/PiGuide/wiki/Raspberry-Pi-Zero-2-W) <br>
[Back to the top](#Table-of-Contents)