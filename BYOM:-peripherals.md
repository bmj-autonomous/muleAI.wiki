### Picamera setup

This is a simple enabling of the interface in the configuration helper:
```bash
sudo raspi-config
```
Interfacing Options -> Camera -> Enable


### I2C setup
We need to set up the i2c bus in order to interface with the PWM.
* Install the necessary libraries:
```bash
sudo apt-get install -y python-smbus
sudo apt-get install -y i2c-tools
```
* Enable the interface in the configuration helper:
```bash
sudo raspi-config
```
Interfacing Options -> I2C -> Enable
Then reboot and reconnect. 
* As a check:
```bash
cat /etc/modules
```
and ensure that it contains the line: 
```
i2c-dev
```
If not add it and reboot again.
* As another check (if the PWM is connected):
```bash
sudo i2cdetect -y 1
```
should return should returns some signals.