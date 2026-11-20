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
* The default username and password for Open5GS-NMS is ```admin``` and ```nms_first_run_password: "testing123"```.
* This was covered in the discussion of the config files of the iNethi installer (```inethi/ansible/group_vars/all.yml```)
* You can reach the NMS at the following URL https://nms.inethilocal.net (remember to have the hosts file configured to resolve this FQDN)

## Connect eNodeB to Open5GS

* Log in and navigate to the ```RAN Network``` option on the left.
* See screenshot below indicating that there are no active eNodeBs connected.

<img width="1916" height="514" alt="4g_before" src="https://github.com/user-attachments/assets/697b7a7c-98be-48bd-9a4e-6a5420133c7d" />

* Next we open a terminal and start the eNodeB from srsRAN.
* The iNethi installer includes some pre-configured config files and helper scripts under ```/opt/srsran_4g/samples/```.
* We will work with them in this discussion.

### Start the eNodeB

```bash
cd /opt/srsran_4g/samples/
srsenb ./enb.conf 
Active RF plugins: libsrsran_rf_zmq.so
Inactive RF plugins: 
---  Software Radio Systems LTE eNodeB  ---

Reading configuration file ./enb.conf...
Couldn't open sib.conf, trying /home/system/.config/srsran/sib.conf
Couldn't open rb.conf, trying /home/system/.config/srsran/rb.conf
Failed to `mlockall`: {}
Built in Release mode using commit eea87b1d8 on branch HEAD.

Warning: Failed to create thread with real-time priority. Creating it with normal priority: Operation not permitted
Opening 1 channels in RF device=zmq with args="fail_on_disconnect=true,tx_port=tcp://*:2000,rx_port=tcp://localhost:2001,id=enb,base_srate=23.04e6"
Supported RF device list: zmq file
CHx base_srate=23.04e6"
CHx id=enb
Current sample rate is 1.92 MHz with a base rate of 23.04 MHz (x12 decimation)
CH0 rx_port=tcp://localhost:2001
CH0 tx_port=tcp://*:2000
CH0 fail_on_disconnect=true
Warning: Failed to create thread with real-time priority. Creating it with normal priority: Operation not permitted
Warning: Failed to create thread with real-time priority. Creating it with normal priority: Operation not permitted
Warning: Failed to create thread with real-time priority. Creating it with normal priority: Operation not permitted
Warning: Failed to create thread with real-time priority. Creating it with normal priority: Operation not permitted
Current sample rate is 5.76 MHz with a base rate of 23.04 MHz (x4 decimation)
Current sample rate is 5.76 MHz with a base rate of 23.04 MHz (x4 decimation)

==== eNodeB started ====
Type <t> to view trace
Setting frequency: DL=2680.0 Mhz, UL=2560.0 MHz for cc_idx=0 nof_prb=25

```
* Now refresh the screen on the NMS to confirm also on the Open5GS side that it made contact.
* See screenshot below:

<img width="1917" height="554" alt="4g_after" src="https://github.com/user-attachments/assets/f8b862aa-f9fc-47b3-8c3a-357d28398291" />

* We now have the Open5GS Core and the srsRAN eNodeB connected and up and running.

## Connect UE to eNodeB

* Next we need to pick one of the predefined subscribers and use their information in the ```ue.conf``` file so the ```srsue``` program can use it to work via the eNodeB to contact the Open5GS Core.
* We will choose one with a fixed IP since that will be a requirement for our RADIUS integration (Open5GS-NAS).
* See screenshot below

<img width="1381" height="768" alt="subscriber" src="https://github.com/user-attachments/assets/3c772d2c-4e60-4607-bddb-e9564a6dc4d9" />

* We then use that information and edit the ```/opt/srsran_4g/samples/ue.conf``` file.
* Change this to match one of the subscribers on your deployment.

