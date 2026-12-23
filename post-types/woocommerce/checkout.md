---
description: >-
  Lay out the Checkout page in the builder, with the checkout form, the order
  review and the checkout steps, or turn the layout off for WooCommerce's own.
---

# Checkout

Kalium lays out WooCommerce's Checkout page in the builder, in **Checkout Layout**. This page covers the layout, its **Layout Builder** switch, the checkout's elements and views, and where the order confirmation is laid out.

<figure><img src="../../.gitbook/assets/checkout-page-layout.png" alt="The Checkout Page section: 1 marks the Layout Builder switch, turned on, 2 the Checkout Form in the dock holding Billing Details, Shipping Details and Order Review"><figcaption><p>WooCommerce -> Checkout Page</p></figcaption></figure>

***

### Where to find it

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**.

The layout shows on the page WooCommerce uses as its checkout, the one set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **Checkout page**, whatever that page holds: the checkout shortcode, WooCommerce's Checkout block, other content or nothing.

The page is still WooCommerce's checkout. The fields, shipping, payment methods, coupons and **Place order** work as WooCommerce makes them work. The layout decides where each piece stands.

The layout shows only while the page shows the checkout itself. These show as WooCommerce lays them out:

* **A cart that can't be checked out**, with WooCommerce's message.
* **Order Pay**, the page that pays for an existing order.
* **An empty cart**, which WooCommerce sends back to the Cart page.

