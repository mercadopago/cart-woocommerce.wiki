Instant Payment Notifications (IPN) is a mechanism that enables your store to receive messages from Mercado Pago server about the status of a given payment. In this plugin, you don't need to worry about IPN configuration as it is already implemented and configured for you. There are only a few considerations to take in view:

### Testing Your IPN/Webhooks and Server Communication
Basic Checkout, Custom Checkout, and Tickets have their gateway settings page informing you about the used URL. It is only for informative and testing purposes. To test if your store is properly receiving IPN messages, you can do the following:

1. In your store administration, access *WooCommerce > Settings > Checkout* and then, in the listed gateway options, select the Mercado Pago gateway that you want to test (Basic Checkout, Custom Checkout, or Tickets);

2. Take note of the informed URL in *Instant Payment Notification (IPN) URL* field and access the IPN/Webhook environment for you country, given the selected gateway.<br>For Basic Checkout and Subscriptions you should get your environment here: [Argentina](https://www.mercadopago.com.ar/ipn-notifications), [Brazil](https://www.mercadopago.com.br/ipn-notifications), [Chile](https://www.mercadopago.com.cl/ipn-notifications), [Colombia](https://www.mercadopago.com.co/ipn-notifications), [Mexico](https://www.mercadopago.com.mx/ipn-notifications), [Peru](https://www.mercadopago.com.pe/ipn-notifications), [Uruguay](https://www.mercadopago.com.ur/ipn-notifications), or [Venezuela](https://www.mercadopago.com.ve/ipn-notifications).<br>For Credit Cards or Ticket, you should get your environment here: [Argentina](https://www.mercadopago.com/mla/account/webhooks), [Brazil](https://www.mercadopago.com/mlb/account/webhooks), [Chile](https://www.mercadopago.com/mlc/account/webhooks), [Colombia](https://www.mercadopago.com/mco/account/webhooks), [Mexico](https://www.mercadopago.com/mlm/account/webhooks), [Peru](https://www.mercadopago.com/mpe/account/webhooks), [Uruguay](https://www.mercadopago.com/mlu/account/webhooks), or [Venezuela](https://www.mercadopago.com/mlv/account/webhooks).

3. Insert the URL in the field and click in *save* button. You'll get a message notifying you if Mercado Pago properly accessed your server and received a valid response. If everthing is OK you should get a confirmation message.

### Configuring IPN for Subscriptions
Subscriptions is the only gateway that you must configure IPN to properly receive notifications in your server. To configure it, do as follow:

1. In your store administration, access *WooCommerce > Settings > Checkout* and then, in the listed gateway options, select *Mercado Pago - Subscriptions gateway*;

2. Take note of the informed URL in *Instant Payment Notification (IPN) URL* field and access the IPN/Webhook environment for you country, given the selected gateway option: [Argentina](https://www.mercadopago.com.ar/ipn-notifications), [Brazil](https://www.mercadopago.com.br/ipn-notifications), or [Mexico](https://www.mercadopago.com.mx/ipn-notifications).

3. Insert the URL in the field and click in *save* button. You'll get a message notifying you if Mercado Pago properly accessed your server and received a valid response. If everthing is OK you should get a confirmation message.

> HINT 1: When configuring or testing your IPN/Webhooks and server communications be sure that your server can access Mercado Pago server.

> HINT 2: Make sure that your firewall haves [Mercado Pago IP Ranges](https://www.mercadopago.com.ar/developers/en/api-docs/basics/design-considerations#ip-range) within its white-list.

> HINT 3: Pay attention that Mercado Pago uses TSL protocol version 1.0, so your server needs to support/accept connections with this protocol version.

> HINT 4: Make sure that any other WordPress plugin tries to block Mercado Pago.