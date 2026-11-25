# Backend and M-Pesa integration
## Introduction
* This page will cover the steps needed to implement M-Pesa mobile money payments in iNethi to purchase data bundles.
* We will make use of the **STK Push** function of M-Pesa.
* We will cover the following
   * Register on the Daraja Developer Portal and creating a sandbox app.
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