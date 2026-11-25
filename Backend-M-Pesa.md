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

<img width="360" height="800" alt="mobile-m-pesa" src="https://github.com/user-attachments/assets/70dd8293-bf1b-4675-ada3-b0d0dfa365cf" />

* This action resulted in the following ```Bundle Purchase``` item to be created on our system.
* Unfortunately the Daraja sandbox environment did not work as expected and although the callback did happen it was with failure code (```1032```).

```JSON
{
   "result_code": 1032, 
   "result_desc": "Request Cancelled by user.", 
   "ResponseCode": "0", 
   "CustomerMessage": "Success. Request accepted for processing", 
   "CheckoutRequestID": "ws_CO_251120261619406708374140", 
   "MerchantRequestID": "1cd1-46f5-af0b-8e330f1a2ac5200190", 
   "ResponseDescription": "Success. Request accepted for processing"
}
```  

* See screenshot below:
<img alt="failed" src="https://github.com/user-attachments/assets/e32df4bc-6126-45e7-9a74-f904555fb44c" />


### Simulating a success

> [!CAUTION]
> We will next be simulating a successful sandbox transaction to test the issue of a data bundle in RADIUSdesk.

* The following ```curl``` call simulates a success. Use the ```Payment reference``` that was recorded.
* This is unique per transaction and remember to use your own server's FQDN.

```bash

curl -X POST https://backend.inethi-test.online/api/v1/mpesa/callback/ \
  -H "Content-Type: application/json" \
  -d '{
    "Body": {
      "stkCallback": {
        "MerchantRequestID": "8653-4975-8760-51c441456f37478655",
        "CheckoutRequestID": "ws_CO_251120261619406708374140",
        "ResultCode": 0,
        "ResultDesc": "The service request is processed successfully.",
        "CallbackMetadata": {
          "Item": [
            {"Name": "Amount", "Value": 100},
            {"Name": "MpesaReceiptNumber", "Value": "SLK892JKL1"},
            {"Name": "Balance"},
            {"Name": "TransactionDate", "Value": 20261122172000},
            {"Name": "PhoneNumber", "Value": 254708374149}
          ]
        }
      }
    }
  }'


```
* You should get the following in reply:
```JSON
{"ResultCode":0,"ResultDesc":"Callback received successfully"}
```
* We can now also confirm on the RADIUSdesk that is linked with Backend if the data bundle was issued.

<img alt="10-GB-Topup" src="https://github.com/user-attachments/assets/a52f1a2f-a71a-4393-8572-dc7725e8ce1f" />

* Finally the iNethi Mobile App will also reflect this transaction:

<img width="360" height="800" alt="10-GB-Topup-mobile" src="https://github.com/user-attachments/assets/f86debd0-2c55-426f-a8a1-b36b97cd7acd" />

