# RADIUSdesk and Open5GS-NAS
## Introduction
* Open5GS-NAS is an add-on program used together with Open5GS to provide RADIUS based AAA.
* Open5GS-NAS provides the following functionality:
   * Redirect to captive portal on RADIUS Auth-Reject.
   * On RADIUS Auth-Accept the following can be specified
        * Bandwidth limit up and Bandwidth limit down
        * Total data usage limit
        * Total session time limit
   * RADIUS Accounting is supported.
   * COA / POD to allow disconnection form the RADIUS server.

## Prerequisites
* We assume you already have a direct connection between the Open5GS-NAS server and the RADIUSdesk server.
* We will need that for COA which are initiated from the RADIUSdesk server.
