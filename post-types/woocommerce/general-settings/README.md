---
description: Store-wide options, including Catalog Mode, the mini cart, product badges, the free shipping bar, swatches, the quantity field, the wishlist, compare, size guides and the checkout steps.
---

# General Settings

General Settings holds the options that apply to the whole store, wherever a product, the cart or the checkout shows. Open it in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.

<figure><img src="../../../.gitbook/assets/general-settings-sections.png" alt="The General Settings section listing Product Images, Product Badge, Swatches, Wishlist, Compare, Size Guide, Mini Cart, Free Shipping Bar, Checkout and Store Notice"><figcaption><p>Appearance -> Customize -> WooCommerce -> General Settings</p></figcaption></figure>

The section lists its options in four groups:

| Group | Option | What it sets |
| --- | --- | --- |
| **Store** | [**Catalog Options**](#catalog-options) | **Catalog Mode**, then WooCommerce's own display and sorting options for the shop. |
| | [**Product Images**](../product-images.md) | WooCommerce's own section: the sizes it saves product images at. |
| | [**Store Notice**](../store-notice.md) | WooCommerce's own section: a message shown across the store. |
| **Product** | [**Product Badge**](product-badges.md) | The Sale, Featured, Out of Stock and Backorder badges on products. |
| | [**Swatches**](swatches.md) | How a variable product's options show: buttons, colors and images in place of dropdowns. |
| | [**Quantity**](#quantity) | The look of the quantity field on product pages, the cart and the mini cart. |
| | [**Size Guide**](size-guide.md) | Where a product's size guide opens, its width and colors, and where its link shows. |
| **Shopping Tools** | [**Wishlist**](wishlist.md) | The wishlist button's icons and colors, and what a click on a saved product does. |
| | [**Compare**](compare.md) | The compare button's icons and colors, the comparison's rows, and the compare bar's colors. |
| **Cart & Checkout** | [**Mini Cart**](mini-cart.md) | The cart that opens from the header's **Cart** element, as a drawer or a popup, and whether it opens after a product is added. |
| | [**Free Shipping Bar**](free-shipping-bar.md) | A switch that shows the free shipping progress bar. The arrow beside it opens the bar's messages and colors. |
| | [**Checkout**](#checkout) | The **Checkout Steps** options, then WooCommerce's own checkout fields and policy options. |

The [Buy Now](buy-now.md) button and [Product Videos](product-videos.md) have no section here. Both are turned on in **Kalium** -> **Settings** -> **Shop**. Buy Now's options are in the product page's **Add to Cart** element, and the videos' are in its **Product Gallery** element.

***

### Catalog Options

These apply to every page of the [Product Catalog](../product-catalog/README.md), whichever [catalog view](../product-catalog/README.md#catalog-views) it shows:

* **Catalog Mode**: lets customers browse but not buy. See [Catalog Mode](../product-catalog/README.md#catalog-mode).
* **Hide Prices**: hides the prices too. It shows while **Catalog Mode** is on.
* **Shop page display** and **Category display**: whether the shop page and the category pages show products, categories or both. The [Product Categories](../product-catalog/README.md#product-categories) element follows them while its **Show** is **Auto**.
* **Default product sorting**: the order products are listed in. The Products Loop follows it while its **Order By** is **Default**. See [Choose which products are listed](../product-catalog/README.md#choose-which-products-are-listed).

The last three are WooCommerce's own.

***

### Quantity

The look of the quantity field on product pages, the cart and the mini cart:

* **Style**:
  * **Classic**: one frame around the number, the plus and the minus. The default.
  * **Divided**: a line between the number and each button.
  * **Filled**: a colored field without a border.
  * **Minimal**: round buttons beside the number, without a frame.
  * **Native**: the browser's own number field, with its small arrows in place of the plus and minus. Each browser draws the arrows its own way.
* **Width**: the field's width on product pages, 120px by default. The cart and the mini cart keep a smaller field.
* **Border Radius**: rounds the field, and the plus and minus with it. Left empty, it follows **Styling** -> **Forms** -> **Border Radius**. **Minimal** doesn't have it, since its buttons are always round.
* **Field Background**: the color of a **Filled** field.
* **Plus and Minus**: the **Icon** and **Background** colors of the two buttons, **Normal** and on **Hover**. **Native** doesn't have them.

On product pages, the field is always as tall as the **Add to cart** button beside it.

***

### Checkout

The section opens with two options under the **Checkout Steps** heading:

* **Step Numbers**: numbers each step. On by default.
* **Type**: the look of every **Checkout Steps** element whose **Style** is **Global**: **Classic**, **Stepper**, **Progress Bar** or **Pills**. It shows while **Step Numbers** is on.

They apply wherever a cart or checkout layout places the **Checkout Steps** element. See [Checkout Steps](checkout-steps.md). WooCommerce's checkout fields and policy options follow.
