# Working with the Docker containers
* A Docker container can be seen as a lightweight Linux virtual machine.
* The iNethi system relies on Docker containers to provide various services.
* You are thus encouraged to become familiar with the basics of Docker.
## Start and Stop Docker containers
### Start all stopped containers
```bash
docker start $(docker ps -aq)
```
* ```docker ps -aq``` lists the IDs of all containers (running and stopped).
* ```docker start``` on an already-running container is a no-op, so this is safe.
### Stop all running containers
```bash
docker stop $(docker ps -q)
```
* ```docker ps -q``` lists the IDs of all **running** containers.
### Docker Restart Policies
* Restart policies might confuse a new Docker user.
* If for instance you shut down all the Docker containers from the terminal and then reboot the server, some Docker containers might not show up after the reboot.
* This is most likely a result of the container's restart policy.
* There are 4 policies:
   * **no** - Default. Never restart. If container crashes or server reboots, it stays off.
   * **on-failure[:max-retries]** - Only restart if it crashed (exit code != 0). Not if you stopped it manually. Good for jobs. Example: --```restart=on-failure:5```
   * **always** - Always restart. If it crashes, restart it. If server reboots, start it again. Even if you manually stopped it, Docker will start it on reboot.
   * **unless-stopped** - Same as always, but respects you. If YOU stopped it manually, it stays stopped after a reboot. **This is the one you want 99% of the time for servers.**
* To see the current Docker container's restart policies:
```bash
docker inspect --format='{{.Name}} -> {{.HostConfig.RestartPolicy.Name}}' $(docker ps -aq)
```
* To update / change one of those listed:
```bash
docker update --restart=unless-stopped YOUR_CONTAINER_NAME
```
* Now that we know how to start and stop Docker containers, lets do some more exploring.

## Remove a Docker container
* Sometimes you might need to re-create an existing Docker container.
* Remove the selected Docker container e.g. **inethi-splash**.
```bash
docker rm -f inethi-splash
```
* You can now use the iNethi installer again to re-create the selected container.

## Who is active?
* To see which docker containers are running:
```bash
docker ps
CONTAINER ID   IMAGE                              COMMAND                  CREATED        STATUS                 PORTS                                      NAMES
6b76dacabbfc   nginx:alpine                       "/docker-entrypoint.…"   46 hours ago   Up 6 hours                                                        open5gs-nms-nginx
3fd7ec07e6fd   grafana/grafana-oss:latest         "/run.sh"                46 hours ago   Up 6 hours                                                        open5gs-grafana
eb574385e9fc   drumsergio/genieacs:latest         "/usr/local/bin/entr…"   46 hours ago   Up 6 hours                                                        genieacs
9f3f1c99e8c5   open5gs-nms-frontend               "docker-entrypoint.s…"   46 hours ago   Up 6 hours (healthy)                                              open5gs-nms-frontend
ba0073057268   prom/prometheus:latest             "/bin/prometheus --c…"   46 hours ago   Up 6 hours                                                        open5gs-prometheus
204e27f0435f   open5gs-nms-backend                "docker-entrypoint.s…"   46 hours ago   Up 6 hours (healthy)                                              open5gs-nms-backend
90d76b2d9cc2   dirkvanderwalt/radiusdesk:latest   "/bin/sh -c '/usr/bi…"   47 hours ago   Up 6 hours             80/tcp, 0.0.0.0:1812-1813->1812-1813/udp   radiusdesk
55be32a7c6d0   bitnami/mariadb:latest             "/opt/bitnami/script…"   47 hours ago   Up 6 hours (healthy)   3306/tcp                                   rdmariadb
ef0eb2b30f84   influxdb:1.8.0                     "/entrypoint.sh infl…"   47 hours ago   Up 6 hours             8086/tcp                                   inethi-influxdb
e764c1bef0d8   prom/prometheus:latest             "/bin/prometheus --c…"   47 hours ago   Up 6 hours             9090/tcp                                   inethi-prometheus
c7e79786ed73   grafana/grafana:latest             "/run.sh"                47 hours ago   Up 6 hours             3000/tcp                                   inethi-grafana
12a6264599e5   traefik:latest                     "/entrypoint.sh trae…"   2 days ago     Up 6 hours             0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   inethi-traefikssl
```
* The most important Docker container is the **inethi-traefikssl** container.
* It listens on port 80 and 443 in the Docker host for incoming requests. (```0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp```)
* It serves as a central point of contact which will then route the traffic to other containers based on the FQDN that was requested.
* When I request **radiusdesk.inethilocal.net** for instance, the **inethi-traefikssl** container will be routing the traffic to the **radiusdesk** container.

## Docker networks
* We mentioned the **inethi-traefikssl** container and the ports it listens on.
* We will cover the container's network setup in more detail on its own dedicated page.
* However the diagram below shows a high level overview of the Docker bridge network called **inethi-bridge-traefik**
```mermaid
flowchart TB
    Client["🌐 Internet / LAN Client<br/>http://host  •  https://host"]

    subgraph Host["Host Machine"]
        direction TB
        HostPort["Host Network<br/>0.0.0.0:80 → :80<br/>0.0.0.0:443 → :443"]

        subgraph Bridge["docker bridge inethi-bridge-traefik (172.17.0.0/16)"]
            Traefik["📦 inethi-traefikssl<br/>172.17.0.2<br/>listens on :80 and :443"]
        end
    end

    Client -->|":80 / :443"| HostPort
    HostPort -->|"iptables NAT"| Traefik

```

## Shell access
* If you like the Linux shell then you will feel at home inside a Docker container.
* You can shell into the inethi-traefikssl container with the following command:
```bash
docker exec -it inethi-traefikssl sh
```
* Sometimes you might need **root** access to the Docker container:
```bash
docker exec -u root -it inethi-traefikssl sh
```
## Log output
* Again if you like the fact that you can check log files to confirm everything works well then Docker containers got you covered.
* You can run the following command to check the log output of the inethi-traefikssl container:
```bash
docker logs inethi-traefikssl --tail 20 -f
```