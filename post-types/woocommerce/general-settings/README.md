---
description: Store-wide options, including the mini cart, product badges, the free shipping bar and the checkout steps.
---

# General Settings

General Settings holds the options that apply to the whole store, wherever a product, the cart or the checkout shows. Open it in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.

{% hint style="warning" %}
Screenshot needed: WooCommerce -> General Settings, showing Mini Cart, Product Badge, Free Shipping Bar, Product Images, Checkout, Store Notice, Add to Cart Behavior and the Checkout Steps heading.
{% endhint %}

The section lists, in this order:

| Option | What it sets |
| --- | --- |
| [**Mini Cart**](mini-cart.md) | The cart that opens from the header's **Cart** element, as a drawer or a popup. |
| [**Product Badge**](product-badges.md) | The Sale, Featured, Out of Stock and Backorder badges on products. |
| [**Free Shipping Bar**](free-shipping-bar.md) | A switch that shows the free shipping progress bar. The arrow beside it opens the bar's messages and colors. |
| [**Product Images**](../product-images.md) | WooCommerce's own section: the sizes it saves product images at. |
| **Checkout** | WooCommerce's own section: its checkout fields and policy options. |
| [**Store Notice**](../store-notice.md) | WooCommerce's own section: a message shown across the store. |
| [**Add to Cart Behavior**](#add-to-cart-behavior) | What happens after a product is added to the cart. |
| [**Checkout Steps**](checkout-steps.md) | **Step Numbers** and **Type**, for every **Checkout Steps** element. |

`TODO(verify): the position of Product Images, Checkout and Store Notice. The code (theme-options/woocommerce/general.php, priorities 20 to 22) and KALIUM-5.md place them after Free Shipping Bar; WOOCOMMERCE.md §1.1 says "at 1 to 3, ahead of" Mini Cart.`

***

### Add to Cart Behavior

Sets what happens after a customer adds a product to the cart.

* **None**: Kalium adds nothing. WooCommerce's own settings decide what follows.
* **Show Mini Cart**: opens the mini cart. The drawer slides in, or, when the [Mini Cart](mini-cart.md) **Type** is **Popup**, the popup of the header's **Cart** element opens, where that element shows on the page.

***

### Checkout Steps

The **Checkout Steps** heading closes the section with two options:

* **Step Numbers**: numbers each step. On by default.
* **Type**: the look of every **Checkout Steps** element whose **Style** is **Global**: **Classic**, **Stepper**, **Progress Bar** or **Pills**. It shows while **Step Numbers** is on.

They apply wherever a cart or checkout layout places the **Checkout Steps** element. See [Checkout Steps](checkout-steps.md).
