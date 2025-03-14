# Raspberry Pi 5 Setup Guide for the ViCoS ATRV

Follow this to reproduce the base setup on the ATRV if the card fails or the system gets bricked in some way. Can be referenced as a general guide for setting up ROS 2 Jazzy on an embedded Pi 5.

## Ubuntu Image

Download [Pi Imager](https://www.raspberrypi.com/software/), flash Ubuntu Server 22.04.02 LTS onto the microSD card with settings: hostname atrv, username vicos, set up WLAN, enable SSH.

Boot the Pi 5, connect to the same wifi, SSH into the Pi:
```bash
ssh vicos@atrv.local
```

</br>

## OS config

###  Additions to `/boot/firmware/config.txt`:

```bash
# Disable boost and underclock to reduce power consumption
arm_boost=0
arm_freq=1300

# Set up UART and disable B
dtoverlay=disable-bt
dtoverlay=uart0

# Ignore lack of official PSU
usb_max_current_enable=1
```

Edit `/boot/firmware/cmdline.txt`, and delete `console=serial0, 115200` otherwise serial connected to AMA0 will cause the Pi to not boot.

### RAM Logging

To prevent the card from filling up.

Edit `/etc/systemd/journald.conf` set:

```bash
Storage=volatile
SystemMaxUse=50M
```

Stop rsyslog:
```bash
sudo systemctl stop rsyslog
sudo systemctl disable rsyslog
```

Add to `/etc/fstab` to redirect other logs to ramdisk:
```bash
tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755,size=50M 0 0
```

### Swap

For compiling.

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Edit `/etc/sysctl.conf` and add:

```bash
vm.swappiness=10
vm.vfs_cache_pressure=50
```

###  Speed up boot

Run `sudo systemctl edit --full systemd-networkd-wait-online.service` then add the line TimeoutStartSec=5 in the [Service] section to prevent waiting 2 minutes at boot because not having ipv6 makes networkd break down in tears.

```bash
# Remove pointless services that take up 30 seconds
sudo systemctl disable snapd.service snapd.seeded.service cloud-init.service
```

###  APT Setup

General cleanup and dependencies:

```bash
sudo apt update && sudo apt upgrade

# Throw unattended upgrade into the trash where it belongs
sudo systemctl stop unattended-upgrades
sudo apt remove unattended-upgrades

# Gpio and ifconfig
sudo apt install python3-gpiozero net-tools
```

#### Networkmanager

For dynamic networking and a backup AP mode access point.

```bash
sudo apt install network-manager

sudo nmcli con add con-name "RudiAP" type wifi ifname wlan0 mode ap ssid "RudiAP"
sudo nmcli con modify "RudiAP" wifi-sec.key-mgmt wpa-psk
sudo nmcli con modify "RudiAP" wifi-sec.psk "YourDesiredPassword"
sudo nmcli con modify "RudiAP" ipv4.addresses "10.42.0.1/24"
sudo nmcli con modify "RudiAP" ipv4.method "shared"
sudo nmcli con up "RudiAP"


sudo cp 50-cloud-init.yaml 50-cloud-init.yaml.bak
sudo nano /etc/netplan/50-cloud-init.yaml
network:
    version: 2
    renderer: NetworkManager
```

Connect to extra wifi networks:
```bash
sudo nmcli dev wifi rescan; sleep 10; sudo nmcli dev wifi list;
udo nmcli dev wifi connect "SSID" password "PASS"
```

Then reboot.

</br>

## Install ROS 2

Follow the [official guide first](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html). 

```bash
#Install all RMWs
sudo apt install ros-jazzy-rmw-fastrtps-dynamic-cpp ros-jazzy-rmw-cyclonedds-cpp ros-jazzy-rwm-zenoh-cpp

sudo rosdep init
rosdep update

mkdir -p ~/colcon_ws/src
```

Add to `~/.bashrc`
```bash
alias colcon_make='colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release --parallel-workers 2'
alias ros_restart='ros2 daemon stop; ros2 daemon start'
source /home/vicos/ros_env.sh
```

Create `~/ros_env.sh` and `sudo chmod 777 ros_env.sh`
```bash
#!/bin/bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export ROS_DOMAIN_ID=77

source /opt/ros/jazzy/setup.bash
source /home/vicos/colcon_ws/install/setup.bash
```
(a common way to source the right config for boot startup scripts)

Then `source ~/.bashrc`

### ATRV Serial Driver

//TODO

### FLIR PTU

//TODO

### Vizanti

For smartphone teleop and observability.

```bash
cd ~/colcon_ws/src
git clone -b ros2 https://github.com/MoffKalast/vizanti.git
git clone -b jazzy https://github.com/v-kiniv/rws.git
cd ..
rosdep install -i --from-path src --rosdistro jazzy -y
colcon_make

# Run
ros2 launch vizanti_server vizanti_server.launch.py
```

### Boot script service

Create `run-at-boot.sh`, example:

```bash
#!/bin/bash
source /home/vicos/ros_env.sh
#ros2 launch some_package some_launch_file.launch.py
```

Create `/etc/systemd/system/run-at-boot.service`

```bash
[Unit]
Description=Run this script at boot
After=network.target

[Service]
Type=oneshot
ExecStart=/home/vicos/run-at-boot.sh
RemainAfterExit=false

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo chmod 777 /home/vicos/run-at-boot.sh
sudo systemctl enable run-at-boot.service

#start manually
#sudo systemctl start run-at-boot.service

#check status
#sudo systemctl status run-at-boot.service
```

