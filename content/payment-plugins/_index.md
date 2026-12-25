---
title: Payment Plugins
weight: 60
---
CM Gift Card supports the following payment gateways. If you need another payment method, please contact us.

* Bank Transfer (Offline): customers place their orders, then send the money to the site owner offline.
* [PayPal](https://paypal.com).
* [Stripe](https://stripe.com/).
* [Authorize.Net](https://www.authorize.net/): customers pay by credit card. See [how to configure it](#authorizenet).

To enable and configure the payment plugins, go to the `Plugins` page and filter the list by the `cmgiftcard` type.

![](/images/payment_plugins_01.webp)

The PayPal, Stripe and Authorize.Net payment gateways require your credentials, so you need to configure these plugins and enter your credentials (such as an API key), along with the other options such as the currency and live or test mode.

If you use the Bank Transfer payment plugin, you can configure the message shown to customers after they place an order, and enable emails that notify customers and site administrators about their orders. You can design these emails on [the Email Templates page](/email-templates).

## Authorize.Net {#authorizenet}

This plugin takes credit card payments. Customers enter their card details on the secure payment page of Authorize.Net, then come back to your site. Your site never sees or stores the card details.

You need:

* An Authorize.Net account. To test without real money, you can create a free [sandbox account](https://developer.authorize.net/hello_world/sandbox.html).
* A site which uses HTTPS and can be reached from the internet.

If you do not see `CM Gift Card - Authorize.Net` on the `Plugins` page, install the ZIP file of the plugin first. Go to `System` > `Install` > `Extensions` and upload the file.

### Step 1: Get your keys

1. Log in to Authorize.Net. For a sandbox account, log in at [sandbox.authorize.net](https://sandbox.authorize.net/).
2. Go to `Account` > `Settings` > `Security Settings` > `General Security Settings` > `API Credentials and Keys`.
3. Copy the **API Login ID**. This is not the user name you log in with.
4. Create a new **Transaction Key** and copy it.
5. Create a new **Signature Key** and copy it.

Copy each key right after you create it, because you may not be able to see it again. Keep your keys secret.

If another site or system already uses the same account, do not select the option to disable the old key immediately. That would stop the payments of the other site.

### Step 2: Configure the plugin

Open the `CM Gift Card - Authorize.Net` plugin and fill in these options:

* **Payment Method Name**: The name customers see at checkout. If you leave it empty, customers see `Credit Card (Authorize.Net)`.
* **Environment**: Select `Sandbox` to test, or `Production` to take real payments. A sandbox account and a live account have different keys.
* **API Login ID**: Paste your API Login ID.
* **Transaction Key**: Paste your Transaction Key.
* **Currency**: Select the currency of your Authorize.Net account. It must also be the currency of your gift card prices. The plugin does not convert money.
* **Test Connection**: Click this button to check the options above. You do not have to save first, and no payment is taken.
* **Payment Description**: The text stored with the payment in Authorize.Net. Use `[order_number]` to insert the order number. If you leave it empty, the text is `Gift card order` and the order number.

Then set the status of the plugin to `Enabled` and save.

### Step 3: Add the webhook

A webhook is a message which Authorize.Net sends to your site after a payment. **Set it up before you take real payments.** Without it, an order is only confirmed when the customer clicks `Continue` on the receipt page. Customers who close the page do not receive their gift cards.

1. In the plugin, open the `Webhook` tab.
2. Paste your Signature Key into **Signature Key** and save. The plugin uses it to check that a message really comes from Authorize.Net.
3. Copy the **Endpoint URL**. It looks like this:

   ```
   https://www.example.com/plugins/cmgiftcard/authorizenet/callback/index.php
   ```

4. In Authorize.Net, go to `Account` > `Settings` > `Webhooks` and add an endpoint with this URL.
5. Select these events:
   * `net.authorize.payment.authcapture.created`
   * `net.authorize.payment.fraud.approved`
6. Set the status to `Active` and save.

If you use a security extension or a firewall, allow access to the file `/plugins/cmgiftcard/authorizenet/callback/index.php`.

### Step 4: Test a payment

1. Use the sandbox keys and set **Environment** to `Sandbox`.
2. Buy a gift card on your site. Pay with the card number `4111111111111111`, any expiry date in the future, and the card code `900`.
3. Close the receipt page. Do not click `Continue`.
4. Wait a few minutes, then open the order in the back-end. Its status should be `Paid`.

If the order is paid, the webhook works. To see what happens when a card is declined, buy again with the ZIP code `46282`. You can find more test cards in the [Authorize.Net testing guide](https://developer.authorize.net/hello_world/testing_guide.html).

### Step 5: Go live

1. Set **Environment** to `Production`.
2. Replace the API Login ID, the Transaction Key and the Signature Key with the keys of your live account.
3. Click **Test Connection**, then save.
4. Add the webhook again in your live account. The webhook of your sandbox account does not work for real payments.

### Troubleshooting

* **Test Connection says that payments cannot be looked up**: Enable the `Transaction Details API` in Authorize.Net, under `Account` > `Settings` > `Security Settings`.
* **Test Connection says that the account is in Test Mode**: Turn Test Mode off in Authorize.Net. Payments made in Test Mode cannot be confirmed. This is also true for a sandbox account.
* **Customers see "We could not start your card payment"**: Check your keys and your currency. Authorize.Net also refuses sites with a local address, such as `mysite.localhost`.
* **A payment was made but the order is not paid**: Check the webhook, its events and the Signature Key. If Authorize.Net holds the payment for review, the order is paid after you approve the payment.

To find out more, open the `Advanced` tab, set **Log Activity** to `Yes`, then make the payment again. The log file is named `plg_cmgiftcard_authorizenet.php`. It is in the log folder set in Joomla's `Global Configuration` > `System` > `Logging`. Turn this option off when the problem is solved, because the log contains customer details.
