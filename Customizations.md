This section describes instructions to modify Bitscout configuration and script files to accommodate your requirements.  

# Customization Approach #  
Please analyse current scripts before customizing them. Here are some general advice for Bitscout contributors:
1. Stick to current design and template-based strategy.  
1. Make the code as short and as readable as possible. Do not overload it with complex expressions.  
1. If you add another stage (script) into **automake.sh** make sure that running it repeatedly does not break the final product. I.e. if your script adds another user, make sure that it verifies first that this user has not been added already.  

You should be able to add modification to files inside ./resources and ./scripts directory and rerun only those scripts that apply your changes to the final product. There is no need to restart build process from scratch every time.

Should you need to add some manual temporary modifications (i.e. install/remove/configure software packages) you can enter target filesystem using **./scripts/chroot_enter.sh** script. To quit, press Ctrl+D or type *exit* and press Enter.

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

# Architecture #  
Bitscout constructor builds 32-bit x86 system by default, because it can be started on 32-bit and 64-bit x86 systems. However, there are cases when you may want to run 64-bit kernel, i.e. to enable hardware virtualization support for 64-bit virtual machine. In this case you can change the base architecture in **./scripts/functions** file (change **BASEARCHITECTURE** variable from **i386** to **amd64**) before starting to build ISO file.
