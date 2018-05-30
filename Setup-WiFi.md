# WPA Supplicant
Setup  file located here: 
~/etc/wpa_supplicant/wpa_supplicant.conf

~~~~~~~~~~~~~~~~~~
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="your network name"
    psk="your password"
}
~~~~~~~~~~~~~~~~~~





# Troubleshooting: 
## Pi has an IP but can't connect from host ...
Can't ping the RPi from the host?
Try the opposite: ping the host FROM the Rpi!

## Linux hostname command
hostname -I
    -I, --all-ip-addresses

Hostname
sudo nano /etc/hostname

    
Display all network addresses of the host. This option enumerates all configured addresses on all network interfaces. The loopback interface and IPv6 link-local addresses are omitted. Contrary to option -i, this option does not depend on name resolution. Do not make any assumptions about the order of the output.

## Linux ifconfig command

## 

# Other notes

https://wiki.archlinux.org/index.php/WPA_supplicant

https://wiki.netbsd.org/tutorials/how_to_use_wpa_supplicant/

https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

Edit WPA Supplicant
COmmented out others
ping www.google.com
WORKS
hostname -I on both
Ping each other
ssh pi@}IP ADDRESS{

WORKS

NOTE: AT HELLA THERE IS NO NAME RESOLUTION IN SERVER!!!!!


Host: 192.168.2.118

RPi: 192.168.2.136



https://www.linuxquestions.org/questions/linux-networking-3/can%27t-ping-linux-computer-by-ip-address-unless-it-pings-the-other-computer-first-4175476222/

Hi all, I've got a real doozy of a question. I'm trying to troubleshoot a Samba problem on my computer running Ubuntu 13.04 (Raring Ringtail), and I discovered that pinging it by IP address from another computer times out, unless the Ubuntu computer has pinged the other computer first. Pinging by hostname doesn't work either.

The Ubuntu computer is connected to a DSL router via WiFi. The other two computers in the network run Windows XP; one uses WiFi and the other uses ethernet. The computers are all in the usual 192.168.0.x subnet, and all have 255.255.255.0 subnet masks. The Ubuntu computer's firewall ufw is inactive. I did "iptables -L" and there doesn't seem to be any other firewalling happening. The Windows computers ping each other without any problem.

I tried running tcpdump:
rob@teeny:~$ sudo tcpdump -ni eth1
13:08:46.754758 ARP, Request who-has 192.168.0.105 tell 192.168.0.1, length 28
13:08:46.754817 ARP, Reply 192.168.0.105 is-at 00:26:82:af:a1:f6, length 28

The computer receives an ARP request from the gateway and responds to it, but it never sees the ping!

The strange thing is that if I ping the Windows computer first, then as long as the Windows computer is listed in the ARP cache as shown by "arp -a", then the Ubuntu computer will respond to ping requests, but the response times vary tremendously, from 1 ms to timing out:


Okay, Google pointed me to this bug: https://bugs.launchpad.net/ubuntu/+s...wl/+bug/414724 , which explains my problem. Finally! The bug is in the drivers for the Broadcom BCM4313 wifi chipset, which are contained in the bcmwl-kernel-source Ubuntu package. (There is a different driver in the broadcom-sta package; I'm not sure if switching drivers would solve my problem or not.)

So the work-around is to insert a static entry in the ARP cache for all the other computers in the network that need to interact with the affected computer. For a Windows computer, "arp -h" gives an example of how to do that; for a Linux machine, "man arp" should tell you what you need to know. Also the affected computer needs to always have the same IP address, either a static IP address or a DHCP reservation, so that the static ARP entries are guaranteed to be correct. For me there aren't many other computers on my home network, so the work-around isn't much of a hardship. I did the work-around, and now both ping and Samba seem to work, hooray!

Good call again jefro predicting that the problem was a driver! Thanks, it meant a lot to me that someone cared enough to look into my problem.

