# Wireguard VPN Setup
## Introduction
* When you deploy Opne5GS with Open5GS-NAS in a local network with the RADIUS server (RADIUSdesk) on a public network, there needs to be a direct connection between them.
* We recommend using Wireguard to set up a VPN tunnel between them.
* This page has the instructions which can be used as reference.
## Why a VPN is required
* Refer to the image below: 

<img width="498" height="690" alt="inethi-local-network-public-vpn" src="https://github.com/user-attachments/assets/c7e2c90a-a1b9-4330-b2e6-37d182383086" />

* Open5GS-NAS uses the RADIUS protocol to communicate with RADIUSdesk for AAA (Authentication, Authorization and Accounting).
* The RADIUS protocol also include an extension called  CoA (Change of Authorization) that allows a RADIUS server to dynamically modify, re-authenticate, or terminate a live user or device session on a Network Access Server (NAS) or access point in real time.
* The RADIUS server in effect becomes the client and the RADIUS client becomes a RADIUS server during CoA.
* The standard CoA port is UDP 3799.
* For RADIUSdesk (the client during CoA) then to reach Open5GS-NAS (the server during CoA) on the local network, we use a VPN to get through the typical NAT firewall.

## Why is CoA required
* CoA are used to help with the following scenarios:
  * An Open5GS user upgraded their service to a higher speed plan and it needs to activated.
  * An Open5GS user's data credits ran out, they completed the purchase of a new bundle and it needs to be activated.
  * An Open5GS user's device got infected with a virus and their Internet connection needs to be terminated.
* CoA happens automatically during some API calls from the **Backend** component.
* It can also happen as a result from actions on the RADIUSdesk admin GUI, e.g. when you terminate the active session of an Open5GS user.
* The rest of the page will cover the install instructions which can be used as a reference.

## Wireguard deployment

* Although Wireguard is actually a peer to peer VPN solution most people use it more in a hub and spoke deployment.
* This means that we will have a designated Wireguard member that will become the contact point with the public IP address.
* In this page we will cover such a configuration where we will:
   * Install Wireguard on a iNethi public server with a public IP Address (2.29.106.78).
   * We will also configure the iNethi local server to be a client to this Wireguard server.
   * We will look at the options for your Wiregard client traffic.
   * We will also cover handy troubleshooting commands.

## Wireguard iNethi public server install
* Install WireGuard
```bash
sudo apt update
sudo apt install wireguard -y
```


