---
description: The cart that opens from the header, as a drawer or a popup, what it holds and when it opens.
---

# Mini Cart

The mini cart shows customers their cart on the page they're on. A click on the header's **Cart** element opens it, as a drawer along the side of the window or as a popup under the cart icon.

{% hint style="warning" %}
Screenshot needed: on the shop page, add two products to the cart and open the mini cart with Type set to Drawer and the Free Shipping Bar on. Show: the page with the drawer open: its title, both products with their quantity fields, the free shipping bar, the subtotal and the View cart and Checkout buttons. Caption: "The mini cart as a drawer".
{% endhint %}

Its options are in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Mini Cart**.

### Type

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-mini-cart-type.jpg" alt="" width="335"><figcaption></figcaption></figure>

* **Drawer** (the default): a panel that covers one side of the window. It lists each product with its image, name, price and a quantity field customers can change, then the [Free Shipping Bar](free-shipping-bar.md) while that's on, the subtotal, and the **View cart** and **Checkout** buttons.
* **Popup**: a dropdown under the header's **Cart** element. It lists each product with its quantity and price, then the subtotal and the same two buttons. It has no quantity field and no free shipping bar.

<div><figure><img src="../../../.gitbook/assets/woocommerce-general-settings-mini-cart-type-1.jpg" alt="" width="375"><figcaption><p>Drawer Type</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/woocommerce-general-settings-mini-cart-type-2.jpg" alt="" width="375"><figcaption></figcaption></figure></div>

Three options show for the **Drawer**:

* **Animation**: **Slide** or **Fade**.
* **Cart Button**: shows the **View cart** button. On by default. **Checkout** always shows.
* **Max Width**: from 300 to 700 pixels, 450 by default.

### Add to Cart Behavior

What happens after a customer adds a product to the cart:

* **None** (the default): Kalium adds nothing, and WooCommerce's own settings decide what follows.
* **Show Mini Cart**: opens the mini cart. A **Popup** opens only where the header's **Cart** element shows on the page, so without one a customer sees nothing open.

### The header's Cart element

The **Cart** element of your header layout opens the mini cart. Two of its options decide how:

* **Click**: **Opens the Mini Cart** (the default) or **Goes to the Cart Page**.
* **Popup**, a section that shows while **Type** is **Popup**: **Shows On**, **Click** (the default) or **Hover**, and **Alignment**, **Left** (the default), **Center** or **Right** of the cart icon.

The element's icon, label and item count are on [Header Elements](../../../general/header/header-layout/elements.md).

{% hint style="warning" %}
Screenshot needed: set Type to Popup, add two products to the cart, and click the header's Cart element on the shop page. Show: the header's right side with the popup open under the cart icon: both products, the subtotal and the View cart and Checkout buttons. Caption: "The mini cart as a popup".
{% endhint %}

### Style

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-mini-cart-style.jpg" alt="" width="332"><figcaption></figcaption></figure>

The **Style** tab styles the drawer. The popup keeps the site's own colors.

* **Separators**: the color of the lines between the drawer's parts.
* **Background**, **Titles** and **Text**: the drawer's colors.
* **Padding**, **Border** and **Border Radius**, each per device.
* **Box Shadow**
* **Offset** (per device): the gap between the drawer and the edges of the window, **Vertical** and **Horizontal**.

With **Type** set to **Popup**, **Separators** and **Offset** are hidden. The other seven still show, and change nothing on the popup.

Try both types in the preview before you publish, then set up the [Free Shipping Bar](free-shipping-bar.md), which the drawer shows above its subtotal.
