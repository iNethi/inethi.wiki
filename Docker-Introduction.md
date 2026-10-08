# Working with the Docker containers
* The docker containers can be seen as a lightweight Linux machine.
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
* It listens on port 80 and 443 for incoming requests
* It serves as a central point of contact which will then route the traffic to other containers based on the FQDN that was requested.
* When I request **radiusdesk.inethilocal.net** for instance, the **inethi-traefikssl** container will be routing the traffic to the **radiusdesk** container.

## Shell access
* If you like the Linux shell then you will feel at home inside a Docker container.
* You can shell into the inethi-traefikssl container with the following command:
```bash
docker exec -it inethi-traefikssl bash
```
* Sometimes you might need **root** access to the Docker container:
```bash
docker exec -u root -it inethi-traefikssl bash
```
## Log output
* Again if you like the fact that you can check log files to confirm everything works well then Docker containers got you covered.
* You can run the following command to check the log output of the inethi-traefikssl container:
```bash
docker logs inethi-traefikssl --tail 20 -f
```