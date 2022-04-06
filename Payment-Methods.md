- [What Payment Methods are available?](#what-payment-methods-are-available)
- [Enable a Payment Method](#enable-a-payment-method)
- [Surcharge](#surcharge)

## What Payment Methods are available?
The plugin will create payment methods for all methods that are available (both enabled and disabled) in your Mollie account.

This means you need to assign the correct "API Key" and a "Test Mode" setting in the plugin before importing payment methods.

If a payment method is somehow not created, it might have to do with either invalid credentials or that
not all required payment methods are unlocked in Mollie.

## Enable a Payment Method

To enable the Mollie-specific payment method on Gambio checkout, please click on the Configure button of the specific payment method. You will be redirected to the payment methods page.

By clicking on the Mollie configuration button, you will be redirected back to the Mollie configuration page. Enabled or Disabled flag indicates the status of the payment method inside the Mollie dashboard. To install the payment method, please click on the Install button.

![image](https://user-images.githubusercontent.com/20204230/109661755-99156c80-7b6a-11eb-8f36-04c6f34f3e87.png)

Upon installation, configuration parameters will be shown.

![image](https://user-images.githubusercontent.com/20204230/109661914-c530ed80-7b6a-11eb-961d-74938d20372d.png)

Please, click on the Edit button if you want to change the payment configuration options.

![image](https://user-images.githubusercontent.com/20204230/109662056-edb8e780-7b6a-11eb-8b0c-da5cea1cb93f.png)

## Surcharge

To enable surcharge along with the Mollie payment methods, please go to Modules/Order Total on the Gambio admin page, and select the Mollie Payment surcharge.

Please, click on the Install button.

![image](https://user-images.githubusercontent.com/20204230/109662256-25c02a80-7b6b-11eb-874b-4309867d10fe.png)

Mollie Surcharge should be enabled, so the surcharge will be calculated and displayed to the customer.

![image](https://user-images.githubusercontent.com/20204230/109662392-4ab49d80-7b6b-11eb-8ed5-249b4637bc7b.png)

Mollie Payment surcharge configuration is available on the payment method configuration screen, where it is possible to choose type of surcharge and set surcharge configuration.

Available surcharge types:
 * No fee
 * Fixed fee (available fixed amount configuration)
 * Percentage (available percentage and limit configuration)
 * Fixed fee and percentage (available fixed amount, percentage and limit configuration)

![image](https://user-images.githubusercontent.com/81744738/161990154-b6d2c4f2-3874-4fe2-8a9b-7bbcf4f6a3d8.png)

If you choose surcharge where limit configuration is available, and leave it blank or set it as zero, the plugin will treat it as there is no surcharge applied to the payment method. It is mandatory to put the 'maximum surcharge' greater than 0 in order to charge customer payment surcharge.

The surcharge amount is displayed to the customer next to the payment method and in summary.

Klarna payment methods do not support surcharges.





