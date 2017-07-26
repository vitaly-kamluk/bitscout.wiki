# Preparing Bitscout ISO File #  
To generate new ISO file you will need Ubuntu system (tested on Ubuntu 16.04). If you are running on MacOS X or Windows, you can boot from Ubuntu Live CD instead (download at https://www.ubuntu.com/download/desktop) or install it on a virtual machine.  
Once you have Ubuntu running, start a terminal and follow the instructions below:  
1. Install git  
`$ sudo apt-get install git`
1. Download project from Github  
`$ git clone https://github.com/vitaly-kamluk/bitscout`  
1. Enter project directory and start build process  
`$ cd bitscout`  
`$ ./automake.sh`  
The process will ask you basic questions regarding designated size of image, custom kernel and VPN settings. When the process is finished you shall find a freshly generated ISO file in current directory.  
  
If you are unsure if you are doing it right, watch this video of early version build process:  
https://www.youtube.com/watch?v=knA0NS9tWsY

Note:  
The ISO creation may take from minutes to several hours depending on your internet bandwidth, preferences set in the beginning of the process and computing power of your PC.  
If you want just to play with Bitscout or use for quick research, we suggest to build medium size ISO without custom kernel compilation. This shall save you time for building while including some essential tools in the system. However, if you need to use Bitscout for real world forensics, we strongly recommend to use custom kernel at least (may increase ISO creation time for 3 hours on a single core CPU). Custom kernel includes kernel write-blocker patches to avoid accidental or unintended disk modification (for more information see https://github.com/msuhanov/Linux-write-blocker).  
  
# Creating Bootable Media #
Bitscout ISO file is a hybrid image file, which can be used to create bootable CD or USB drive. Once you have the ISO file you can burn this image on a CD using the same Ubuntu system used for building. You can use simple CD-burning software called Brasero which comes with Ubuntu.  
If you need to create bootable USB all you need is to run a simple command in the terminal after your ISO file is built:  
`$ sudo dd if=./bitscout-16.04.iso of=/dev/sdX`  
Where /dev/sdX is your designated USB storage device. Make no mistake when choosing the device name or you can lose data on your harddrive. Bitscout authors take no responsibility for the mistakes you make. To inspect attached disk drives and respective partitions use the following system command: `$ sudo lsblk`.  
  
# Setting Up Your Bitscout Server #
To use Bitscout remotely you need to have own server to run VPN service. There are no formal requirement for the base OS of the server as long as it can run OpenVPN. You can use free opensource Linux system for this (i.e. Ubuntu server, see https://www.ubuntu.com/download/server).  
  
The following instructions assume that you are running Debian-based Linux server such as Ununtu server.  
  
## Setup OpenVPN ##  
1. Install openvpn package  
`$ sudo apt-get install openvpn`  
1. Copy your OpenVPN config and keys from Bitscout build machine (bitscout/exports/etc/openvpn/) to /etc/openvpn/.  
1. Start OpenVPN instance  
`$ sudo systemctl start openvpn@scout.service`  
  
For more information or troubleshooting, please see official OpenVPN HowTo at  
https://openvpn.net/index.php/open-source/documentation/howto.html. 
  
## Setup Chat Server ##  
As far as Bitscout suggests remote cooperation of 2+ users it makes sense to use simple chat to coordinate actions. We suggest to use lightweight IRC communication for that.  
1. Install IRC service  
`$ sudo apt-get install ngircd`  
1. Copy ngircd.conf file from Bitscout build machine (bitscout/exports/etc/irc/ngircd.conf)  
1. Start IRC service  
`$ sudo systemctl start ngircd.service`  

# Using Bitscout #  
## Startup Process ##  
To start Bitscout you must change your system boot order to enable booting from removable media (CD-Rom or USB). If the media with Bitscout is supported you shall see Bitscout boot menu. It will automatically boot in normal mode in 10 seconds if no keys are pressed.  
  
## Bitscout Management Tool ##  
If Bitscout started successfully it opens Text UI management tool on the console. We don't use any GUI tools and graphical server on purpose: there are plenty of text mode tools for all forensic procedures and exluding GUI makes the system compact, fast and optimal in memory and CPU usage.  
Bitscout Management Tool is designed for intuitive usage by common users. It consists of menus and submenus ehich can be navigated using keyboard arrow and Enter keys.  

### Network Configuration ###  
In most of cases Bitscout doesn't require configuration as everything is automated to provide remote expert with access to the guest container. However, if the system owner uses static IPs instead of DHCP, it has to be set in Network Settings -> Static IP -> eth0.  
If internet access requires proxy eith authentication it can be set in Network Settings -> HTTP Proxy or Network Settings -> Socks Proxy.  
