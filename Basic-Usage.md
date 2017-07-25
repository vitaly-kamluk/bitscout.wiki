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
  
If you are unsure if you are doing it right, watch this video of the build process:  
https://www.youtube.com/watch?v=knA0NS9tWsY

Note:  
The ISO creation may take from 20 minutes to several hours depending on your internet bandwidth, preferences set in the beginning of the process and computing power of your PC.  
If you want just to play with Bitscout or use for quick research, we suggest to build medium size ISO without custom kernel compilation. This shall save you time for building while including some essential tools in the system. However, if you need to use Bitscout for real world forensics, we strongly recommend to use custom kernel at least (may increase ISO creation time for 3 hours on a single core CPU). Custom kernel includes kernel write-blocker patches to avoid accidental or unintended disk modification (for more information see https://github.com/msuhanov/Linux-write-blocker).  