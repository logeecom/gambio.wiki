If you want to start a refund from the Gambio Backend, the order needs to be placed using a Mollie payment method and it needs to be paid. Refund is possible from the Mollie payment information block on the order details page.

![image](https://user-images.githubusercontent.com/20204230/109663893-e1ce2500-7b6c-11eb-8bc9-a84219485fb2.png)

## Refunds with Orders API

When Orders API is used two tabs are available: Items and Amount. In the Items tab, the merchant can enter the qty to refund by listed items from Mollie (products, surcharge, shipping, etc.). 

![mollie-orders-api-refund](https://user-images.githubusercontent.com/6854736/109140055-80691900-775c-11eb-8613-ecc430802851.png)

## Refunds with Payments API

When Payments API is used only the Amount tab is available. In this tab, you can enter the refund amount and optionally the reason why the order is refunded. The refund amount is prepopulated with the maximum amount that can be refunded at the moment of opening the popup.

![image](https://user-images.githubusercontent.com/20204230/109664006-02967a80-7b6d-11eb-8676-8dd9b218af70.png)

Once the whole order is refunded, all inputs will be disabled and the Refund button will be removed (just the Close button will be displayed).