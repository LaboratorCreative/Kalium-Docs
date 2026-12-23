---
description: >-
  Where plugin output goes when a builder layout prints a store page, why some
  of it may not show, and how to bring it back.
---

# Plugins on Store Pages

Many plugins add to the store's pages through WooCommerce's hooks: a wishlist button, a size guide, a delivery date picker, a trust badge. Kalium's builder layouts print the shop, products, the cart, the checkout and the account in place of WooCommerce's own templates. This page covers where plugin output goes in a layout, why some of it may not show, and the ways to fix it.

***

### Where plugin output goes

On WooCommerce's own page, a plugin's output sits between WooCommerce's pieces. In a layout, it stays beside the piece it sat next to, and moves with it.

* What a plugin adds after the add to cart form stands after the **Add to Cart** element, wherever that element goes.
* What a plugin adds above the cart table stands above the **Cart Table**.
* If that element is missing or hidden, the output moves beside the next element it sat next to, or into a **WooCommerce Hook** element.

Every WooCommerce hook of the page still runs, once, in WooCommerce's order, whether or not the layout shows its output. A plugin's code runs as it does on WooCommerce's page. Only what it prints depends on the layout.

Some hooks run inside an element, so what plugins add there always shows inside that element:

| Element | What shows inside it |
| --- | --- |
| **Cart Table** | What plugins add to the cart's table, above, inside and below it |
| **Cart Totals** | What plugins add to the totals and the button to the checkout |
| **Billing Details** and **Shipping Details** | Everything on WooCommerce's billing and shipping hooks, extra checkout fields included |
| **Order Review** | Everything on WooCommerce's order review hook, payment methods included |
| **Account Navigation** and **Account Content** | Everything on the account's navigation and content hooks |
| **Login/Register Form** | What plugins add to the login and register forms |

***

### The WooCommerce Hook element

**WooCommerce Hook** shows the rest of one hook: what plugins add at its end, after WooCommerce's own pieces, and whatever of the hook has no element beside it in the layout.

* **Hook**: the hook it shows. The list holds the layout's hooks by their WooCommerce names, such as `woocommerce_before_cart`, each under a title such as **Before Cart**.

Add one where a plugin's output belongs:

1. Open the page's layout, for example **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. Add a **WooCommerce Hook** element where the output should show.
3. In **Hook**, pick the hook the plugin uses.
4. Click **Publish**.

To remove a plugin's output from a page, hide the **WooCommerce Hook** that shows it with **Hide** in its settings. A hidden Hook element still takes its hook's output, so that output shows nowhere.

Which layouts offer it:

| Layout | Hooks in **Hook** | Templates that hold one |
| --- | --- | --- |
| **Catalog Layout** | 7, from **Before Main Content** to **Shop Sidebar** | Both, for **Shop Heading**, at the end of the heading |
| **Product Page Layout** | 8, from **Before Main Content** to **Shop Sidebar** | All four, for **Product Summary**, at the end of the summary |
| **Cart Layout** | 4: **Before Cart**, **Before Cart Collaterals**, **Cart Collaterals**, **After Cart** | None |
| **Empty Cart Layout** | 1: **Cart Is Empty** | None |
| **Checkout Layout** | 7, from **Before Checkout Form** to **After Checkout Form** | None |
| **Thank You Layout** | 2: **Before Thank You**, **Thank You** | None |

**Account Layout** and **Login/Register Layout** offer no **WooCommerce Hook**. What plugins add there shows inside their elements. The checkout's billing, shipping and order review hooks aren't in its list for the same reason: they show whole inside **Billing Details**, **Shipping Details** and **Order Review**.

***

### Why plugin output may not show

<details>

<summary>Its element is missing or hidden</summary>

Output with no element beside it shows only through a **WooCommerce Hook** of that hook. Without one, it shows nowhere. This happens when you delete or hide the element the output sat next to, and every element after it.

On the Product Catalog and the Product Page, some output never has an element beside it: what plugins add before or after the page's main content, and in WooCommerce's own sidebar. The templates hold no Hook for these. If a plugin prints there, add a **WooCommerce Hook** for **Before Main Content**, **After Main Content** or **Shop Sidebar**.

{% hint style="info" %}
Kalium 4 printed this output on its own. The layouts of a site updated from Kalium 4 hold no Hook for it either, so add one if a plugin's output is missing after the update.
{% endhint %}

</details>

<details>

<summary>The plugin switches off a WooCommerce piece</summary>

A plugin that removes one of WooCommerce's own pieces removes it from the layout too. The element that stands for that piece shows nothing. For example, a plugin that removes the product's price leaves **Product Price** empty, and one that removes the cross-sells leaves **Cross-sells** empty. This is intended.

</details>

<details>

<summary>The plugin uses its own template file</summary>

A child theme's copy of a WooCommerce template that a layout prints in place of, such as `cart/cart.php` or `single-product.php`, no longer loads. **Tools** -> **Site Health** -> **Info** lists such files under **Kalium Theme**, as **Child theme templates not used**, and the Kalium dashboard's System Status card warns about them.

A template a plugin loads from its own folder still loads. The page then shows as it does with **Layout Builder** off.

</details>

<details>

