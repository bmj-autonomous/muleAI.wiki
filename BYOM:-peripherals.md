### I2C setup
We need to set up the i2c bus in order to interface with the PWM.
* Install the necessary libraries:
```bash
sudo apt-get install -y python-smbus
sudo apt-get install -y i2c-tools
```
* Enable Interfacing Options -> I2C within:
```bash
sudo raspi-config
```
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
