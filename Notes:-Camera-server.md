# Motion

https://github.com/Motion-Project

`sudo apt install motion`

# For MMAL camera
`sudo modprobe bcm2835-v4l2 ` 

Raspberry Pi cameras can be set up two different ways. If Motion is installed by using the apt packages (e.g. apt-get install motion), then the camera must be set up using the bcm2835-v4l2 module which creates a v4l2 device for the camera. Users will need to install this module using the command sudo modprobe bcm2835-v4l2. This will set up the camera as a normal v4l2 device and it can be accessed via a standard /dev/videoX device. If Motion is built from source or installed via the deb packages on the project release page, then an additional option is to set up the camera using the mmalcam_name parameter or using the bcm2835-v4l2 module. When Motion is installed via apt, the mmalcam option is not available.


## Outdated? 
?? To work with the Pi Camera you need a special version of Motion that supports MMAL cameras. The easiest way to install this is by downloading and installing a deb file as follows

wget github.com/Motion-Project/motion/releases/download/release-4.0.1/pi_jessie_motion_4.0.1-1_armhf.deb 


# Alternatively, use Motioneyeos? 
This is a full OS instead, can try another time: 
https://github.com/ccrisan/motioneyeos/releases
wget https://github.com/ccrisan/motioneyeos/releases/download/20180401/motioneyeos-raspberrypi3-20180401.img.xz

# Or OpenCV?