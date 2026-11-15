# Keycloak, RADIUSdesk and Backend
## Introduction
* This page will cover the cluster iNethi components **Keycloak**, **RADIUSdesk** and **Backend**.
* The order of installation is important and will require you to install and have **Keycloak** and **RADIUSdesk** running before installing **Backend**.
* You will need to first set some items up in **RADIUSdesk** and will also need to get information from **Keycloak** that is required by **Backend**.
* This will all be covered in this page.
* We will be covering the three components in the same order in this document


## Keycloak
### Keycloak basics
* Keycloak is an open-source identity and access management tool.
* iNethi uses Keycloak as the central user and password store.
* Backend which is a Django app is integrated with Keycloak in such a way that the identity and access management is taken care of by Keycloak.
* There are a couple of items that is required to be set up in Keycloak first so that Backend Django app can communicate with Keycloak via the API.
* When you install Keycloak using the iNethi installer, those items are added for you by the Ansibile installer using the Kecloak API.
* We will however cover them here so you know about them and why they are present. 

### Keycloak Web UI

* You should be able to reach the Keycloak service under https://keycloak.inethilocal.net or using the FQDN on the public iNethi install.
* The admin username and password is set up during install and is taken form the ```default_passwords.json``` file.
* The username is ```admin``` and the password is the value of:
```JSON
 "vault_conf_master_password": "CHANGE_ME_CONF_MASTER_PASSWORD",
```
* This snippet shows the default value.

### Keycloak Docker containers

* In the event where you can't reach the Keycloak Web UI, you can use the following commands issued from the shell of the machine hosting the Keycloak containers.

```bash

#---- Keycloak ---

#shell into the container:
docker exec -u root -it inethi-keycloak sh

# Check the logs:
docker logs inethi-keycloak --tail 20 -f

# Restart the container
docker restart inethi-keycloak

#---- Keycloak Postgress DB ---

#shell into the container:
docker exec -u root -it inethi-keycloak-postgres sh

# Check the logs:
docker logs inethi-keycloak-postgres --tail 20 -f

# Restart the container
docker restart  inethi-keycloak-postgres

```

### Prepare Keycloak manually for Backend

### Variables used by Backend install script
 

