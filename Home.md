# Welcome to the iNethi wiki!

## Items that can be deployed
### Always included
| Component        | Short description   | URL to reach it (local deployments)  |
| ------------- |-------------| -----|
| Traefik      | Reverse proxy |traefik.inethilocal.net  |
| Grafana      | Data visualization |grafana.inethilocal.net  |
| Prometheus  | Event monitoring and alerting |prometheus.inethilocal.net  | 

### Recommended items
| Component        | Short description   | URL to reach it (local deployments)  |
| ------------- |-------------| -----|
| Keycloak      | Identity and Access Management (IAM) software solution |keycloak.inethilocal.net  |
| RADIUSdesk      | Web-based management platform and front-end for FreeRADIUS|radiusdesk.inethilocal.net  |
| Backend  | Services for authentication, crypto currency and user management |backend.inethilocal.net  | 
| Open5GS with Open5GS-NAS  | Open5GS server with RADIUS capable NAS to manage usage  |(see Open5GS NMS)| 
| Open5GS NMS  | Advanced NMS for Open5GS  |open5gs-nms.inethilocal.net | 

### Optional items
| Component        | Short description   | URL to reach it (local deployments)  |
| ------------- |-------------| -----|
| Azuracast    | Self-hosted web radio management |azuracast.inethilocal.net  |
| DNSMasq      | DNS server |-  |
| Jellyfin  | Media server |jellyfin.inethilocal.net  | 
| Kiwix  | Identity and access management  |kiwix.inethilocal.net| 
| Moodle  | Learning management system  |moodle.inethilocal.net | 
| Nextcloud  | File sharing, backups and collaboration  |nextcloud.inethilocal.net |
| WordPress  | Build your own website  |wordpress.inethilocal.net |
| Splash  | Captive portal  | splash.inethilocal.net |
  
## Types of deployments
Please select one of the following starting points:
* [All on local server](https://github.com/iNethi/inethi/wiki/Deploy-Local-Server)
* [All on local network](https://github.com/iNethi/inethi/wiki/Deploy-Local-Network)
* [Local network and public network](https://github.com/iNethi/inethi/wiki/Deploy-Local-Public)

## Important background knowledge
Make sure you understand the following technologies and concepts
* [Docker introduction](https://github.com/iNethi/inethi/wiki/Docker-Introduction)
* [Traefik reverse proxy](https://github.com/iNethi/inethi/wiki/The-inethi%E2%80%90traefikssl-Container) 
* [inethilocal.net](https://github.com/iNethi/inethi/wiki/HTTPS-FQDN-DNS)

## Installing iNethi

### Public Server - Prep

* [DNS for LetsEncrypt](https://github.com/iNethi/inethi/wiki/DNS-For-LetsEncrypt) (for a public server)
* [Wireguard VPN](https://github.com/iNethi/inethi/wiki/Wireguard-VPN) (public network with local network setups)

### Public and local installs

* [Config Files](https://github.com/iNethi/inethi/wiki/Configuration-Files)
* [Installing iNethi system](https://github.com/iNethi/inethi/wiki/Overview-Developer-Notes)
* [Installing Backend API](https://github.com/iNethi/inethi/wiki/Install-Backend)

## Configuring iNethi

* [Keycloak, RADIUSdesk and Backend](https://github.com/iNethi/inethi/wiki/Backend-Detail)
* [RADIUSdesk and Open5GS-NAS](https://github.com/iNethi/inethi/wiki/RADIUSdesk-Open5GSNAS)
* [Health Checks](https://github.com/iNethi/inethi/wiki/Health-Checks)

## Developer Notes
* Some developer notes can be found in the following links
* [Overview](https://github.com/iNethi/inethi/wiki/Overview-Developer-Notes)
* [Pre-Installation](https://github.com/iNethi/inethi/wiki/Pre-Installation-Developer-Notes)
