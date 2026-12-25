---
description: Lay out the Cart page in the builder, for a cart with products and for an empty one.
---

# Cart

The Cart page has two layouts: **Cart Page** for a cart that holds products, and **Empty Cart Page** for one that holds none.

<figure><img src="../../.gitbook/assets/cart-page-layout.png" alt="The Cart Page section: 1 marks the Layout Builder switch, turned on, 2 the builder docked under the Cart page with the Standard template's three rows"><figcaption><p>WooCommerce -> Cart -> Cart Page</p></figcaption></figure>

Both are in **Appearance** -> **Customize** -> **WooCommerce** -> **Cart**, and both lay out the page set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **Cart page**.

Each opens with a **Layout Builder** switch, on by default. With **Cart Page**'s switch off, the page shows its own content and the cart as WooCommerce lays it out, with the cross-sells beside the totals. With **Empty Cart Page**'s off, an empty cart shows WooCommerce's own, with Kalium's message. The switch, adding your own content and views work the same on every store page: see [How the store's pages are laid out](README.md#how-the-stores-pages-are-laid-out).

### Lay out the cart

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart** -> **Cart Page**.
2. Change **Cart Layout** in the dock under the preview.
3. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the Cart page. With nothing in your own cart, it shows the layout around an empty table, so you can build the page without adding a product.

The one template, **Standard**, has three parts:

1. **Notices**, **Post Title** and **Cart Items Message**, in a group.
2. **Free Shipping Bar** and **Cart Table** in one column, with **Cart Totals** beside them. On tablets and phones the two columns stack.
3. **Cross-sells**, in a group.

### The cart's elements

Besides the Core elements, the cart layout offers these:

| Element | What it shows |
| --- | --- |
| **Post Title** | The Cart page's title, as the page's heading |
| **Cart Items Message** | How many items the cart holds, such as *You've got 3 items in the cart*. It follows the cart as it changes |
| **Checkout Steps** | The way from the cart to a placed order. No template holds it. See [Checkout Steps](general-settings/checkout-steps.md) |
| **Notices** | WooCommerce's messages, such as a product removed or a coupon applied |
| **Free Shipping Bar** | How far the cart is from free shipping. See [Free Shipping Bar](general-settings/free-shipping-bar.md) |
| **Cart Table** | The products in the cart, with their quantities and prices |
| [**Cart Totals**](#cart-totals) | The subtotal, shipping, the coupon form, the total and the button to the checkout, in the order box |
| [**Cross-sells**](#cross-sells) | The cross-sells of the products in the cart |
| **Wishlist Products** | The products the visitor saved to the wishlist. See [Wishlist](general-settings/wishlist.md) |
| **WooCommerce Hook** | What plugins add to one of the cart's four hooks. See [Plugins on Store Pages](plugins-on-store-pages.md) |

Each goes in a layout once, except **Cart Items Message**, **Wishlist Products** and **WooCommerce Hook**. What a plugin prints next to the heading, the table, the totals or the cross-sells stays beside that element wherever you move it.

#### Cart Totals

**Style** is **Invoice Cut** (the default), with a paper cut edge, or **Invoice Flat**. The checkout's **Order Review** has the same choice, set apart.

{% hint style="warning" %}
Screenshot needed: open the Cart page with two products in the cart and set Cart Totals' Style to each choice. Show: the order box only, Invoice Cut and Invoice Flat side by side. Caption: "Cart Totals: Invoice Cut and Invoice Flat".
{% endhint %}

To keep the box in view while the page scrolls:

1. Click **Cart Totals** to open its settings.
2. Open the **Advanced** tab, then the **Layout** section.
3. Beside **Position**, click the **Desktop** icon.
4. Set **Position** to **Sticky**.
5. Optional: click the tablet icon and set **Position** to **Default**, so the box sticks on desktops alone.
6. Click **Publish**.

The box sticks only while its column is taller than the box, as it is beside the **Cart Table** in the **Standard** template.

#### Cross-sells

The products set as cross-sells on each product's **Linked Products** tab, for the products in the cart.

* **View**: **Grid** (the default) or **Carousel**. The carousel's options are on [Product Page Elements](product-page-elements.md#carousel).
* **Products to Show**: 1 to 12. Default 4.
* **Columns** (per device): 1 to 6. Default 4 on desktops, 2 on tablets and 1 on phones.
* **Gap** (per device): 24px when empty.

### Lay out the empty cart

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Cart** -> **Empty Cart Page**.
2. Change **Empty Cart Layout** in the dock.
3. Click **Publish**.

**Show Page in Preview** shows the Cart page as an empty cart, whatever your own cart holds. On the site, when a customer removes the last product, the empty cart layout takes the page's place without a reload.

The one template, **Standard**, holds **Notices**, **Empty Cart Message** and **Return to Shop**, one below the other.

<figure><img src="../../.gitbook/assets/cart-empty-cart-page.png" alt="The Empty Cart Page section, with the Standard template's empty cart message and button in the preview"><figcaption><p>WooCommerce -> Cart -> Empty Cart Page</p></figcaption></figure>

The empty cart offers the Core elements, **Post Title**, **Notices**, **Free Shipping Bar**, **Wishlist Products**, **WooCommerce Hook** and two elements of its own:

* **Empty Cart Message**: a shopping bag icon, *Your cart is currently empty!* and the line *Browse our store, find products, and happy shopping!*
* **Return to Shop**: a **Browse products** button that links to the shop. It shows only on a store with a shop page.

**Wishlist Products** suits this page: it shows the products the visitor saved under the empty cart message.

### Views

**Cart Page** lists its views under **Default Cart**, with **Add Cart View**. **Empty Cart Page** lists **Default Empty Cart** and **Add Empty Cart View**. See [Views](../../builder/views.md).

Next, the page the cart leads to:

{% content-ref url="checkout.md" %}
[checkout.md](checkout.md)
{% endcontent-ref %}