The page that confirms a placed order has a layout of its own, **Thank You Page** (see [The order confirmation](#the-order-confirmation)).

{% hint style="info" %}
**WooCommerce** -> **Checkout** in the Customizer is WooCommerce's own section, with its checkout field settings. It opens from **WooCommerce** -> **General Settings** and opens with Kalium's [Checkout Steps](general-settings/checkout-steps.md#step-numbers-and-type) options, **Step Numbers** and **Type**.
{% endhint %}

***

### The Layout Builder switch

**Checkout Page** opens with **Layout Builder**, on by default. While it's on, the page shows **Checkout Layout**. Turn it off and the layout, its views and the builder are hidden.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**.
2. Turn **Layout Builder** off.
3. Click **Publish**.

Off, the page shows its own content, WooCommerce's Checkout block included, and the checkout looks as WooCommerce lays it out: its own *Returning customer?* notice and login form, then the fields beside the order review.

{% hint style="info" %}
A note below **Layout Builder** tells you when the page holds WooCommerce's Checkout block, which the layout shows in place of while WooCommerce's settings keep treating the store as block based, or content of its own, which no longer shows.
{% endhint %}

***

### Lay out the checkout

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**.
2. Make sure **Layout Builder** is on.
3. Change **Checkout Layout** in the builder docked under the preview.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the Checkout page around an empty order review, so you can build the page without adding a product. It also shows you the login pieces, which customers who are logged in never see, so you can place and style them.

**Templates** has one layout, **Standard**, a row and two groups:

1. **Post Title** and **Cart Items Message**, with **Login Toggle** beside them.
2. **Notices** and **Login Form**, in a group.
3. **Checkout Form**, in a group, holding a row with **Billing Details** and **Shipping Details** in one column and **Order Review** beside them. On tablets and phones the two columns stack.

No template holds **Checkout Steps** or a **Free Shipping Bar**. Add them where you want them.

How rows, columns and templates work is covered in [How the Builder Works](../../builder/README.md).

***

### The checkout's elements

Besides the Core elements, such as **Group**, **Heading**, **Text**, **Button**, **Section** and **Widget Area**, the checkout layout offers these:

| Element | What it shows |
| --- | --- |
| **Post Title** | The Checkout page's title, as the page's heading |
| **Cart Items Message** | How many items the cart holds |
| **Checkout Steps** | The way from the cart to a placed order |
| **Notices** | WooCommerce's messages |
| **Free Shipping Bar** | How far the cart is from free shipping |
| **Login Toggle** | The *Returning customer?* link that opens the **Login Form** |
| **Login Form** | WooCommerce's login form for returning customers |
| **Checkout Form** | The form that's submitted with the order. It holds other elements |
| **Billing Details** | The billing fields, with the account fields where customers can register at the checkout |
| **Shipping Details** | *Ship to a different address?* with its fields, and the order notes |
| **Order Review** | The order's products and totals and the payment methods, in the order box, with **Place order** |
| **WooCommerce Hook** | What plugins add to one of the checkout's hooks |

Each of these goes in a layout once, except **Cart Items Message** and **WooCommerce Hook**.

#### Checkout Form

The form itself. It holds elements as a **Group** does: click it to add one. To set elements side by side inside it, add a **Row** and its columns. It doesn't take the layout's own rows or columns.

**Billing Details**, **Shipping Details** and **Order Review** show only inside the **Checkout Form**, since fields outside the form aren't sent with the order. Other elements, such as a **Text** with your delivery terms, can go inside it too.

Where a store asks customers to log in before they check out, a visitor sees WooCommerce's message in the form's place.

#### Order Review

* **Style**: **Invoice Cut** (default) or **Invoice Flat**, as on the cart's **Cart Totals**.
* **Product Image**: shows each product's thumbnail. On by default.
* **Link to Product**: links each product's name to its page. Off by default.

The two product settings apply to the checkout only while the layout holds an **Order Review**. With **Layout Builder** off, the order review shows no images or links.

#### Login Toggle and Login Form

Both show to a visitor who isn't logged in, while WooCommerce's **Enable log-in during checkout** is on, in **WooCommerce** -> **Settings** -> **Accounts & Privacy**. Neither shows to a logged-in customer.

* **Login Toggle**: the *Returning customer? Click here to login* link. A click opens the **Login Form**, and another closes it.
* **Login Form**: waits closed for the **Login Toggle**. In a layout without a **Login Toggle**, or with the toggle hidden, it shows open.

#### Checkout Steps

The steps *Shopping cart*, *Checkout* and *Order complete*, with the steps reached so far marked.

* **Style**: **Global** (default), **Classic**, **Stepper**, **Progress Bar** or **Pills**. **Global** takes the **Type** set in **General Settings** -> **Checkout**.
* **Completed Icon**: marks the steps already done, in every style but **Classic**.

When **Checkout Layout** holds **Checkout Steps**, the steps also show above the Order Pay page. They show above the order confirmation too while **Thank You Page**'s **Layout Builder** is off.

{% content-ref url="general-settings/checkout-steps.md" %}
[checkout-steps.md](general-settings/checkout-steps.md)
{% endcontent-ref %}

**Post Title**, **Cart Items Message**, **Notices**, **Billing Details** and **Shipping Details** have no settings beyond the shared ones. Every element's shared settings are covered in [Element Settings](../../builder/element-settings.md), and the **Free Shipping Bar** in [Free Shipping Bar](general-settings/free-shipping-bar.md).

***

### What plugins add to the checkout

Plugins that add to the checkout through WooCommerce's hooks keep their place in the layout:

* **Around the checkout's pieces.** What a plugin prints next to the heading, the notices, the login form, the fields or the order review stands beside that element, wherever you move it.
* **Inside the fields and the order.** What a plugin adds to the billing fields, the shipping fields or the order review shows inside **Billing Details**, **Shipping Details** or **Order Review**.

So the template holds no **WooCommerce Hook**. **Login Toggle** and **Login Form** show nothing where a plugin switches off WooCommerce's checkout login form.

{% content-ref url="plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](plugins-on-store-pages.md)
{% endcontent-ref %}

***

### Adding your own content

Add a **Text** or **Heading** element to the layout, or create a Section template part and place it with a **Section** element.

{% hint style="info" %}
A Section template part placed at **Checkout Form Before** or **Checkout Form After** doesn't show while **Layout Builder** is on. Place it with a **Section** element in the layout instead. Sections at the checkout's other locations, such as **Billing Details**, still show, inside the element they belong to.
{% endhint %}

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### Checkout views

The checkout takes views. **Duplicate** in the page's title bar makes the first, and **Checkout Page** then lists **Default Checkout**, each view with its switch, and **Add Checkout View**.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### The order confirmation

Once an order is placed, the Checkout page confirms it. That page has its own layout, **Thank You Layout**, in **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Thank You Page**, with its own **Layout Builder** switch. It works whichever way **Checkout Page**'s switch is set.

{% content-ref url="my-account.md" %}
[my-account.md](my-account.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>The login link and form don't show.</summary>

They show only to visitors who aren't logged in, and only while **Enable log-in during checkout** is on in **WooCommerce** -> **Settings** -> **Accounts & Privacy**.

</details>

<details>

<summary>The fields or the order review don't show.</summary>

**Billing Details**, **Shipping Details** and **Order Review** show only inside the **Checkout Form**. Move them into it.

</details>

<details>

<summary>My child theme's <code>checkout/form-checkout.php</code> no longer loads.</summary>

The layout prints in its place while **Layout Builder** is on. **Tools** -> **Site Health** -> **Info** lists such files under **Kalium Theme**, as **Child theme templates not used**. Turn **Layout Builder** off to use your copy.

</details>

{% content-ref url="../../troubleshooting/shop-problems.md" %}
[shop-problems.md](../../troubleshooting/shop-problems.md)
{% endcontent-ref %}
