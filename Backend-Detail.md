# Keycloak, RADIUSdesk and Backend
## Introduction
* This page will cover the cluster iNethi components **Keycloak** and **RADIUSdesk** and **Backend**.
* The order of installation is important and will require you to install and have **Keycloak** and **RADIUSdesk** running before installing **Backend**.
* You will need to first set some items up in **RADIUSdesk** and will also need to get information from **Keycloak** that is required by **Backend**.
* This will all be covered in this page.
* We will be covering the three components in the same order in this document


## Keycloak
## Keycloak basics
* Keycloak is an open-source identity and access management tool.
* iNethi uses Keycloak as the central user and password store.
* Backend which is a Django app is integrated with Keycloak in such a way that the identity and access management is taken care of by Keycloak.
* There are a couple of items that is required to be set up in Keycloak first so that Backend Django app can communicate with Keycloak via the API.
* When you install Keycloak using the iNethi installer, those items are added for you by the Ansibile installer using the Kecloak API.
* We will however cover them here so you know about them and why they are present. 
 

