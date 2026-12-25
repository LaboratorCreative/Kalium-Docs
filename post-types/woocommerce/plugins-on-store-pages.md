---
description: Where a plugin's buttons, fields and badges go when a builder layout prints a store page, and how to bring back one that's missing.
---

# Plugins on Store Pages

Many plugins add to the store's pages: a delivery date picker, a trust badge, an extra checkout field. They do it through WooCommerce's hooks, named spots in a page where plugins can print. Kalium's layouts keep those spots, so most plugins need nothing from you.

### Where plugin output goes

In a layout, a plugin's output stays beside the piece it sat next to on WooCommerce's own page, and moves with it. What a plugin adds after the add to cart form stands after the **Add to Cart** element, wherever you put that element.

{% hint style="warning" %}
Screenshot needed: open a product on a site with a plugin that prints under the add to cart button (a payment badge, for example), with WooCommerce -> Product Page open in the Customizer. Show: the plugin's output under Add to Cart in the preview, and the Add to Cart element highlighted in the dock. Caption: "Plugin output stays beside the element it follows".
{% endhint %}

Some elements hold their hooks whole, so what plugins add there always shows inside the element:

| Element | What shows inside it |
| --- | --- |
| **Cart Table** | What plugins add to the cart's table, above, inside and below it |
| **Cart Totals** | What plugins add to the totals and the button to the checkout |
| **Billing Details** and **Shipping Details** | What plugins add to the billing and shipping fields, extra checkout fields included |
| **Order Review** | What plugins add to the order review, payment methods included |
| **Account Navigation** and **Account Content** | What plugins add to the account's navigation and pages |
| **Login/Register Form** | What plugins add to the login and register forms |

Every hook of the page still runs once, in WooCommerce's order, so a plugin's code works as it does on WooCommerce's page. Only what it prints depends on the layout.

### The WooCommerce Hook element

**WooCommerce Hook** shows the rest of one hook: what plugins add at its end, and whatever of the hook has no element beside it in the layout. Add one where a plugin's output belongs:

1. Open the page's layout, for example **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. Add a **WooCommerce Hook** element where the output should show.
3. In **Hook**, pick the hook the plugin uses. The list names each hook as WooCommerce does, such as `woocommerce_before_cart`, under a title such as **Before Cart**. The plugin's documentation usually names its hook.
4. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: open WooCommerce -> Product Page, add a WooCommerce Hook element and open its Hook dropdown. Show: the element's settings with the list of hooks open, cropped to the sidebar. Caption: "The WooCommerce Hook element and its list of hooks".
{% endhint %}

To take a plugin's output off a page, hide the **WooCommerce Hook** that shows it with **Hide** in its settings.

| Layout | Hooks in **Hook** | Templates that hold one |
| --- | --- | --- |
| **Catalog Layout** | 7, from **Before Main Content** to **Shop Sidebar** | Both, for **Shop Heading**, above **Notices** and the products |
| **Product Page Layout** | 8, from **Before Main Content** to **Shop Sidebar** | All four, for **Product Summary**, at the end of the summary |
| **Cart Layout** | 4: **Before Cart**, **Before Cart Collaterals**, **Cart Collaterals**, **After Cart** | None |
| **Empty Cart Layout** | 1: **Cart Is Empty** | None |
| **Checkout Layout** | 7, from **Before Checkout Form** to **After Checkout Form** | None |
| **Thank You Layout** | 2: **Before Thank You**, **Thank You** | None |

**Account Layout** and **Login/Register Layout** offer no **WooCommerce Hook**: what plugins add there shows inside their elements.

### When a plugin's output is missing

The causes, most likely first:

1. You removed or hid the element the output sat next to. Show the element again, or add a **WooCommerce Hook** for the plugin's hook where the output should go.
2. The plugin prints before or after the page's main content, or in WooCommerce's own sidebar. On the Product Catalog and the Product Page no template holds a Hook for these, so add a **WooCommerce Hook** for **Before Main Content**, **After Main Content** or **Shop Sidebar**.
3. The plugin's shortcode or block is in the Cart, Checkout or My Account page itself. The layout shows in place of the page's content. Move a shortcode into a **Text** element of the layout, and a block into a Section template part placed with a **Section** element. See [Inserting a Section](../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).
4. The plugin works only with WooCommerce's Cart or Checkout block. The layouts run WooCommerce's classic cart and checkout, so turn that page's **Layout Builder** off and keep the block on the page.
5. The plugin removes one of WooCommerce's own pieces. The element that stands for the piece then shows nothing: a plugin that removes the product's price leaves **Product Price** empty. That's the plugin working as intended.

When nothing else works on a cart, checkout or account page, turn its **Layout Builder** off. The page then shows as WooCommerce prints it, with every plugin in its usual place. See [How the store's pages are laid out](README.md#the-layout-builder-switch).

A template a plugin loads from its own folder still loads, and the page then shows as it does with **Layout Builder** off. Inside WooCommerce's `[product_page]` shortcode, what plugins add around a product's page doesn't show.

### Plugins for something Kalium has

Kalium has a wishlist, swatches, product comparison and size guides of its own, each behind a switch in **Kalium** -> **Settings** -> **Shop**. It doesn't check for a plugin that does the same, so leave a feature's switch off to use a plugin for it.

| Feature | With a plugin |
| --- | --- |
| [Wishlist](general-settings/wishlist.md) | While **Wishlist** is off, the wishlist is YITH WooCommerce Wishlist's: the product cards' **Wishlist** element shows its button, and YITH prints its own on the product page. While **Wishlist** is on, Kalium's buttons and list take YITH's place. YITH's shortcodes and its own wishlist page keep working |
| [Swatches](general-settings/swatches.md) | Turn **Swatches** off. Products then show only the plugin's swatches |
| [Compare](general-settings/compare.md) | Leave **Compare** off |
| [Size Guide](general-settings/size-guide.md) | A size guide plugin, such as createIT's Size Guide, keeps showing its own link, so leave **Size Guide** off or products show two. To move to Kalium's, turn it on, make the plugin's charts as guides, then deactivate the plugin |

Badges have no switch. With YITH WooCommerce Badge Management active, its badges show in place of Kalium's. See [Product Badges](general-settings/product-badges.md).

If a plugin breaks a page instead of going missing from it, see [Plugin Problems and Conflicts](../../troubleshooting/plugin-conflicts.md).
