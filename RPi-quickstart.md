# Flash an image
Download raspian https://www.raspberrypi.org/downloads/

Download Etcher 

Flashed 32gb disk with Raspian

Works (on older RPi with no I2C)

# Boot up
login: pi

pwd: raspberry

Changed resolution on 3.5 screen by `sudo-raspiconfig`, advanced options, resolution

Changed keyboard layout

`sudo raspi-config`

-> Localization -> Generic KB -> English US

# Wifi

`sudo iwlist wlan0 scan`

Open the wpa-supplicant configuration file in nano:

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

Go to the bottom of the file and add the following:

```
network={
    ssid="testing"
    psk="testingPassword"
}
```

# SSH
Change hostname of pi: mjpi
from `sudo raspi-config`:
* Enable SSH 
* Change file system size
* Cange Hostname: mjpi mj

Ping each other




