---
description: >-
  Lay out the Cart page in the builder, for a cart with products and for an
  empty one, and turn the layouts off to show WooCommerce's own cart.
---

# Cart

Kalium lays out WooCommerce's Cart page in the builder, with two layouts: **Cart Page** for a cart that holds products, and **Empty Cart Page** for one that holds none. This page covers both layouts, their **Layout Builder** switches, the cart's elements and views.

<figure><img src="../../.gitbook/assets/cart-page-layout.png" alt="The Cart Page section: 1 marks the Layout Builder switch, turned on, 2 the builder docked under the Cart page with the Standard template's three rows"><figcaption><p>WooCommerce -> Cart -> Cart Page</p></figcaption></figure>

***

### Where to find it

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart**. The **Cart** group lists two pages:

* **Cart Page**: the Cart page while the cart holds products. It opens **Cart Layout**.
* **Empty Cart Page**: the same page while the cart is empty. It opens **Empty Cart Layout**.

Both lay out the page WooCommerce uses as its cart, the one set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **Cart page**. The layout shows whatever that page holds: the cart shortcode, WooCommerce's Cart block, other content or nothing.

The page is still WooCommerce's cart. Quantities, coupons, shipping and the button to the checkout work as WooCommerce makes them work. The layout decides where each piece stands.

***

### The Layout Builder switch

Each of the two pages opens with **Layout Builder**, on by default. While it's on, the page shows its layout. Turn it off and the layout, its views and the builder are hidden.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart**.
2. Click **Cart Page** or **Empty Cart Page**.
3. Turn **Layout Builder** off.
4. Click **Publish**.

With **Cart Page**'s switch off, the Cart page shows its own content, WooCommerce's Cart block included, and the cart looks as WooCommerce lays it out, with the cross-sells beside the totals. With **Empty Cart Page**'s switch off, an empty cart shows WooCommerce's own empty cart, with Kalium's message.

The two switches work apart. An empty cart shows **Empty Cart Layout** while that page's switch is on, whichever way **Cart Page**'s is set.

{% hint style="info" %}
A note below **Layout Builder** tells you when the page holds something the layout shows in place of:

* *This page holds a WooCommerce block. The layout prints in its place, and WooCommerce keeps treating the store as block based in its settings.*
* *This page holds content of its own. The layout prints in its place, so that content does not show.*

To show that content again, turn **Layout Builder** off, or move the content into the layout, for example in a **Text** element.
{% endhint %}

***

### Lay out the cart

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart** -> **Cart Page**.
2. Make sure **Layout Builder** is on.
3. Change **Cart Layout** in the builder docked under the preview.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the Cart page. With nothing in your own cart, it shows the layout around an empty table, so you can build the page without adding a product.

**Templates** has one layout, **Standard**, a row between two groups:

1. **Notices**, **Post Title** and **Cart Items Message**, in a group.
2. **Free Shipping Bar** and **Cart Table** in one column, with **Cart Totals** beside them. On tablets and phones the two columns stack.
3. **Cross-sells**, in a group.

No template holds **Checkout Steps**. Add it where you want the steps to show.

How rows, columns and templates work is covered in [How the Builder Works](../../builder/README.md).

***

### The cart's elements

Besides the Core elements, such as **Group**, **Heading**, **Text**, **Button**, **Section** and **Widget Area**, the cart layout offers these:

