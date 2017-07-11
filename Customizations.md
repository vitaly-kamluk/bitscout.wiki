This section describes instructions to modify bitscout configuration setting files to suit your requirement.  

<b><u>OpenVPN Settings</u></b><br>
During initial run, it will prompt for VPN Server, Protocol and Port which shall not be prompted on subsequent run which can be modified manually.<br>
To modify the VPN settings:<br>
1. Navigate to config folder<br>
`cd ./config`
2. Open bitscout-build.conf for editing, using a text editor (e.g. vi)<br>
`vi bitscout-build.conf`
3. Update the entries accordingly<br>
`GLOBAL_VPNSERVER=new_vpn_server`<br>
`GLOBAL_VPNPROTOCOL=new_protocol_type`<br>
`GLOBAL_VPNPORT=new_port_number`<br>
4. Save the config file
5. When `automake.sh` script is executed, it will parse the new settings from `config\bitscout-build.conf`

