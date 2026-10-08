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
* If you're running Docker/Kubernetes with lots of services that come and go, Traefik saves you hours of config. (This is why the iNethi system uses it)
```
