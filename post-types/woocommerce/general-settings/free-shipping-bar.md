---
description: Show customers how close their cart is to free shipping, in the mini cart and wherever a store layout places the bar.
---

# Free Shipping Bar

The Free Shipping Bar shows how much more a customer needs to spend to get free shipping. This page covers setting up free shipping in WooCommerce, turning the bar on, placing it on store pages, and its messages and colors.

***

### Set up free shipping in WooCommerce

The bar follows WooCommerce's free shipping method, so it needs one with a minimum order amount.

{% stepper %}
{% step %}
### Add a shipping zone

1. Go to **WooCommerce** -> **Settings**.
2. Click the **Shipping** tab.
3. Click **Add shipping zone**.

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-free-shipping-2.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Name the zone and add a method

1. Enter a **Zone Name**, for example "Worldwide".
2. Choose the regions in **Zone regions**.
3. Click **Add shipping method**.

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-free-shipping-3.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Choose Free shipping

1. Choose **Free shipping**.
2. Click **Continue**.

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-free-shipping-4.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Set the minimum order amount

1. Name the method, for example "Free Shipping".
2. In **Free shipping requires**, choose **A minimum order amount**.
3. Enter the **Minimum order amount**, for example 150.
4. Click **Create and save**.

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-free-shipping-5.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

{% hint style="info" %}
The bar shows only while the free shipping method of the customer's shipping zone is enabled and requires a minimum order amount: **A minimum order amount**, or a minimum amount with a coupon (either one, or both). With **No requirement** or **A valid free shipping coupon**, there is no bar.
{% endhint %}

***

### Turn on the bar

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.
2. Turn on **Free Shipping Bar**.
3. Click **Publish**.

<figure><img src="../../../.gitbook/assets/free-shipping-bar-switch.png" alt="General Settings: 1 marks the Free Shipping Bar switch, turned on, 2 the arrow that opens its options"><figcaption><p>WooCommerce -> General Settings</p></figcaption></figure>

While the switch is on, the bar shows in the mini cart drawer, and wherever a store layout holds a **Free Shipping Bar** element. Turn it off and the bar shows nowhere, elements included.

***

### Where the bar shows

**In the mini cart drawer.** The drawer shows the bar at its foot, above the subtotal, whenever the switch is on. There's nothing to place.

**On store pages, as an element.** The **Free Shipping Bar** element shows the bar where you put it in a layout. These layouts offer it:

* **Product Catalog**
* **Product Page**
* **Cart** -> **Cart Page**
* **Cart** -> **Empty Cart Page**
* **Checkout Page**
* **My Account** -> **Account Page**

Of the shipped templates, only the Cart Page's **Standard** places it, above the cart table. To show the bar on another page:

1. Open the layout's section, for example **WooCommerce** -> **Checkout Page**.
2. In the dock, click the **+** at the top of a column.
3. Click **Free Shipping Bar**, in the **Shop** group.
4. Click **Publish**.

<figure><img src="../../../.gitbook/assets/free-shipping-bar-add-list.png" alt="The add list of the Checkout Page layout: 1 marks the + at the top of a column, 2 Free Shipping Bar in the Shop group"><figcaption><p>Checkout Page, add list</p></figcaption></figure>

A layout holds one Free Shipping Bar. The element has no options of its own: its messages and colors are the ones set below, and it shares the settings every element has, such as **Visible On**. See [Element Settings](../../../builder/element-settings.md).

The bar updates with the cart, without a reload. If a customer changes their shipping country to a zone with no free shipping, the bar disappears.

***

### Messages and colors

Click the arrow beside **Free Shipping Bar** to open its options.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/free-shipping-bar-messages.png" alt="The Free Shipping Bar section's General tab, with Initial Message, Qualified for Free Shipping Message and the available shortcodes"><figcaption><p>WooCommerce -> General Settings -> Free Shipping Bar</p></figcaption></figure>

* **Initial Message**: shown while the cart is below the minimum amount. Default: *\[amount\_left] away from free shipping!*
* **Qualified for Free Shipping Message**: shown once the cart qualifies. Default: *Free shipping will be applied at checkout!*

Both messages take two shortcodes:

* `[amount_left]`: the amount left to reach free shipping.
* `[min_amount]`: the minimum amount for free shipping.

For example: "Spend [min_amount] for free delivery. You're [amount_left] away."
{% endtab %}

{% tab title="Style" %}
**Progress Bar** sets three colors: **Background**, **Progress** and **Stripes**.
{% endtab %}
{% endtabs %}
