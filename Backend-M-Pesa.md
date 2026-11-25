# Backend and M-Pesa integration
## Introduction
* This page will cover the steps needed to implement M-Pesa mobile money payments in iNethi to purchase data bundles.
* We will make use of the **STK Push** function of M-Pesa.
* We will cover the following
   * Register on the Daraja Developer Portal and creating a sandbox app.
   * Configure Backend variables to match the values of the sandbox app.
   * Adding data bundles on Backend by using the admin interface.
   * Testing a data purchase using the iNethi Mobile App.

## STK Push
STK Push (SIM Toolkit Push), officially called **M-Pesa Express**, is a payment prompt sent directly to a customer's mobile phone screen so they can authorize an M-Pesa payment simply by entering their PIN.

### How it works
1. **Customer initiates checkout:** The buyer enters their phone number on a website, app, or POS terminal and clicks pay. (iNethi-Phone-App in our case) 
1. **Merchant triggers the API:** Your server sends a payment request to Safaricom’s Daraja API with the customer's phone number, amount, and business shortcode. (iNethi-Phone-App -> Backend -> Safaricom’s Daraja API)
1. **Pop-up appears on phone:** Safaricom pushes an interactive prompt onto the customer's phone screen showing the merchant name and amount.
1. **Customer enters PIN:** The user enters their M-Pesa PIN to confirm—no need to navigate the M-Pesa menu or manually type Paybill/Till numbers.
1. **Callback confirmation:** Safaricom processes the payment and sends a JSON response (callback) to your server confirming whether the transaction succeeded or failed. (Safaricom -> Backend)

### Manditory requirement
* Since Safaricom issues a callback, it should be able to reach Backend through a public FQDN (inethilocal.net will NOT work)


## Daraja Developer Portal
* The first step to do M-Pesa integration is to register on the [Daraja Developer Portal](https://developer.safaricom.co.ke).
* Navigate to ```My Apps``` and click on ```Create Sandbox App```.
* Give the app a name and select ```Lipa Na M-Pesa Sandbox``` which is the **STK Push** type of app.

<img alt="safaricom-sandbox" src="https://github.com/user-attachments/assets/fe2bb509-5f58-4345-b766-d6017ef41f43" />

* This will provide you with the following items that you will use to configure Backend
   * Consumer Key
   * Consumer Secret
   * Passkey

* One last item that needs mention on the Daraja Developer Portal is ```Test Credentials```.
* It contains a Phone Number that is supposed to always accept any transaction you **STK Push** to it.
* Our own tests proof otherwise and we never managed to get a successful transaction using that phone number.
* On this page we will give you an alternative action to simulate a successful transaction.
* Below is a screenshot of the test phone number. 

<img alt="test_credentials" src="https://github.com/user-attachments/assets/bbd28422-705f-4beb-b3a8-ee8118cdeea0" />

## Backend variables
* Next we have to configure Backend to use the variables from our sandbox app along with a couple of other M-Pesa related ones.
* The Backend app has an ```.env``` file where we configure certain variables.
* Look for the following section and replace those values to match your setup:
```bash
# ======================================================================================
# M-Pesa Related
# ======================================================================================

MPESA_CONSUMER_KEY = "Daraja_Developer_Portal_App_MPESA_CONSUMER_KEY"
MPESA_CONSUMER_SECRET = "Daraja_Developer_Portal_App_MPESA_CONSUMER_SECRET"
MPESA_SHORTCODE = "174379"
MPESA_PASSKEY = "Daraja_Developer_Portal_App_MPESA_PASSKEY"
MPESA_CALLBACK_URL = "https://backend._YOUR_BACKEND_FQDN_/api/v1/mpesa/callback/"
MPESA_ENV = "sandbox"
```
* Appply those changes with the following procedure:

> [!IMPORTANT]
> * After you made changes to the ```.env``` file, you need to build the docker container again
> * change to the directory where you checked out the Backend code
> * Issue the following commands
> ```bash
> docker compose -f docker-compose-prod.yml down
> docker compose -f docker-compose-prod.yml up
> ```

## Data bundles for M-Pesa
* The Backend admin interface allows you to manage the Data bundles that an iNethi user can select when purchasing top-ups on the iNethi Phone App.
* Open the Backend Admin web-app (https://backend.inethi-test.online/admin/) - Substitute with your FQDN
* Navigate to ```RADIUSdesk``` and ```Internet Bundles```.
* Create various bundle sizes with the pricing you want.

<img alt="BackendBundle" src="https://github.com/user-attachments/assets/1708a78c-4a1c-4197-a6b9-f9af73584867" />

## Using M-Pesa from the iNethi Mobile App
* The latest code of the iNethi Mobile App includes M-Pesa support.
* You can test it out using the test phone number ```25470837149``` as a client. 

<img alt="mobile-m-pesa" src="https://github.com/user-attachments/assets/b4ba1112-4d5a-463e-9c97-6a6b1073c7ba" />
