This section describes instructions to modify Bitscout configuration setting files to suit your requirement.  

# VPN Settings #  
During initial run, it will prompt for VPN Server, protocol and port number which shall not be prompted on subsequent run, however it can be modified manually.  
To modify the VPN settings:  
1. Go to config folder  
`cd ./config`  
1. Open bitscout-build.conf for editing, using a text editor (e.g. vi)  
`vi bitscout-build.conf`  
3. Update the entries accordingly  
`GLOBAL_VPNSERVER=new_vpn_server`  
`GLOBAL_VPNPROTOCOL=new_protocol_type`  
`GLOBAL_VPNPORT=new_port_number`  
4. Save the config file.  
5. When `automake.sh` script is executed again, it will use the settings from `config/bitscout-build.conf`
Note that you do not need to re-download all files when rebuilding after change of settings.  


