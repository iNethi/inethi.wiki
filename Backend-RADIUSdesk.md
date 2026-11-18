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

### Jotted down info for JSON file

| **Item**  | **id** |
| ------------- | ------------- |
| Cloud  Open5GS | 26  |
| Realm Open5GS  | 21  |
| Profile DATA-1M-UP-5M-DOWN  | 55  |
| Profile DATA-5M-UP-25M-DOWN  | 56  |
| Profile DATA-10M-UP-50M-DOWN  | 57  |

## Add RADIUSdesk info to Backend

> [!IMPORTANT]
> This might change in future
* The  ```inethi-backend-v1``` container mounts the directory where it was installed from as a read/write folder.
* To discover where that directory is, issue the following command:
```bash
docker inspect inethi-backend-v1 --format '{{json .Mounts}}' | jq
# This is the reply on our server
[
  {
    "Type": "bind",
    "Source": "/home/system/internal-01/backend-internal/inethi",
    "Destination": "/inethi",
    "Mode": "rw",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```
* Backend contains a few helper scripts that can be used to populate the database tables from a JSON file.
* We need to know the folder where to copy our JSON file to in order to be used by the helper script.
* There is a ```sample_radiusdesk_config.json``` file which we used as reference together with the information we collected when we configured RADIUSdesk for our own system's JSON file.
* See example below and take note that we specify the ```radius_desk_id``` field each time for the Cloud, Realm and Profiles each time.
* This was the values we jotted down from RADIUSdesk.
```JSON
[
  {
    "name": "RADIUSdesk Open5GS Instance",
    "base_url": "https://radiusdesk.inethi-test.online",
    "username": "root",
    "password": "admin",
    "accepts_crypto": true,
    "administrators": [],
    "clouds": [
      {
        "name": "Open5GS",
        "radius_desk_id": 26,
        "realms": [
          {
            "name": "Open5GS",
            "radius_desk_id": 21,
            "profiles": [
              {
                "name": "DATA-1M-UP-5M-DOWN",
                "radius_desk_id": 55,
                "data_limit_enabled": true,
                "data_limit_gb": 5.0,
                "data_limit_reset": "never",
                "speed_limit_enabled": true,
                "speed_limit_mbs": 5.0,
                "limit_session_enabled": false,
                "session_limit": 0,
                "cost": 0.0
              },
              {
                "name": "DATA-5M-UP-25M-DOWN",
                "radius_desk_id": 56,
                "data_limit_enabled": true,
                "data_limit_gb": 5.0,
                "data_limit_reset": "never",
                "speed_limit_enabled": true,
                "speed_limit_mbs": 5.0,
                "limit_session_enabled": false,
                "session_limit": 0,
                "cost": 0.0
              },
              {
                "name": "DATA-10M-UP-50M-DOWN",
                "radius_desk_id": 57,
                "data_limit_enabled": true,
                "data_limit_gb": 5.0,
                "data_limit_reset": "never",
                "speed_limit_enabled": true,
                "speed_limit_mbs": 5.0,
                "limit_session_enabled": false,
                "session_limit": 0,
                "cost": 0.0
              }              
            ]
          }
        ]
      }
    ]
  }
]
```
* We called our file ```radiusdesk_config.json``` and copied it to the ```/home/system/internal-01/backend-internal/inethi``` folder.
* Then we shell into the Docker container and run our helper script:

```
 docker exec -it inethi-backend-v1 sh
/inethi $ python manage.py create_radiusdesk_from_json radiusdesk_config.json 
Created RADIUSdesk instance: RADIUSdesk Open5GS Instance
Created cloud: Open5GS
Created realm: Open5GS
Created profile: DATA-1M-UP-5M-DOWN
Created profile: DATA-5M-UP-25M-DOWN
Created profile: DATA-10M-UP-50M-DOWN

==================================================
SUMMARY
==================================================

Created/Found 6 objects:
  Profile: DATA-1M-UP-5M-DOWN (created)
  Profile: DATA-5M-UP-25M-DOWN (created)
  Profile: DATA-10M-UP-50M-DOWN (created)
  Realm: Open5GS (created)
  Cloud: Open5GS (created)
  Instance: RADIUSdesk Open5GS Instance (created)

All RADIUSdesk objects created successfully!
```
## Auto-add RADIUSdesk users
* Backend has a section in the ```.env``` file where you can define certain presets for RADIUSdesk.
* See snippet below:

