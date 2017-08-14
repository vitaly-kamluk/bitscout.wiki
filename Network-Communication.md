# Network Communication #
A running Bitscout instance uses multiple network interfaces and if you are an expert using it, you shall understand how the network communication is designed.

## Network Interfaces ##
![](https://image.ibb.co/eaVCjv/network_interfaces.png)

### Host Interfaces ###
Physical interfaces on the host system may include but are not limited with Ethernet and Wifi network cards, which are named by default as following:  
* **eth0**  
* **eth1**  
...
* **wlan0**  
...  
  
If VPN connection is established you may see a virtual network interface **tap0** on the host. This interface by default should have IP **10.1.0.2**, which is assigned by the VPN server.  
  
In addition there are two virtual interfaces that are used to communicate with the expert's container:
* **lxcbr0**  (bridge interface with IP **10.0.3.1**)
* **veth???** (i.e. veth1HGI9C, created by LXC)
  
### Container Interfaces ###
Container has just one interface (excluding loopback **lo**): **eth0** with IP **10.0.3.2**. This interface is used to communicate with the host system. In fact the host system uses it to forward SSH connections (TCP port 22) from VPN link to the container. 

