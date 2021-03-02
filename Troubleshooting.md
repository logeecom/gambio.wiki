- [General guidelines](#general-guidelines)
- [Logs](#logs)
    - [Log files grow too fast](#log-files-grow-too-fast)
- [Payment Methods](#payment-Methods)
    - [Method does not exist in Gambio](#method-does-not-exist-in-gambio)
- [Payment Methods](#payment-Methods)
    - [Method does not exist in Gambio](#method-does-not-exist-in-gambio)

## General guidelines

Whenever you are experiencing some difficulties or troubles with the installation and/or configuration of the Mollie Payment module for Gambio you can check the following points to make sure the configuration is right.

 1. **Perform an API Check**
 Use the `Verify token` button to check if the API Key is valid. You can find the `Verify token` button in the configuration `General` section located in `Modules` » `Modules-Center` » `Mollie`.
 2. **Check if you enabled the payment methods in the Gambio `Modules` » `Payment System` configuration**
 3. **Check if you enabled the payment methods in your [Mollie Dashboard](https://www.mollie.com/dashboard/)**
The payment methods are disabled by default in your account so you firstly need to activate the payment methods that you want to implement in your [Mollie Dashboard](https://www.mollie.com/dashboard/).
 4. **Check if the order amount min and/or max value is fulfilled**
 5. **Check if there is any information in the Notifications section `Modules` » `Modules-Center` » `Mollie` » `Notifications`**
 6. **Check if there is any information in the logfile `Toolbox` » `Show logs`**

## Logs

### Log files grow too fast
The Mollie plugin got a makeover recently when it comes to logging.
This means that both, the quality and quantity of log entries did increase.
Better logs mean easier and faster support - which might even help you directly before contacting the support.

If your log files take too much disk space in a short amount of time, then it means that you probably have lots of orders.
In that case, please increase the "Log Level" in the plugin configuration to INFO or above (WARNING, ERROR).
This will skip all DEBUG entries which are usually multiple entries for every order.

If you still face the same issue, then you might want to even increase to WARNING and skip the INFO messages.


## Payment Methods

### Method does not exist in Gambio

If one or all payment methods do not exist in Gambio, please verify the following:

* Is your payment method unlocked and enabled in the Mollie Dashboard?
* Try to set either the LIVE API Key + Test Mode ON, or the TEST API Key + Test Mode OFF in the plugin configuration and reinstall the plugin. This should automatically fetch available payment methods from your Mollie account and create them in Gambio.

## Maintenance mode

Lots of shops use a separate maintenance page and mode if anything is being changed or modified. This is usually no problem, but still, you might want to consider webhook notification handling in combination with a maintenance mode.

If your shop is in maintenance mode, then no page or data is coming through. In most cases it's all "blocked" and only the maintenance page is visible.

This does also mean, that Mollie cannot send you notifications about payment updates.

Normally Mollie would retry it, but if your HTTP Status code of your maintenance page is accidentally 200 (OK), then Mollie thinks you got the update and that you have processed it.

Thus it won't be sent again and you will miss payment updates that have been sent while your shop is in maintenance mode!

The best option would be, to have a system for your online shop, that is always ready to receive notifications. If that's not possible, we recommend one of these 2 options:

1. Try to whitelist the webhook notification URL, so that updates still get through. Please note - this will only work if the shop isn't broken while updating it. It might work in most cases, but if you want to be 100% sure, please go with option #2.
2. Make sure your maintenance page does NOT use HTTP Status Code 200 OK. Please use something else that indicates a temporary problem with your service. Status 503 (Service Unavailable) would be a good fit for Mollie as well as for Google to indicate that you are currently working on the site.

