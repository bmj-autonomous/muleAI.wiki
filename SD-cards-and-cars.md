# Emily
SD [A]
hostname: muleai
user: pi
password: 

# Jimmy
SD [B]
hostname: donkeyat
user: pi
password: 






## [A] 64 GB - Mule
#### New attempt on RPi 3B+

SSH is no longer enabled by default on Raspbian for security reasons.

If you want to enable it, create a file /boot/ssh (or /boot/ssh.txt) and reboot. The file will disappear after the reboot and ssh server will be enabled.

##### Basic setup
1. Download donkey_2.5.0_pi3.zip
1. Run Etcher, flash
1. Boot RPi
1. Created `wpa_supplicant.conf` on `BOOT` partition
1. raspi-config file system size
1. Change hostname, password, user stays `pi`
1. sudo raspi-config network settings
1. sudo apt update

##### PS3 controller setup
1. `sudo apt-get install bluetooth libbluetooth3 libusb-dev`
1. `sudo systemctl enable bluetooth.service`
1. `sudo usermod -G bluetooth -a pi`
1. reboot
1. `wget http://www.pabr.org/sixlinux/sixpair.c`
1. `gcc -o sixpair sixpair.c -lusb`
1. `sudo ./sixpair`

Plug in the PS3 with USB cable. Hit center PS logo button. Get and build the command line pairing tool. Run it:

1. wget http://www.pabr.org/sixlinux/sixpair.c
1. gcc -o sixpair sixpair.c -lusb
1. sudo ./sixpair

Use bluetoothctl to pair

1. `bluetoothctl`
1. `agent on`
1. `devices`
1. `trust <MAC ADDRESS>`
1. `default-agent`
1. `quit`

Unplug USB cable. Hit center PS logo button.

To test that the Bluetooth PS3 remote is working, verify that /dev/input/js0 exists.

`ls /dev/input/js0`

##### FIX perl: warning: Setting locale failed
Add to .zshrc:

##### Setup zsh
1. Install ZSH `sudo apt-get install zsh`
1. `chsh -s /bin/zsh` Change shell as user, not root!
1. `sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
1. Setup ZSH
   1. Enable `export PATH=$HOME/bin:/usr/local/bin:$PATH`
   1. . activate env from donkeycar
#### Setup vim
.vimrc
sudo apt install vim
sudo apt-get install vim-gui-common
sudo apt-get install vim-runtime

```
syntax on
set number
"set expandtab
"set tabstop=4
"set list
"set backup
```
##### Get MULE
mkdir git
cd git
git clone https://github.com/MarcusJones/muleAI.git
pip install click
pip install pyyaml==3.10
pip install adafruit-pca9685
pip install RPi.GPIO
pip install picamera


#### OLD: JUNE 15
1. Download donkey_2.5.0_pi3.zip
1. Run Etcher, flash
1. Created `wpa_supplicant.conf` on `BOOT` partition
1. Boot RPi with disk
1. `ping donkeypi.local`, works
1. `ssh pi@donkeypi`, `raspberry` works
1. `passwd` changed
1. Hostname changed to `muleai`
1. Install ZSH
   1. `sudo apt-get install zsh`
   1. ~`sudo chsh -s /bin/zsh`~
   1. `chsh -s /bin/zsh` Change as user, not root!
   1. ~`curl -L http://install.ohmyz.sh | sudo sh`~
   1. `sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
1. Setup ZSH
   1. Enable `export PATH=$HOME/bin:/usr/local/bin:$PATH`
   1. . activate env from donkeycar
1. Check
   1. Python version 3.5.3
   1. `tf.__version__ = '1.8.0'`
   1. No Keras installed
1. Set git config
   1. `$ git config --global user.name "John Doe"
   1. `$ git config --global user.email johndoe@example.com`
   1. 10 hour password `git config --global credential.helper 'cache --timeout=36000'`
1. Git clone
1. **python mule.py: **
1. `pip install click`
1. Install pyyaml
   1. `pip install pyyaml` FAILED
   1. `sudo apt install python-yaml` Doesn't help
   1. `pip install pyyaml==3.10` WORKS
1. Change locale with raspi-config
   1. en_US.UTF-8 FAILED
   1. check `/etc/default/locale`
   1. You can fix the issue by setting the locale to en_US.UTF-8 for example:
```
$ export LANGUAGE=en_US.UTF-8
$ export LANG=en_US.UTF-8
$ export LC_ALL=en_US.UTF-8
$ locale-gen en_US.UTF-8
$ dpkg-reconfigure locales
```
1. `ImportError: No module named 'RPi'`
   1. `pip install RPi.GPIO`
1. ImportError: No module named 'cv2'
   1. ~pip install opencv~
   1. `pip install opencv-python` WORKS
1. ImportError: libImath-2_2.so.12
   1. `sudo apt install libgtk2.0-dev` Error remains
   1. `sudo apt-get install python-opencv` WORKS
1. ImportError: libgstbase-1.0.so.0
   1. `sudo apt-get install build-essential` (Already installed)
   1. `sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev` (Already installed)
   1. `sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev` (Some new installs)
   1. Error remains
   1. `sudo apt install libqt4-test` Error remains
   1. `sudo apt autoremove`
1. Moved cv2 out of module level for now...
1. No module named 'Adafruit_PCA9685'
   1. pip install adafruit-pca9685
1. No module named 'picamera'
   1. pip install picamera
1. DONE

## [B] 32 GB - virgin donkeycar
### Install
1. Pure donkeycar image install
1. `ssh pi@pure` works immediately
1. `sudo raspi-conf`
  1. Update
  1. Hostname=pure
  1. Ensure camera, I2C interface enabled
  1. Expand partition
  1. Change locale
    * disable en_GB.UTF-8
    * enable en_US.UTF-8
1. Change resolution in /boot/config.txt file
  * Framebuffer_width=320
  * Framebuffer_height=200
1. Update linux: `sudo apt update` `sudo apt upgrade`
1. `/donkeycar $ git pull`
1. `pip install -e .`

### Testing
1. Test the install
  * Virtualenv = (dk)
  * `python` = 3.4.2
1. `~/d2/python manage.py drive`
  * http://pure:8887
  * WORKS


### Joystick
1. Install and test diagnostic tools

dmesg

bluetoothctl
