- [Credit Card](#credit-card)
- [Mollie Components](#mollie-components)
- [Single Click Payment](#single-click-payment)

The credit card is probably one of the easiest and most commonly used payment methods.
Using this payment method doesn't require a lot of configuration.

Still, it's possible to use it in 2 different ways.

### Credit Card

If you do not have enabled the "Mollie Components", Mollie will automatically redirect the customer to the external Mollie payment page, where that customer will enter the credit card data.

The shop does not know anything about the data.

Use this as a simple plug-and-play solution to provide credit card payments.

### Mollie Components

If you don't want to redirect your customer to an external page to enter the credit card data, you can also show that option directly in your shop.

Enable the "Mollie Components" in the credit card payment method configuration and clear shop caches.

Now the payment selection page during the checkout process will show a form to enter data when a credit card is selected.

![image](https://user-images.githubusercontent.com/20204230/109663157-168dac80-7b6c-11eb-9540-4d7f67b41b65.png)

Validation will happen immediately when the customer tries to submit the credit card payment method.

* If everything succeeds, the Mollie plugin will automatically use the entered credit card when the customer places his order.
* If the data is somehow gone, missing, or invalid, the default payment page of Mollie will be shown, where he can add the credit card data one more time.

#### Single Click Payment

If you want to allow the customer to save their credit card information for future payments, then you should enable "Single Click Payment" in the credit card payment method configuration.
It is possible to set the credit card approval text and the description that will be displayed when the customer choose to use a saved credit card.

On the checkout page, if credit card payment method is selected, the customer can choose to save credit card information for future purchases or to use saved credit card information.

![image](https://user-images.githubusercontent.com/81744738/161990946-12460890-7e66-4e64-b442-e5ecc0a4fb44.png)

This option on the checkout page is only available if "Mollie components" are enabled and the customer has an account.