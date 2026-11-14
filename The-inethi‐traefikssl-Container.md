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
> [!NOTE]  
> We cover the mount points should you need to tweak the Traefik config and add rules  to the ```/etc/traefik/dynamic``` folder.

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
    "Source": "/mnt/data/traefik/dynamic",
    "Destination": "/etc/traefik/dynamic",
    "Mode": "ro",
    "RW": false,
    "Propagation": "rprivate"
  },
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
> [!NOTE]  
> We cover the Docker network setup so you can understand the dynamic rules specified in Ansible tasks of the iNethi installer better.

* Docker provides a couple of ways to configure and set up the networking of Docker containers.
* With the iNethi setup we have the use of a bridge called **inethi-bridge-traefik**.
* You can see what networks are available in Docker with the following command:
```bash
docker network ls

#___This is the output on our system__
NETWORK ID     NAME                     DRIVER    SCOPE
fd9dc7d93cc4   bridge                   bridge    local
364a520ef7b9   docker_open5gs_default   bridge    local
0d8b3aa905bf   host                     host      local
e246b1a3917c   inethi-bridge-traefik    bridge    local
17e0830302a8   none                     null      local

```
* We can find more detail on the network setup of the **inethi-traefikssl** container with docker inspect.
```bash
docker inspect inethi-traefikssl --format '{{json .NetworkSettings.Networks}}' | jq

```
* This is what our system returns:
```bash
{
  "inethi-bridge-traefik": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "e246b1a3917c253a3656a1868a56484cc703c5b40da97b9bea46ca8018cbeccf",
    "EndpointID": "b471e46ed73d3af3f9bb6085bc18b89c695db4a02b64daa65c5ec6e73b4dbefa",
    "Gateway": "172.18.0.1",
    "IPAddress": "172.18.0.2",
    "MacAddress": "f2:f8:03:1c:7b:b3",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": [
      "inethi-traefikssl",
      "12a6264599e5"
    ]
  }
}

```
* We might want to know which others hosts / docker containers are also present on this bridged network.
* For this there is the **network inspect** command.
```bash
docker network inspect inethi-bridge-traefik 

#___ This is the output on our system ___

[
    {
        "Name": "inethi-bridge-traefik",
        "Id": "e246b1a3917c253a3656a1868a56484cc703c5b40da97b9bea46ca8018cbeccf",
        "Created": "2026-10-06T12:34:51.032481385+02:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Options": {},
        "Labels": {},
        "Containers": {
            "12a6264599e5f6fb5fe81543873532aacff346ec0588d82abc43370594392f7d": {
                "Name": "inethi-traefikssl",
                "EndpointID": "b471e46ed73d3af3f9bb6085bc18b89c695db4a02b64daa65c5ec6e73b4dbefa",
                "MacAddress": "f2:f8:03:1c:7b:b3",
                "IPv4Address": "172.18.0.2/16",
                "IPv6Address": ""
            },
            "55be32a7c6d02897276a77a164f47c198383fe652d09afd16301b6ae01e6230c": {
                "Name": "rdmariadb",
                "EndpointID": "cd892c0fa7f6866d7e7210c639a3d7d38732399d0ff831d0c8e1dc1ef08b6815",
                "MacAddress": "2e:34:9a:f7:14:13",
                "IPv4Address": "172.18.0.3/16",
                "IPv6Address": ""
            },
            "90d76b2d9cc24b9cca57a284e88ef80db4daed51725db60b2ede09e8f9a6f3ce": {
                "Name": "radiusdesk",
                "EndpointID": "1afee59ee5e98968e7ad7118a5f71795a8722f5b7d13d83e53d5aea8a187a973",
                "MacAddress": "ba:e7:1e:45:4c:b6",
                "IPv4Address": "172.18.0.6/16",
                "IPv6Address": ""
            },
            "c7e79786ed7364b11c7541aa1f1ac965c121a7820a325d1082f06d6b093820a9": {
                "Name": "inethi-grafana",
                "EndpointID": "6eb4efbe9f45c88f2b787dc5da1ccf84cf75f18785d27594ebd04e7c6931f6ba",
                "MacAddress": "aa:ba:8d:15:0c:b7",
                "IPv4Address": "172.18.0.7/16",
                "IPv6Address": ""
            },
            "e764c1bef0d85c434b90cda5e815e6b6c0d34f0299e29f2960e003d1eede761b": {
                "Name": "inethi-prometheus",
                "EndpointID": "846b310400e2aa885abbf1f8e8d86c97a9df86ca241793200670c0603e941000",
                "MacAddress": "56:79:2b:31:17:eb",
                "IPv4Address": "172.18.0.4/16",
                "IPv6Address": ""
            },
            "ef0eb2b30f849a6d8759e8a1d3087d45351afc14e01d7b00b0563341356f63c0": {
                "Name": "inethi-influxdb",
                "EndpointID": "335b68589682388637fdec89419732eb21e43febc0e4a4fd07205a438a4a314e",
                "MacAddress": "1e:2d:d1:a2:70:c8",
                "IPv4Address": "172.18.0.5/16",
                "IPv6Address": ""
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.18.0.0/16": {
                        "IPsInUse": 9,
                        "DynamicIPsAvailable": 65527
                    }
                }
            }
        }
    }
]

```
### Treafik config file traefik.toml
* Below is the main config file for Traefik:
```toml
[metrics]
  [metrics.prometheus]
    buckets = [0.1,0.3,1.2,5.0]

[api]
  dashboard = true

[providers.docker]
  exposedByDefault = false
  
[providers.file]
  directory = "/etc/traefik/dynamic"
  watch = true

[entryPoints.web]
  address = ":80"
  [entryPoints.web.http]  # Ensure this table is present
      [entryPoints.web.http.redirections]
        [entryPoints.web.http.redirections.entryPoint]
          to = "websecure"
          scheme = "https"


[entryPoints.websecure]
  address = ":443"
  [entryPoints.websecure.http.tls]
    certResolver = "letsencrypt"
    [[entryPoints.websecure.http.tls.domains]]
      main = "inethilocal.net"
      sans = ["*.inethilocal.net"]

[certificatesResolvers.letsencrypt.acme]
  storage = "/letsencrypt/acme.json"


[serversTransport]
  insecureSkipVerify = true


```

## Incoming requests to Traefik

* When there is an incoming request to port 443 on which Traefik is listening, it will look at the FQDN in the header to determine with which certificate it should proceed.
* For that to work two items has to be in place:
  1. A valid service running that matches the FQDN e.g. radiusdesk.inethilocal.net. This will typically be a Docker container but is not limited to only Docker containers and is determined by a rule set in the Traefik config file.
  1. A valid certificate matching the FQDN. We use Lets Encrypt to take care of this automatically.

### When there is no match
* When there is no match, Treafik will reply with the following:
```html
404 page not found
``` 