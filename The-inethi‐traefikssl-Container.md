# inethi-traefikssl
* As mentioned in some of the other Wiki pages, **inethi-traefikssl** is central to the iNethi system.
* This page will explore it in more detail.
* Lets start by looking at the function of Traefik which is the main binary running on the **inethi-traefikssl** container.
## Traefik introduction
* Traefik is a modern reverse proxy and ingress controller - the thing that sits in front of your apps and routes internet traffic to the right container/service.
* Think of it as a _smart traffic cop_ for microservices.
### Why people use it instead of Nginx / Apache:
1. **Auto-discovery**. You don't write config files manually. You run a container with a label like traefik.http.routers.myapp.rule=Host(myapp.com) and Traefik instantly detects it and starts routing to it. Works natively with Docker, Kubernetes, Docker Swarm, etc.
1. **Automatic HTTPS**. It will get and renew Let's Encrypt certificates for you automatically. Zero manual certbot.
1. **Built for cloud-native.** Nginx was designed for static servers. Traefik was designed in 2015 for containers that appear and disappear constantly.
### What it does in practice:
* Internet -> Traefik (on port 80/443) -> decides -> Container A / Container B / Service C based on domain, path, headers.
```bash
myapp.com -> Traefik -> myapp container :3000
api.myapp.com -> Traefik -> api container :8000
```
* If you're running Docker/Kubernetes with lots of services that come and go, Traefik saves you hours of config. (This is why the iNethi system uses it)
### Traefik in Ansible tasks
* The iNethi installer makes use of Ansible to install selected components.
* Most of these components are Docker containers.
* See the snippet below as a sample from on of the Ansible tasks
```yaml
- name: Start Radiusdesk Docker Container
  docker_container:
    name: radiusdesk
    image: dirkvanderwalt/radiusdesk:latest
    restart_policy: unless-stopped
    state: started
    env:
      PHP_INI_SCAN_DIR: ":/p/gd:/p/sqlite3"
      PHP.cgi.fix_pathinfo: "1"
      PHP_SELF: "/index.php"
    ports:
      - "1812:1812/udp"
      - "1813:1813/udp"
    labels:
      traefik.enable: "true"
      traefik.http.routers.radiusdesk.rule: "Host(`radiusdesk.{{ INETHI_LOCAL_DOMAIN }}`)"
      traefik.http.routers.radiusdesk.entrypoints: "websecure"
    networks:
      - name: "{{ BRIDGE }}"
```
* Let's connect to inethi-traefikssl to explore the iNethi implementation a bit more.

## Exploring inethi-traefikssl
* Docker has a handy command called **docker inspect** to show more info on various aspect of a Docker container.
### Docker mounts
* Docker allows a container to mount certain files or directories that are outside the container to files or directories inside the container.
* This allows the container's data to be visible from outside the container and also gives the ability to easily back up important data.
* Folders containing a database or config files are examples of such. 
* To get the mount points for inethi-traefikssl:
```bash
docker inspect inethi-traefikssl --format '{{json .Mounts}}' | jq
```
* Here is the output:
```bash
[
  {
    "Type": "bind",
    "Source": "/mnt/data/traefik/traefik.toml",
    "Destination": "/etc/traefik/traefik.toml",
    "Mode": "rw",
    "RW": true,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/mnt/data/traefik/letsencrypt",
    "Destination": "/letsencrypt",
    "Mode": "rw",
    "RW": true,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/var/run/docker.sock",
    "Destination": "/var/run/docker.sock",
    "Mode": "ro",
    "RW": false,
    "Propagation": "rprivate"
  }
]
``` 
* In our case the important mount points are the config file **traefik.toml** and the **letsencrypt** folder.
* **inethi-traefikssl** makes use of  **letsencrypt** (LetsEncrypt) to generate SSL certificates for the valid FQDNs that it was configured for.
* We will unpack the config file a bit more later in this page, however keep in mind that Traefik works dynamically together with Docker so that the config file does not give an accurate picture of the current routing serup. For that we will ask Traefik directly.

### Docker Network
* Docker provides a couple of ways to configure and set up the networking of Docker containers.