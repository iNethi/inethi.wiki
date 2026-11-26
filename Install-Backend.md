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

### Keycloak settings

### Traefik settings

## Install instructions