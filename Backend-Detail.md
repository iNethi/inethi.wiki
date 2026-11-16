# Keycloak and Backend
## Introduction
* This page will cover the Keycloak and Backend components.
* The order of installation is important and will require you to install and run Keycloak before Backend.
* You will first need to get information from Keycloak that is used by Backend.
* After you got the information from Keycloak, you can configure and install Backend.
* We can do a basic test to establish that Backend and Keycloak is configured correctly.
* We will be covering these steps in this document.

## Keycloak
### Keycloak basics
* Keycloak is an open-source identity and access management tool.
* iNethi uses Keycloak as the central user and password store.
* The Backend Django app is integrated with Keycloak in such a way that the identity and access management is done by Keycloak.
* There are a couple of required items that has be set up in Keycloak first so that Backend Django app can communicate with Keycloak via the API.
* When you install Keycloak using the iNethi installer, those items are added for you by the Ansibile installer using the Keycloak API.
* We will however cover them here so you know about them and why they are present. 

### Keycloak Web UI
* This section assumes you already completed a Keycloak install using the iNethi installer.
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
* Although these steps should have already been taken care of by the Ansible installer we mention them here for completeness
* Backend will be interacting with Keycloak as one of two types of users.
  1. Through an **admin user** with special rights do to actions like adding, editing or deleting new users.
  1. As a registered iNethi user that logged in on Backend.
* These are all done using the Keycloak API
```JavaScript
Your Backend (localhost:8000)
|
|-- KEYCLOAK_OPENID (inethi-backend-client)
|   -> User sends token from frontend -> "Is this real? Who is it?"
|
|-- KEYCLOAK_CONNECTION (inethi user + inethi-backend-client)
    -> Backend needs to create a new user -> "Log in as inethi, who has manage-users role, and create them"
```
* Log into the Keycloak GUI and do the following


1. Create a new realm called ```inethi-services```.
   1. Dropdown top left has a **Create Realm** button in the drop down options.
1. Ensure you are in this realm and then create a user with the following detail:
   1. username ```inethi``` 
   1. password ```iNethi2023#```
   1. email ```inethi@inethi.com```
   1. First name ```iNethi```
   1. Last name ```official```
   1. Ensure email verification is set to off
1. This will be the admin user used to manage other normal iNethi users. Take care to provide all the fields else the user can not fulfill the admin role.
1. Edit this newly created user and navigate to the **Role mapping** tab so we can give it admin rights.
   * ```realm-management``` create-client
   * ```realm-management``` manage-clients
   * ```realm-management``` view-clients
   * ```realm-management``` manage-users
1. Navigate to **Clients** and create a client with the following details:
   * Type: ```OpenID Connect```
   * Client ID: ```inethi-backend-client```
   * Name: ```inethi-backend-client```
   * Client authentication: ```on```
   * Authorization: ```on```
   * AUthentication flow: ```standard flow, direct access grants, service account roles```
   * Home URL: ```http://localhost:8000```
   * Valid redirect URIs: ```http://localhost:8000/*```
   * Valid post logout redirect URIs: ```+```
   * Web origins: ```+```
1. Navigate to **Credentials** on the client and copy the **Client Secret** somewhere where you can reach it. You will need it when you install Backend as the KEYCLOAK_CLIENT_SECRET varialbe in the .env file.

### Variables used by Backend install script
* The Backend install script source an ```.env``` file which has some Keycloak specific variables defined.
```bash
# Keycloak config
# Don't think these are used ....
KEYCLOAK_MASTER_ADMIN="admin"
KEYCLOAK_MASTER_ADMIN_PASSWORD="CHANGE_ME_CONF_MASTER_PASSWORD"
KEYCLOAK_FRONTEND_CLIENT_ID="inethi-frontend-client"
# These are used
# Keycloak Realm
KEYCLOAK_REALM="inethi-services"
# Keycloak admin user
KEYCLOAK_ADMIN="inethi"
KEYCLOAK_ADMIN_PASSWORD="iNethi2023#"
# Keycloak client detail
KEYCLOAK_URL="http://inethi-keycloak:8080"
KEYCLOAK_BACKEND_CLIENT_ID="inethi-backend-client"
KEYCLOAK_CLIENT_SECRET="REPLACE_WITH_YOUR_SECRET"
```
