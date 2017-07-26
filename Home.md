Welcome to the Bitscout!

Bitscout ISO can be built on any Debian-based Linux system, including running from a LiveCD. 

For the sake of demo we used Ubuntu 16.04 LiveCD (as the base system) to show that it can be easily done by anyone. Whether you are Mac OS X or Windows user you don't need to install Linux to build Bitscout: fetch and run the builder using Ubuntu LiveCD, save the ISO file to USB drive and use it.

To see how it is done, please check out this video: <br/>
https://www.youtube.com/watch?v=knA0NS9tWsY

Simple steps are required from the user who started Ubuntu LiveCD and wants to build Bitscout:
1. Install git:<br/>
`$ sudo apt install git`
2. Fetch the project files from Github:<br/>
`$ git clone --recursive https://github.com/vitaly-kamluk/bitscout`
3. Start the builder<br/>
`$ cd bitscout`<br/>
`$ ./automake.sh`
4. Choose build size and answer the basic questions about VPN. Wait for the build process to complete.
5. Find your freshly built ISO file in the same directory:<br/>
`$ ls -la`
