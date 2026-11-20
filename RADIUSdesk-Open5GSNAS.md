# RADIUSdesk and Open5GS-NAS
## Introduction
* Open5GS-NAS is an add-on program used together with Open5GS to provide RADIUS based AAA.
* Open5GS-NAS provides the following functionality:
   * Redirect to captive portal on RADIUS Auth-Reject.
   * On RADIUS Auth-Accept the following can be specified
        * Bandwidth limit up and Bandwidth limit down
        * Total data usage limit
        * Total session time limit
   * RADIUS Accounting is supported.
   * COA / POD to allow disconnection form the RADIUS server.

## Prerequisites
* We assume you already have a direct connection between the Open5GS-NAS server and the RADIUSdesk server.
* We will need that for COA which are initiated from the RADIUSdesk server.
* We also assume you followed the **Backend and RADIUSdesk** configuration page and have a ```Cloud```, ```Realm``` and ```Profiles``` defined.
* Finally we assume you have a UE to test with e.g. like our setup with the srsRAN (```UE``` -> ```eNodeB``` -> ```Open5GS Core``` -> ```Internet```)

## Configure Open5GS-NAS
* Open5GS-NAS are configured by the ```/etc/captive-portal/captive_portal.conf``` file.
* We need to specify the IP Address of the RADIUS server which it will use along with the shared secret.
* In our setup it will be the Wireguard VPN IP of the RADIUS desk server. (10.8.0.1)
```INI
[acct_updates]
update_interval_min = 5
check_interval_sec = 60
state_file = /var/lib/captive-portal/portal_state.json

[radius_server]
radius_server = 10.8.0.1
radius_secret = testing123
radius_auth_port = 1812
radius_acct_port = 1813
timeout = 5

[nas_info]
nas_ip_address = 10.8.0.2
nas_identifier = iNethi-NAS-01
nas_port_type  = Wireless-802.11
rd_captive_portal_version =  1.0

[captive_portal]
subnet = 10.45.0.0/16
gateway = 10.45.0.1
redirect_ip = 10.45.0.1
redirect_http_port = 3990
redirect_https_port = 4990
state_file = /var/lib/captive-portal/portal_state.json
overrides_file = /var/lib/captive-portal/device_overrides.json
device_timeout = 180
max_devices = 100
log_level = DEBUG

[walled_garden]
entries_csv = 192.168.8.0/24,164.160.89.129


[traffic_shaping]
bw_iface = ogstun
ifb_iface = ifb0
ibw_total = 100mbit

```
* After you update the file, restart the Open5GS-NAS

```bash
#Captive Portal
sudo systemctl stop captive-portal
sudo systemctl start captive-portal
sudo systemctl status captive-portal

#Accounting Updates
sudo systemctl stop accounting-updates
sudo systemctl start accounting-updates
sudo systemctl status accounting-updates

```


