# Configure Backend and RADIUSdesk
## Introduction
* Backend allows interaction with multiple RADIUSdesk servers.
* When a user registers on Backend there is the option to add / associate one or more RADIUSdesk users with the Backend user.
* Our aim is to have a working setup where a user:
   * Download the iNethi Mobile App
   * Register as a user on iNethi Backend
   * Add / associate RADIUSdesk users that will be used for Internet connectivity.
   * Purchase data top-ups for the RADIUSdesk users.
* For this to work smoothly there is an initial setup and configuration required.
* We will cover the procedure on this page.

### Mobile app, Backend and RADIUSdesk
* iNethi has a mobile app that allows a user to register on Backend.
* It also allows a user to add / associate RADIUSdesk users using the mobile app.
* After such an association, the app also allows for the user to top-up the RADIUSdesk user's data using an online payment system.
* These items will be covered during the final part of the discussion on this page.

## Basics of RADIUSdesk
* RADIUSdesk segment by Clouds.
* A RADIUSdesk system consists of one or more clouds.
* Inside a cloud we have the following items:
   * Realms
   * Profiles
   * Permanent Users
   * RADIUS Clients
* A Permanent User has to belong to a Realm and a Profile.
* RADIUSdesk has an API for third party systems to interact with it.
* Backend makes use of this API to interact with RADIUSdesk

## RADIUSdesk for Open5GS-NAS
* We have to do some initial configuration on RADIUSdesk to work with Open5GS-NAS.
* Use this as a reference for your own setup.
* We will do the following:
   * Create the ```Open5GS``` Cloud using the Wizard.
   * Create three Profiles with different bandwidth limits that make use of Data Top-Ups. 
   * Jot down the **ids** of the Cloud, Realm and Profiles for us to use later when we populate Backend with JSON data.

## Cloud ##
* When you use the Wizard to create a Cloud, the name of the Cloud, Realm and Profiles are all derived from the name you provide.
* If you want to find the **id** of the Cloud, navigate to ``Other -> Clouds``.
* See screenshot below:
<img width="1410" height="664" alt="cloud_id" src="https://github.com/user-attachments/assets/6824bbce-8f63-4b03-9961-127f8252cf48" />

## Realm ##
* In our case the Wizard created the Open5GS Realm.
* We need to make one small tweak.
* Edit the Realm and **clear** the ```Add suffix when creating permanent users``` checkbox.
* If you want to discover the **id** of the Realm, there is hidden column on the grid that can be displayed.
* See screenshots below:
<img width="963" height="455" alt="realm_1" src="https://github.com/user-attachments/assets/9fea10e3-8148-485b-867b-efffcf93e3bd" />
<img width="1105" height="379" alt="realm_id" src="https://github.com/user-attachments/assets/86bee88c-4eaa-4a9b-add0-9903112c693e" />

## Profiles ##
* Creating the profiles is a bit more involved.
* Navigate to Profiles and click add.
* Create profiles with the following names.
   * DATA-1M-UP-5M-DOWN
   * DATA-5M-UP-25M-DOWN
   * DATA-10M-UP-50M-DOWN
* Take care to enable ```Top-Up``` data limit and enable speed limit.
* If you want to discover the **id** of the Profiles, there is hidden column on the grid that can be displayed.
* See the screenshots below.
<img width="1364" height="861" alt="profile" src="https://github.com/user-attachments/assets/5a3bd2da-e7ad-4494-b94c-58b7a4dde5b2" />
<img width="984" height="465" alt="profile_id" src="https://github.com/user-attachments/assets/0982cbd9-07a8-45c3-8d24-be81ea86f39b" />



## Add RADIUSdesk info to Backend 

## Backend can interact with RADIUSdesk 