```INI
[rf]
tx_gain = 80
rx_gain = 40
device_name = zmq
device_args = tx_port=tcp://*:2001,rx_port=tcp://localhost:2000,id=ue,base_srate=23.04e6

[rat.eutra]
dl_earfcn = 3350
nof_carriers = 1


[usim]
mode = soft
algo = milenage
imsi = 001010000000002
k    = 7C5FA3F23483E17704D5E2F18175D81E
opc  = 78B49A111AEC4EB48C3C4BDCF915A17A

[nas]
apn = internet
apn_protocol = ipv4

[gw]
ip_devname = tun_srsue
ip_netmask = 255.255.255.0
netns = ue1

[log]
all_level = info
filename = /tmp/ue.log

```
* To get a working UE setup, we will make use of some of the helper scripts under ```/opt/srsran_4g/samples```.

```bash
cd /opt/srsran_4g/samples/

#make the script executable
sudo chmod 755 *.sh

#make sure the Ope5GS tunnel, ```ogstun``` NAT out to the Internet
sudo ./enable_nat

#Add network namespace ue1
sudo ./pre_ue.sh

# start the UE (You need to be root)
sudo srsue ./ue.conf

# Here is the output 
# ---------------------------
udo srsue ./ue.conf
Active RF plugins: libsrsran_rf_zmq.so
Inactive RF plugins: 
Reading configuration file ./ue.conf...
srsLog error - Unable to create log file "/tmp/ue.log": Permission denied

Built in Release mode using commit eea87b1d8 on branch HEAD.

Opening 1 channels in RF device=zmq with args=tx_port=tcp://*:2001,rx_port=tcp://localhost:2000,id=ue,base_srate=23.04e6
Supported RF device list: zmq file
CHx base_srate=23.04e6
CHx id=ue
Current sample rate is 1.92 MHz with a base rate of 23.04 MHz (x12 decimation)
CH0 rx_port=tcp://localhost:2000
CH0 tx_port=tcp://*:2001
Invalid length for IMEI: 0 should be 15
Waiting PHY to initialize ... done!
Attaching UE...
Current sample rate is 1.92 MHz with a base rate of 23.04 MHz (x12 decimation)
Current sample rate is 1.92 MHz with a base rate of 23.04 MHz (x12 decimation)
.
Found Cell:  Mode=FDD, PCI=1, PRB=25, Ports=1, CP=Normal, CFO=-0.2 KHz
Current sample rate is 5.76 MHz with a base rate of 23.04 MHz (x4 decimation)
Current sample rate is 5.76 MHz with a base rate of 23.04 MHz (x4 decimation)
Found PLMN:  Id=00101, TAC=1
Random Access Transmission: seq=40, tti=341, ra-rnti=0x2
RRC Connected
Random Access Complete.     c-rnti=0x46, ta=0
Network attach successful. IP: 10.45.0.2
 nTp) ((t) 20/11/2026 13:4:2 TZ:128

```
* Since the UE process is now on the foreground we will open another terminal and complete the post UE connection setup.
* This will set up the DNS and default route up inside the ```ue1``` network namespace.

```bash
cd /opt/srsran_4g/samples
#Add DNS and Default Route
sudo ./post_ue.sh 
```

* If you have a Chrome browser (and desktop) installed on the machine running the ```srsue```, you can start up a Chrome browser going through the ```ue1``` network namespace.

```bash
sudo ./start_chrome.sh
``` 

* You can confirm the connection is active on the NMS. See screenshot below

<img width="1676" height="321" alt="connected" src="https://github.com/user-attachments/assets/69d2d7a0-b80e-4139-803c-128eead1346c" />

## Some Gotchas

> [!CAUTION]
> * The ```srsenb``` program does not like it if you terminate (Ctrl+c) and start the ```srsue``` program again.
> * It will look like it is connected but the IP Address will not be assigned, resulting in a broken setup.
> * If you terminate the ```srsue``` program you **also** have to terminate and restart ```srsenb``` before you can start ```srsue``` again.

* Now that we have a working end-to-end ```UE``` -> ```eNobeB``` -> ```Open5GS Core``` -> ```Internet``` setup, we can move on to Open5GS-NAS and RADIUSdesk 