| Element | What it shows |
| --- | --- |
| **Post Title** | The Cart page's title, as the page's heading |
| **Cart Items Message** | How many items the cart holds, such as *You've got 3 items in the cart*. It follows the cart as it changes |
| **Checkout Steps** | The way from the cart to a placed order |
| **Notices** | WooCommerce's messages, such as a product removed or a coupon applied |
| **Free Shipping Bar** | How far the cart is from free shipping |
| **Cart Table** | The products in the cart, with their quantities and prices |
| **Cart Totals** | The totals in the order box, with the button to the checkout |
| **Cross-sells** | The cross-sells of the products in the cart |
| **Wishlist Products** | The products the visitor saved to the wishlist. See [Wishlist](general-settings/wishlist.md#the-wishlist-products-element) |
| **WooCommerce Hook** | What plugins add to one of the cart's hooks |

Each of these goes in a layout once, except **Cart Items Message**, **Wishlist Products** and **WooCommerce Hook**.

#### Cart Totals

The order box: the subtotal, shipping, the coupon form, the total and the button to the checkout.

* **Style**: **Invoice Cut** (default), with a paper cut edge, or **Invoice Flat**. The checkout's **Order Review** has the same choice, set apart.

To keep the box in view while the page scrolls, give it a **Sticky** position:

1. Click **Cart Totals** to open its settings.
2. Open the **Advanced** tab, then the **Layout** section.
3. Beside **Position**, click the **Desktop** icon.
4. Set **Position** to **Sticky**.
5. Optional: click the tablet icon and set **Position** to **Default**, so the box sticks on desktops alone.
6. Click **Publish**.

The box sticks only while its column is taller than the box, as it is beside the **Cart Table** in the **Standard** template. See [Sticky position](../../builder/element-settings.md#sticky-position).

{% hint style="info" %}
Cart Totals has no **Sticky** switch of its own. On a site updated from Kalium 4, a cart whose order review was sticky gets **Position** set to **Sticky** on desktops.
{% endhint %}

#### Cross-sells

The cross-sells of the products in the cart, the products set on each product's **Linked Products** tab. It shows nothing while the cart has no cross-sells.

* **View**: **Grid** (the default) or **Carousel**, with the same options as **Related Products**. See [Show products in a carousel](product-page.md#show-products-in-a-carousel).
* **Products to Show**: 1 to 12. Default 4.
* **Columns** (per device): 1 to 6. Default 4 on desktops, 2 on tablets and 1 on phones.
* **Gap** (per device): the space between products. Empty, it's 24px.

#### Checkout Steps

The steps *Shopping cart*, *Checkout* and *Order complete*, with the steps reached so far marked. It shows on the Cart page and the Checkout page alone. The cart, checkout and Thank You layouts offer it.

* **Style**: **Global** (default), **Classic**, **Stepper**, **Progress Bar** or **Pills**. **Global** takes the **Type** set in **General Settings** -> **Checkout**.
* **Completed Icon**: marks the steps already done, in every style but **Classic**.

{% content-ref url="general-settings/checkout-steps.md" %}
[checkout-steps.md](general-settings/checkout-steps.md)
{% endcontent-ref %}

#### Free Shipping Bar

{% content-ref url="general-settings/free-shipping-bar.md" %}
[free-shipping-bar.md](general-settings/free-shipping-bar.md)
{% endcontent-ref %}

**Post Title**, **Cart Items Message**, **Notices** and **Cart Table** have no settings beyond the shared ones. Every element's shared settings are covered in [Element Settings](../../builder/element-settings.md).

***

### Lay out the empty cart

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart** -> **Empty Cart Page**.
2. Make sure **Layout Builder** is on.
3. Change **Empty Cart Layout** in the builder.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the Cart page as an empty cart, whatever your own cart holds. On the site, when a customer removes the last product, the empty cart layout takes the page's place without a reload.

**Templates** has one layout, **Standard**: **Notices**, **Empty Cart Message** and **Return to Shop**, one below the other.

The empty cart offers the Core elements, **Post Title**, **Notices**, **Free Shipping Bar**, **WooCommerce Hook** and two elements of its own, each going in a layout once:

* **Empty Cart Message**: a shopping bag icon, *Your cart is currently empty!* and the line *Browse our store, find products, and happy shopping!*
* **Return to Shop**: a **Browse products** button that links to the shop. It shows only on a store with a shop page.

**Checkout Steps** isn't offered on the empty cart. **Wishlist Products** is, and shows the products the visitor saved under the empty cart message. See [Wishlist](general-settings/wishlist.md#the-wishlist-products-element).

<figure><img src="../../.gitbook/assets/cart-empty-cart-page.png" alt="The Empty Cart Page section, with the Standard template's empty cart message and button in the preview"><figcaption><p>WooCommerce -> Cart -> Empty Cart Page</p></figcaption></figure>

***

### What plugins add to the cart

Plugins that add to the cart through WooCommerce's hooks keep their place in the layout. What a plugin prints next to the heading, the table, the totals or the cross-sells stands beside that element, wherever you move it, so neither template holds a **WooCommerce Hook**.

**Cart Totals**, **Cross-sells** and **Empty Cart Message** show nothing where a plugin switches off the WooCommerce piece they stand for.

{% content-ref url="plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](plugins-on-store-pages.md)
{% endcontent-ref %}

***

### Adding your own content

To add a message, your returns policy or a banner to the cart, add a **Text** or **Heading** element to the layout. For content built in the editor, create a Section template part and place it with a **Section** element where it belongs in the layout.

{% hint style="info" %}
A Section template part placed at one of the cart's locations, such as **Cart Before**, doesn't show while **Layout Builder** is on. Place it with a **Section** element in the layout instead.
{% endhint %}

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### Cart views

Both pages take views. **Duplicate** in the page's title bar makes the first. **Cart Page** then lists **Default Cart**, each view with its switch, and **Add Cart View**. **Empty Cart Page** lists **Default Empty Cart** and **Add Empty Cart View**.

With **Layout Builder** off, the views are hidden, and WooCommerce shows the page whatever view would match.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>My child theme's <code>cart/cart.php</code> no longer loads.</summary>

The layout prints in its place while **Layout Builder** is on. **Tools** -> **Site Health** -> **Info** lists such files under **Kalium Theme**, as **Child theme templates not used**. Turn **Layout Builder** off to use your copy, or rebuild its changes in the layout.

{% content-ref url="../../troubleshooting/child-theme-problems.md" %}
[child-theme-problems.md](../../troubleshooting/child-theme-problems.md)
{% endcontent-ref %}

</details>

<details>

<summary>The text I added to the Cart page doesn't show.</summary>

The layout shows in place of the page's content. Move the text into the layout, or turn **Layout Builder** off.

</details>

<details>

<summary>The order box doesn't stay in view.</summary>

Check **Position** on the **Cart Totals**' **Advanced** tab, for each device. It sticks only inside a column taller than itself.

</details>

{% content-ref url="../../troubleshooting/shop-problems.md" %}
[shop-problems.md](../../troubleshooting/shop-problems.md)
{% endcontent-ref %}