```bash
# ======================================================================================
#  RADIUSdesk and Open5GS related
# ======================================================================================

# Django RADIUSdesk instance, realm and profile names for adding user (using the mobile app)

RD_SERVER_NAME='RADIUSdesk Open5GS Instance'
RD_REALM_NAME='Open5GS'
RD_PROFILE_NAME='DATA-1M-UP-5M-DOWN'

#Initial Top-Up - First top-up when a RADIUSdesk pre-paid user is added.
# This is required / without the initial top-up there will be no data limit
RD_TOP_UP_AMOUNT=1
RD_TOP_UP_UNIT='gb'
RD_TOP_UP_COMMENT='Complementary Bundle: 1GB'

#Address range used by Open5GS Tunnel
RD_OP5GN_IP_PREFIX='10.45.'

#RADIUSdesk username prefix
RD_USERNAME_PREFIX='OPN5G_'
```
* These are values that you can define and **have to match existing items** in Backend.
* We used those items just added with the JSON file as an example.
* These presets are used when:
   * A user registers using the iNethi mobile app and provides the last 4 digits of their IMSI number.
   * A user wants to add / associate more IMSI numbers to their iNethi account, again using the iNethi mobile app.
* We will simulate it here using the Backend API interface.


> [!IMPORTANT]
> * After you made changes to the ```.env``` file, you need to build the docker container again
> * change to the directory where you checked out the Backend code
> * Issue the following commands
> ```bash
> docker compose -f docker-compose-prod.yml down
> docker compose -f docker-compose-prod.yml up
> ```

### Simulating user registration
* We will simulate a user registration while looking at the Backend docker's feedback to see if it automatically added the associated RADIUSdesk user.
* We go to the Backend API Interface to create a user: https://backend.inethilocal.net/api/v1/user/create/
* We will use the following JSON
```JSON
{
    "email": "dirkvanderwalt2@gmail.com",
    "username": "dirkvanderwalt2",
    "first_name": "Dirk",
    "last_name": "van der Walt",
    "phone_number": "0725967777",
    "radiusdesk_username": "",
    "radiusdesk_password": "",
    "imsi": "",
    "product_id_data": "",
    "product_id_cents": "",
    "password": "testing123",
    "imsi_four": "0045",
    "carrier_name": "",
    "network_type": "",
    "mobile_network_code": "",
    "mobile_country_code": "",
    "ip_address": ""
}
```
* The one focus / extra item is ```imsi_four```. 
* This will trigger the automatic addition of a user in RADIUSdesk.
* We use the following conventions so our system works well with the Open5GS-NAS:
   * The RADIUSdesk user's username will start with a common prefix defined in the ```.env``` file followed with the last four digits of the IMSI number.
   * The RADIUSdesk user will have an IP field recorded which will be used in Open5GS-MAS. 
   * The IP Address is derived from the IMSI last four digits.
   * It will also get an initial complementary data top-up and the amount is from the ```.env``` file.

<img width="1305" height="414" alt="auto-user" src="https://github.com/user-attachments/assets/ea84646c-360d-4864-acf1-38c8fd5ee0bf" />
<img width="737" height="561" alt="data" src="https://github.com/user-attachments/assets/1d921c60-5eda-42f9-b87d-7b5a424e4a36" />

## In closing
* This brings us to the end of Backend and RADIUSdesk setup.
* Next will be to configure RADIUSdesk and Open5GS-NAS to work together.

