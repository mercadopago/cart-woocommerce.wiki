This feature enables you to sell signatures by using Mercado Pago recurrent payments. On your store administration, go to *WooCommerce > Settings > Checkout* tab. In *Checkout Options*, click in *Mercado Pago - Subscription*. You should get the following page:

![Installation Instructions](https://raw.github.com/mercadopago/cart-woocommerce/master/README.img/subscriptions_0.png)

1. *Solution Header*: This part is the header, where you can enable/disable the solution;

2. *Mercado Pago Credentials*: In this part, you should configure your credentials *Client_id* and *Client_secret*;

    Remember that you can obtain your *Client_id* and *Client_secret*, accordingly to your country, in the following links:

    * Argentina: https://www.mercadopago.com/mla/account/credentials?type=basic
    * Brazil: https://www.mercadopago.com/mlb/account/credentials?type=basic
    * Mexico: https://www.mercadopago.com/mlm/account/credentials?type=basic


3. *Instant Payment Notification (IPN) URL*: In this part, you can check your IPN URL, where you will get notified about payment updates. For this solution, you need to configure the Instant Payment Notification (IPN) URL. Don't forget it!

4. *Subscription Options*: This part allows you to customize your general subscription fields;

5. *Create a Recurrent Product*: Now, you need to create an Assignable Product. To do this, go to *Products > Products > Add Product Button*. The openned page shoud contain the following fields, in *Product Data* window:

![Installation Instructions](https://raw.github.com/mercadopago/cart-woocommerce/master/README.img/subscriptions_1.png)

6. *Set Product as a Signature*: Complete your product informations (name, price, images, etc), and check *Recurrent Product* checkbox. Also, you will need to fill the following fields: 

    * *Frequency*: This is the frequency of which the charges will be made to your customer;<br />
    * *Frequency Type*: The frequency type can be in [Days] or [Months];<br />
    * *End Date*: The date that the signature should end.

7. *Considerations*: There are a few important points about Subscription:

    * A subscription should be unique in the customer cart. Customers can only sign a product each time, and it can't be mixed with other non-assignable products;
    * This solution uses a custom product type called *Recurrent Product*.