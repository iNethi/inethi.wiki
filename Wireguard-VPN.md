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
* Create the private and public key pair for the server. Keep the private key secure.
```bash
# Generate private key
wg genkey | sudo tee /etc/wireguard/server_private.key
# Derive public key
sudo cat /etc/wireguard/server_private.key | wg pubkey | sudo tee /etc/wireguard/server_public.key
# Restrict permissions
sudo chmod 600 /etc/wireguard/server_private.key
```
* Note down the output of the public key command. You will need it for the laptop configuration.
* Identify your server's main network interface name:
```bash
ip route show default | awk '{print $5; exit}'
#Our VPS server's is eth0
```
* create the config file at **/etc/wireguard/wg0.conf**
```INI
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <PASTE_SERVER_PRIVATE_KEY_HERE>
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PreDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```
* Allow the server to forward traffic from the VPN to the internet
```bash
# Enable IP forwarding persistently
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl -p /etc/sysctl.d/99-wireguard.conf
```
* Start the service manually
```bash
sudo wg-quick down wg0 
sudo wg-quick up wg0
```
* Check its status
```bash
sudo wg show
#It should show something like this:
interface: wg0
  public key: KBMoC7d2OR4yF8sWNIm5EpV8ArhY0XEe4NLk37GY7yE=
  private key: (hidden)
  listening port: 51820
```
* To make the service start up automatically after a reboot
```bash
sudo systemctl enable wg-quick@wg0
 
# 1. Bring down the manual one
sudo wg-quick down wg0
 
# 2. Let systemd start it cleanly
sudo systemctl restart wg-quick@wg0
sudo systemctl status wg-quick@wg0
 
# 3. Check
sudo wg show
```
* You Wireguard server should now be installed and running.
* It does not yet have any clients defined.
* This will be covered in the next section

## Client Setup (iNethi local server install)
* On the client machine do the following.
* Install Wireguard
```bash
sudo apt update
sudo apt install wireguard -y
```
* Generate the keys on the iNethi local server
```bash
wg genkey | tee client_private.key | wg pubkey > client_public.key
```
* Note down the output of the public key command. You will need to paste this back into the server.

### Back to the iNethi public server
* Edit the server config file
```bash
sudo vi /etc/wireguard/wg0.conf
```
* Append the following peer block at the bottom.
* Replace <PASTE_CLIENT_PUBLIC_KEY_HERE> with the key you generated on the iNethi local server.

```INI
[Peer]
PublicKey = <PASTE_CLIENT_PUBLIC_KEY_HERE>
AllowedIPs = 10.8.0.2/32

```
*  Save and exit, then restart the server service to apply the change:
```bash
sudo systemctl restart wg-quick@wg0
```
### Create the Client Configuration File
* Back on your client machine, create the config file at **/etc/wireguard/wg0.conf**.
* Paste your client private key, and the server public key you generated at the beginning of the document.
```ini
[Interface]
Address = 10.8.0.2/24
PrivateKey = <PASTE_CLIENT_PRIVATE_KEY_HERE>
# Activate DNS if you want everything through the tunnel
#DNS = 1.1.1.1
 
[Peer]
PublicKey = <PASTE_SERVER_PUBLIC_KEY_HERE>
Endpoint = 2.29.106.78:51820
#If ALL traffic needs to go through the tunnel
#AllowedIPs = 0.0.0.0/0
AllowedIPs = 10.8.0.0/24
PersistentKeepalive = 25
```
> [!TIP]
> 1. AllowedIPs = 0.0.0.0/0 routes all your client's internet traffic through the server. 
> 1. If you only want to access the server's private network, you can narrow this down (e.g., to 10.8.0.0/24).

* Start the VPN on your client
```bash
sudo wg-quick up wg0
```
* To make the service start up automatically after a reboot 
```bash
sudo systemctl enable wg-quick@wg0
 
# 1. Bring down the manual one
sudo wg-quick down wg0
 
# 2. Let systemd start it cleanly
sudo systemctl restart wg-quick@wg0
sudo systemctl status wg-quick@wg0
 
# 3. Check
sudo wg show
```
* Confirm that the client and server can ping each other:
```bash
#From the server:
ping 10.8.0.2
#From the client:
ping 10.8.0.1
```
* You should now have a working Wireguard setup with a client and server.

> [!CAUTION]
> 1. If your cloud provider (like AWS, Azure, or Google Cloud) has an external firewall or security group, you must also allow UDP port 51820 inbound in their web console.

