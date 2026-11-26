# Install Backend
## Introduction
* Backend is central to the iNethi platform.
* Backend is a Django app which provides an API and admin interface to manage various aspects of iNethi users.
* In most cases it will be running on a public iNethi server although it can also be installed on a local iNethi deployment.
* Backend has its own installer and is not one of the options in the iNethi installer.
* You are however required to complete the **Keycloak** install from the iNethi installer _before_ you can do the Backend install.
* The iNethi Mobile App is used as a customer facing GUI by the iNethi users to interact with Backend via its API.
* Using the iNethi Mobile App they can:
   * See their existing Internet balance.
   * Purchase extra Internet bundles using any of the supported payment methods.
   * Access available iNethi applications on the local iNethi network
* See the simplified schematic below.

<img  alt="Backend" src="https://github.com/user-attachments/assets/7fc0a467-a972-4b8e-a512-adcf36d4ca86" />


## Communicating with other systems

* From the schematic we can see that Backend have a couple of external systems it needs to communicate with.
* Backend has to be configured in such a way that it:
   * Knows where those systems are. (Some are on the Docker network, some are on the Internet)
   * Be supplied with credentials to interact with those systems.
* We provide those configuration information in one of two ways:
   * Environment variables inside the ```.env``` file ([M-Pesa environment](https://github.com/iNethi/inethi/wiki/Backend-M-Pesa#backend-variables)).
   * Recorded data inside database tables ([RADIUSdesk server details](https://github.com/iNethi/inethi/wiki/Backend-RADIUSdesk#add-radiusdesk-info-to-backend))
   * Or even a combination of both ([RADIUSdesk server details](https://github.com/iNethi/inethi/wiki/Backend-RADIUSdesk#add-radiusdesk-info-to-backend))

## Pre-Install checks
* Makes sure the server on which you want to install Backend on have the following running from the iNethi installer
   * Traefik
   * Keycloak
   * RADIUSdesk

## Get the Backend code
* Backend is in a git repository. 
* We will check it out and switch to the ```feature-mpesa-payment``` branch which has the latest code.

```bash
git clone https://github.com/iNethi/backend-public.git
cd backend-public
git checkout feature-mpesa-payment
```

* Next we will cover the .env file which is very important to configure correct for a working Backend install.

## The .env file
* Start with a copy of the .env.example 

```bash
# Remember since the .env file starts with a '.' it is hidden and only shows with 'ls -a'
ls -a
cp .env.example .env
la -a
```
* There are three sections which will need to be modified to fit your specific environment.
* The other sections can be modified later or the defaults will work just fine.
* The important sections are:
   * Allowed and trusted hosts
   * Keycloak settings
   * Traefik settings

* We will take our proof of concept install DNS of ```inethi-test.online``` as reference in the samples

### Allowed and trusted hosts
* Here is the allowed hosts section for our POC
* The FQDN of the server is ```backend.inethi-test.online``` which points to ```2.29.106.78```.
* There is also the internal hostname  of the Backend server (```inethi-backend-v1```) on the Docker network ```inethi-bridge-traefik```.

```bash
# Django Settings
# For ALLOWED_HOSTS, list your hosts separated by commas
ALLOWED_HOSTS=127.0.0.1,localhost,backend.inethi-test.online,inethi-backend-v1,2.29.106.78
# For CSRF_TRUSTED_ORIGINS, include the protocol and separate by commas
CSRF_TRUSTED_ORIGINS=https://10.0.2.2,https://example.com,https://backend.inethi-test.online
# For CORS_ALLOWED_ORIGINS, include the protocol and separate by commas
CORS_ALLOWED_ORIGINS="http://localhost:3000,http://127.0.0.1:3000,https://backend.inethi-test.online"

```

### Keycloak settings
* The central user store that Backend use is Keycloak
* There is a dedicated Wiki page on how to get the values for the ```.env``` file [here](https://github.com/iNethi/inethi/wiki/Backend-Detail)

```bash
# These are used
# Keycloak Realm
KEYCLOAK_REALM="inethi-services"
# Keycloak admin user
KEYCLOAK_ADMIN="inethi"
KEYCLOAK_ADMIN_PASSWORD="iNethi2026#"
# Keycloak client detail
KEYCLOAK_URL="http://inethi-keycloak:8080"
KEYCLOAK_BACKEND_CLIENT_ID="inethi-backend-client"
KEYCLOAK_CLIENT_SECRET="OlCYVxjS46IHK95X4lH5hRbMGUZ4they"

```

### Traefik settings
* The last important section is Traefik related specifically ```TRAEFIK_BACKEND_HOST```.
* This must be the FQDN to match your setup so Traefik can route the requests to Backend.

```bash
# ===============
# Traefik Configuration
TRAEFIK_BACKEND_HOST="backend.inethi-test.online"
TRAEFIK_ENTRYPOINTS="websecure"
TRAEFIK_CERTRESOLVER="letsencrypt"
TRAEFIK_NETWORK_BRIDGE="inethi-bridge-traefik"

```

## Install instructions
* After you adjusted the ```.env``` file to match your setup you can now do the installation of Backend.
* There is a ```setup.sh``` script which you should run to complete the Docker containers.
* Here are some handy feedback in the feedback on the completed install:

```bash
✓ All containers are running!

You can now access:
- Admin Interface: http://<your_domain>:8000/admin
- API Docs: http://<your_domain>:8000/api/v1/docs
- API Schema: http://<your_domain>:8000/api/v1/schema/

To view logs, use:
  docker compose -f docker-compose-prod.yml logs -f [service_name]
  Available services: app, db, redis, celery, celery_beat

To stop all services:
  docker compose -f docker-compose-prod.yml down

Useful commands:
  docker compose -f docker-compose-prod.yml logs app        # View Django logs
  docker compose -f docker-compose-prod.yml logs celery    # View Celery worker logs
  docker compose -f docker-compose-prod.yml restart app    # Restart Django service

Management commands:
  docker compose -f docker-compose-prod.yml exec app python manage.py create_superuser
  docker compose -f docker-compose-prod.yml exec app python manage.py shell


==================================
Setup Complete!
==================================

iNethi backend is now running successfully!
All services are up and database has been populated with initial data.

```
* This command should just be issued during the initial install.
* If there are changes and updates to the ```.env``` file you should use the following sequence:

> [!IMPORTANT]
> * After you made changes to the ```.env``` file, you need to build the docker container again
> * change to the directory where you checked out the Backend code
> * Issue the following commands
> ```bash
> docker compose -f docker-compose-prod.yml down
> docker compose -f docker-compose-prod.yml up
> ```