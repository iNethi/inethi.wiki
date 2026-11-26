# Keycloak and Backend
## Introduction
* This page will cover the Keycloak and Backend components.
* The order of installation is important and will require you to install and run Keycloak before Backend.
* You will first need to get information from Keycloak that is used by Backend.
* After you got the information from Keycloak, you can configure and install Backend.
* We can do a basic test to establish that Backend and Keycloak are configured correctly.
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
* One item needs a bit of more unpacking. This is ```KEYCLOAK_URL="http://inethi-keycloak:8080"```.
* We specify the **internal** hostname for the keycloak server. Use ```docker network inspect inethi-bridge-traefik``` to confirm the name.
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

## Backend
### Starting point
* We assume you installed Backend using the following instructions:
   * [Install instructions for Backend](https://github.com/iNethi/inethi/wiki/Install-Backend)

### API test
* We will do a simple API call to create a user on Backend
* If it is successful we should see:
   * A new user under the **Core** -> **User* items.
   * A new user added to the Keycloak realm users list.
* Open the following URLs. (Substitute the FQDN to match that of your server)
   * Backend API: https://backend.inethilocal.net/api/v1/user/create/
   * Alternative Backend API: https://backend.inethilocal.net/api/v1/docs/#/user/user_create_create
   * Admin interface of Backend: https://backend.inethilocal.net/admin/core/user/
   * Keycloak interface: https://keycloak.inethilocal.net/
* On the Backend API create a user by using the following JSON as refrence:
```JSON
{
    "email": "remove_me@gmail.com",
    "username": "remove_me",
    "first_name": "Remove",
    "last_name": "me",
    "phone_number": "0722345940",
    "radiusdesk_username": "",
    "radiusdesk_password": "",
    "imsi": "",
    "product_id_data": "",
    "product_id_cents": "",
    "password": "testing123",
    "imsi_four": "",
    "carrier_name": "",
    "network_type": "",
    "mobile_network_code": "",
    "mobile_country_code": "",
    "ip_address": ""
}
```
* Submit it and refresh the other screens to confirm the user was created.
#### API screenshot
<img alt="api_basic_created" src="https://github.com/user-attachments/assets/89bbd4a1-93ff-4524-8989-2d4410cd7bac" />

#### Admin screenshot
<img alt="admin_basic_created" src="https://github.com/user-attachments/assets/5ff40a55-5987-4ec9-88ef-d4c8f7e6135f" />

#### Keycloak screenshot

<img alt="keycloak_basic_created" src="https://github.com/user-attachments/assets/703ad064-bfa7-41b5-a42f-5bbb27e69033" />

### Remove the user
* If you decide to delete the user it is a two step process
   1. Use the Django admin interface and the delete the user.
   1. Use the Keycloak GUI and delete the user.

> [!IMPORTANT]
> * Keep the ```imsi_four``` and ```ip_address``` fields empty during this test.
> * We will cover them in a dedicated page where we will discuss Backend and RADIUSdesk integration.
 
* This brings us to the end of the configuration of Keycloak and Backend. 
* The next recommended step would be to configure Backend and RADIUSdesk.