# The inethilocal.net domain
* The inethi installer has a variable called **INETHI_LOCAL_DOMAIN** with its default value of **inethilocal.net**.
* This value and its implementation will be covered in this wiki page.

# Local server deployment

* When you deploy iNethi on a local server it will make use of the wildcard Lets Encrypt certificates for **inethilocal.net**.
* The certificates are served by the Traefik Docker container which listens on port 443 for incoming requests.
```bash
docker ps | grep 443
d9f38319e834   traefik:latest               "/entrypoint.sh trae…"   40 hours ago   Up 39 hours             0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   inethi-traefikssl

```
* For the **inethilocal.net** domain to have valid Lets Encrypt certificates it needs to be hosted on a public server. (54.88.150.74 at the time of this writing)
* This however causes a problem if you want to reach any of the local services since the DNS will resolve to the public IP Address.
* In order for a client machine to reach the local iNethi server you can add entries to the client machine's hosts file.
* This will take preference over the DNS resolved value, effectively overriding it.
* See the sample where the local iNethi server is running on 192.168.8.137.

```bash
127.0.0.1 localhost
127.0.1.1 Lenovo-IdeaPad-Y510P

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

192.168.8.137 traefik.inethilocal.net
192.168.8.137 radiusdesk.inethilocal.net
192.168.8.137 splash.inethilocal.net
192.168.8.137 open5gs.inethilocal.net
192.168.8.137 nms.inethilocal.net
192.168.8.137 keycloak.inethilocal.net
192.168.8.137 backend.inethilocal.net

```
* With this override the client machine will direct its traffic to the local iNethi server if we try for instance to go to https://radiusdesk.inethilocal.net. (IP 192.168.8.137)
* Treafik listening on port 443 will then determine that the request is for radiusdesk.inethilocal.net based on information inside the request header.
* It will then complete the SSL connection using the certificate for radiusdesk.inethilocal.net.
* The process is the same for any of the other FQDNs specified in the hosts file.

# Public server deployment
* If you deploy iNethi on a public server, you should specify your own domain which will replace the default inethilocal.net in the various environment and config files.

