If you want to start a refund from the Gambio Backend, the order needs to be placed using a Mollie payment method and it needs to be paid. Refund is possible from the Mollie payment information block on the order details page.

![mollie-order-block](https://user-images.githubusercontent.com/6854736/109139757-29634400-775c-11eb-806b-5c70480fa93e.png)

## Refunds with Orders API

When Orders API is used two tabs are available: Items and Amount. In the Items tab, the merchant can enter the qty to refund by listed items from Mollie (products, surcharge, shipping, etc.). 

![mollie-orders-api-refund](https://user-images.githubusercontent.com/6854736/109140055-80691900-775c-11eb-8613-ecc430802851.png)

## Refunds with Payments API

When Payments API is used only the Amount tab is available. In this tab, you can enter the refund amount and optionally the reason why the order is refunded. The refund amount is prepopulated with the maximum amount that can be refunded at the moment of opening the popup.

![mollie-payments-api-refund](https://user-images.githubusercontent.com/6854736/109140417-dccc3880-775c-11eb-9649-8cd1fcedfc2d.png)

Once the whole order is refunded, all inputs will be disabled and the Refund button will be removed (just the Close button will be displayed).