<summary>The content is in the page itself</summary>

While **Layout Builder** is on, the Cart, Checkout and My Account pages show their layout in place of the page's content. A plugin's shortcode or block added to the page's content doesn't show. A note below **Layout Builder** tells you when the page holds content of its own.

The cart and checkout layouts run WooCommerce's classic cart and checkout, not WooCommerce's Cart and Checkout blocks. A plugin that adds only to those blocks doesn't show in the layout.

</details>

<details>

<summary>It's a Section template part</summary>

A Section template part placed at a WooCommerce location that a layout prints, such as **Cart Before** or **Product Summary**, doesn't show while the layout is in use. Code snippets at those locations still run. Place a section with the **Section** element instead (see below).

</details>

***

### Fixes

Try these in order.

{% stepper %}
{% step %}
### Add a WooCommerce Hook element

Pick the hook the plugin uses, as described above. The plugin's documentation usually names its hook, such as `woocommerce_after_add_to_cart_button` or `woocommerce_single_product_summary`. Hooks that run inside an element aren't in the list, since their output already shows.
{% endstep %}

{% step %}
### Put back the element the output sat next to

If you deleted or hid, for example, **Add to Cart**, output that stood after it has moved. Show the element again, or place a **WooCommerce Hook** where the output should go.
{% endstep %}

{% step %}
### Use the plugin's shortcode or block in the layout

Many plugins offer a shortcode or a block for the same output:

* **A shortcode:** add a **Text** element to the layout and enter the shortcode in its **Content**. The **Text** element runs shortcodes.
* **A block:** create a Section template part, add the plugin's block to it, and place the section with a **Section** element in the layout.

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}
{% endstep %}

{% step %}
### Turn off Layout Builder for that page

The Cart Page, Empty Cart Page, Checkout Page, Login/Register Page, Account Page and Thank You Page each have a **Layout Builder** switch. Off, the page shows its own content and WooCommerce's own template, and every plugin shows as it does on WooCommerce's page. The Product Catalog and the Product Page have no switch.

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Open the page, for example **Checkout Page**, or **Cart** -> **Cart Page**.
3. Turn **Layout Builder** off.
4. Click **Publish**.

See [Cart](cart.md), [Checkout](checkout.md) and [My Account](my-account.md).
{% endstep %}
{% endstepper %}

***

### YITH WooCommerce Wishlist

Kalium has a wishlist of its own, turned on in **Kalium** -> **Settings** -> **Shop**. See [Wishlist](general-settings/wishlist.md). While it's on, it takes the YITH plugin's place: YITH's buttons leave product cards and the product page, and its wishlist shortcode or block on the **Wishlist Page** shows Kalium's list.

While Kalium's wishlist is off, Kalium supports the YITH WooCommerce Wishlist plugin:

* **Product cards.** The Grid and List product cards offer a **Wishlist** element, which shows the add to wishlist button on each card. With neither wishlist on, the builder says *Turn on Wishlist in Kalium → Settings → Shop.* The button is Kalium's own, and takes its labels from YITH's settings. See [Product Card](product-catalog/product-card.md).
* **Product page.** YITH's own button prints through WooCommerce's hooks, so it keeps its place in **Product Page Layout**, beside the element it sits next to.
* **Icons.** Where YITH's button uses its heart icons, Kalium shows its own heart icons instead.

***

### Swatch plugins

Kalium shows a variable product's options as buttons, colors and images while **Swatches** is on in **Kalium** -> **Settings** -> **Shop**. It doesn't check for a swatches plugin, so turn **Swatches** off to use one. Products then show only the plugin's swatches. See [Swatches](general-settings/swatches.md).

***

### Compare plugins

Kalium has a product comparison of its own, off until you turn on **Compare** in **Kalium** -> **Settings** -> **Shop**. It doesn't check for a compare plugin, so leave **Compare** off to use one. See [Compare](general-settings/compare.md).

***

### Size guide plugins

Kalium has size guides of its own, off until you turn on **Size Guide** in **Kalium** -> **Settings** -> **Shop**. It doesn't check for a size guide plugin, so leave **Size Guide** off to use one. To move to Kalium's, turn **Size Guide** on, make the plugin's charts as guides, then deactivate the plugin. See [Size Guide](general-settings/size-guide.md).

***

### Common questions

<details>

<summary>A plugin's button disappeared from the product page after I removed an element.</summary>

The button sat next to that element. Show the element again, or add a **WooCommerce Hook** for the plugin's hook where the button should go.

</details>

<details>

<summary>A plugin's output shows twice, or in the wrong place.</summary>

Check the layout for a **WooCommerce Hook** of that hook, and for a **Section** or **Text** element that shows the same thing.

</details>

<details>

<summary>A plugin's checkout fields don't show.</summary>

They show inside **Billing Details** or **Shipping Details**, which show only inside the **Checkout Form**. If the plugin works only with WooCommerce's Checkout block, turn off the **Checkout Page**'s **Layout Builder** and keep the block on the page.

</details>

{% content-ref url="../../troubleshooting/plugin-conflicts.md" %}
[plugin-conflicts.md](../../troubleshooting/plugin-conflicts.md)
{% endcontent-ref %}
