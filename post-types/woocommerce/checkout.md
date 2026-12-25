---
description: Lay out the Checkout page in the builder, with the checkout form, the order review and the login form for returning customers.
---

# Checkout

**Checkout Layout** places the pieces of WooCommerce's checkout: the fields, the order review, and the login form for returning customers.

<figure><img src="../../.gitbook/assets/checkout-page-layout.png" alt="The Checkout Page section: 1 marks the Layout Builder switch, turned on, 2 the Checkout Form in the dock holding Billing Details, Shipping Details and Order Review"><figcaption><p>WooCommerce -> Checkout Page</p></figcaption></figure>

It's in **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**, and lays out the page set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **Checkout page**.

The section opens with a **Layout Builder** switch, on by default. Off, the page shows its own content and the checkout as WooCommerce lays it out: its *Returning customer?* notice and login form, then the fields beside the order review. The switch, adding your own content and views work the same on every store page: see [How the store's pages are laid out](README.md#how-the-stores-pages-are-laid-out).

### Lay out the checkout

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**.
2. Change **Checkout Layout** in the dock under the preview.
3. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the Checkout page around an empty order review, so you can build the page without adding a product. The preview also shows the login pieces, which logged-in customers never see, so you can place and style them.

The one template, **Standard**, has three parts:

1. **Post Title** and **Cart Items Message**, with **Login Toggle** beside them.
2. **Notices** and **Login Form**, in a group.
3. **Checkout Form**, holding a row with **Billing Details** and **Shipping Details** in one column and **Order Review** beside them. On tablets and phones the two columns stack.

{% hint style="warning" %}
Screenshot needed: open WooCommerce -> Checkout Page with the Standard template. Show: the dock with Checkout Form open, holding the row with Billing Details, Shipping Details and Order Review, and the checkout in the preview above it. Caption: "The Standard checkout layout".
{% endhint %}

The layout shows only while the page shows the checkout itself. A cart that can't be checked out, and the page that pays for an existing order, show as WooCommerce lays them out. The page that confirms a placed order has a layout of its own, **Thank You Page**, in [My Account](my-account.md).

### The checkout's elements

Besides the Core elements, the checkout layout offers these:

| Element | What it shows |
| --- | --- |
| **Post Title** | The Checkout page's title, as the page's heading |
| **Cart Items Message** | How many items the cart holds |
| **Checkout Steps** | The way from the cart to a placed order. No template holds it. See [Checkout Steps](general-settings/checkout-steps.md) |
| **Notices** | WooCommerce's messages |
| **Free Shipping Bar** | How far the cart is from free shipping. No template holds it. See [Free Shipping Bar](general-settings/free-shipping-bar.md) |
| **Login Toggle** | The *Returning customer? Click here to login* link that opens and closes the **Login Form** |
| **Login Form** | WooCommerce's login form for returning customers |
| **Checkout Form** | The form that's submitted with the order. It holds other elements |
| **Billing Details** | The billing fields, with the account fields where customers can register at the checkout |
| **Shipping Details** | *Ship to a different address?* with its fields, and the order notes |
| **Order Review** | The order's products and totals and the payment methods, in the order box, with **Place order** |
| **WooCommerce Hook** | What plugins add to one of the checkout's hooks. See [Plugins on Store Pages](plugins-on-store-pages.md) |

Each goes in a layout once, except **Cart Items Message** and **WooCommerce Hook**.

#### Checkout Form

The form holds elements as a **Group** does: click it to add one, and add a **Row** inside it to set elements side by side.

**Billing Details**, **Shipping Details** and **Order Review** show only inside the **Checkout Form**, since fields outside the form aren't sent with the order. Other elements, such as a **Text** with your delivery terms, can go inside it too.

What a plugin adds to the billing fields, the shipping fields or the order review shows inside those three elements. So does a Section template part placed at one of their locations, such as **Billing Details**.

#### Order Review

* **Style**: **Invoice Cut** (the default) or **Invoice Flat**, as on the cart's **Cart Totals**.
* **Product Image**: shows each product's thumbnail. On by default.
* **Link to Product**: links each product's name to its page. Off by default.

#### Login Toggle and Login Form

Both show to a visitor who isn't logged in, while WooCommerce's **Enable log-in during checkout** is on, in **WooCommerce** -> **Settings** -> **Accounts & Privacy**.

The **Login Form** waits closed for the **Login Toggle**. In a layout without a toggle, or with the toggle hidden, it shows open.

### Views

**Checkout Page** lists its views under **Default Checkout**, with **Add Checkout View**. See [Views](../../builder/views.md).

Next, the customer's account and the order confirmation:

{% content-ref url="my-account.md" %}
[my-account.md](my-account.md)
{% endcontent-ref %}
