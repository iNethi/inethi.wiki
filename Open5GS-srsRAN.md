# Open5GS and srsRAN
## Introduction
* In order to configure Open5GS-NAS and RADIUSdesk we need a working Open5GS setup.
* For this we can use the iNethi installer and install the following items:
   * Open5GS (Open5GS-NAS automatically included)
   * Open5GS-NMS
   * srsRAN 4G with ZMQ Virtual Radios
* Once these items have been installed there are a few small adjustments to make for us to do end to end testing.
* This will now be ``UE`` -> ``eNodeB`` -> ``Open5GS``.
* This page assumed you have already installed the listed items.

## Change Open5GS MCC and MNC
* When we install the Open5GS NMS software, it seeds the database with 10 test subscribers.
* These subscribers are using ```mcc = 001``` and ```mnc = 01```.
* The default config files of Open5GS however uses ```mcc = 999``` and ```mnc = 70```.
* We will change the default config of Open5GS to rather use ```mcc = 001``` and ```mnc = 01```.
* Changing it to ```mcc = 001``` and ```mnc = 01``` makes it easy when we want to generate our own SIM cards.

```bash
cd /etc/open5gs
sudo sed -i 's/mcc: 999/mcc: 001/g; s/mnc: 70/mnc: 01/g' amf.yaml mme.yaml nrf.yaml pcf.yaml pcrf.yaml smf.yaml
sudo systemctl restart open5gs-*
sudo systemctl status open5gs-mmed open5gs-smfd open5gs-pcrfd

```
* The following table gives more info comparing the two settings

| Feature | MCC 001 / MNC 01 | MCC 999 / MNC 70 |
|----------------| ------------- | ------------- |
| ITU Designation | Official Test Network PLMN | Official Internal / Private Network PLMN  |
| Primary Use Case | RF chamber testing, callboxes, protocol validation | Private LTE/5G enterprise networks and open-source labs |
| Phone & Modem Compatibility | High (almost all baseband chipsets allow test SIMs on 001/01) | Moderate (some commercial phones ignore or reject 999/xx without carrier config overrides) |

## Connect to Open5GS-NMS



