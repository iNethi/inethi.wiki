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
### Captive Portal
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
* When we now try to go to a website in our Chrome browser which are attached to the UE we are redirected to the captive portal.

<img width="903" height="869" alt="captive_portal" src="https://github.com/user-attachments/assets/5a578f1c-6d81-4d46-b6cc-62ec3cf4f42d" />

* This is because the Open5GS-NAS is not yet registered on RADIUSdesk as a RADIUS client.

## RADIUSdesk -> Add RADIUS Client
* We can open our RADIUSdesk interface and navigate to ```RADIUS``` -> ```RADIUS Clients```.
* Click on the ```New Arrivals``` (Green Car Button).
* This will show the Open5GS-NAS as a new arrival. See screenshot below

<img width="1259" height="384" alt="new_arrival" src="https://github.com/user-attachments/assets/6b34aa92-f3a3-458b-bbc0-09a087ab6657" />

* Attach it as a RADIUS Client in the Open5GS Cloud.

## RADIUSdesk -> Add Permanent User
* We will also add a Permanent User using our convention for the ```imsi = 001010000000002``` number.
* It is important that the Static IP matches the IP Address which we asinged to the SIM card since RADIUSdesk will use that to identify the user.
* Everything should now be in place on the RADIUS side to authenticate the subscriber.

## RADIUSdesk -> Active User

* Restart the Open5GS-NAS once more and try to get to the Internet through Chrome.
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
* You should see the user ```OPN5G_0002``` now flagged as active.

<img width="1246" height="566" alt="active" src="https://github.com/user-attachments/assets/18a2e794-e498-4649-be7c-7c031c868af5" />

## Speed test
* We can now test the connection on Chrome
* In the screenshot below we can see how the profile's speed limits are applied to the user.

<img width="889" height="478" alt="speed" src="https://github.com/user-attachments/assets/53b11366-7449-4d0f-970c-1aff60a26b70" />

## RADIUSdesk COA
* Finally we can test COA where RADIUSdesk will instruct Open5GS-NAS to re-authenticate the specific user.
* This comes in handy when for instance we suspend a user's account or we want to give them more bandwidth.
* See the screenshot below where we moved them to a faster profile:

<img width="912" height="325" alt="high_speed" src="https://github.com/user-attachments/assets/b9ef63fe-2a55-4dbb-b674-0631e540b975" />



