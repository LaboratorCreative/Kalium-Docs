---
description: Where the options for the whole store are, and the six switches that turn Kalium's shop features on.
---

# General Settings

The options that apply across the store are in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**. Six of the store's features are optional, and you turn them on in **Kalium** -> **Settings** -> **Shop**.

<figure><img src="../../../.gitbook/assets/general-settings-sections.png" alt="The General Settings section listing Product Images, Product Badge, Swatches, Wishlist, Compare, Size Guide, Mini Cart, Free Shipping Bar, Checkout and Store Notice"><figcaption><p>Appearance -> Customize -> WooCommerce -> General Settings</p></figcaption></figure>

{% hint style="warning" %}
Screenshot needed: open Appearance -> Customize -> WooCommerce -> General Settings, with the Free Shipping Bar switch on. Show: the whole section with its four group headings (Store, Product, Shopping Tools, Cart & Checkout) and every row under them, cropped to the Customizer's sidebar. It replaces the figure above, which shows the list before it had groups. Caption: "Appearance -> Customize -> WooCommerce -> General Settings".
{% endhint %}

### The Customizer's sections

| Group | Section | What it sets |
| --- | --- | --- |
| **Store** | [**Catalog Options**](catalog-options.md) | **Catalog Mode**, and WooCommerce's display and sorting options for the shop |
| | [**Product Images**](product-images.md) | The sizes WooCommerce saves product images at |
| | [**Store Notice**](store-notice.md) | A message shown across the store |
| **Product** | [**Product Badge**](product-badges.md) | The Sale, Featured, Out of Stock and Backorder badges |
| | [**Swatches**](swatches.md) | A variable product's options as buttons, colors and images |
| | [**Quantity**](#quantity) | The look of the quantity field |
| | [**Size Guide**](size-guide.md) | Where a product's size guide opens, and how it looks |
| | [**Shared Gallery Media**](shared-gallery-media.md) | Images and videos shown in the gallery of many products |
| **Shopping Tools** | [**Wishlist**](wishlist.md) | The wishlist button's icons and colors |
| | [**Compare**](compare.md) | The Compare button, the comparison's rows and the bar's colors |
| **Cart & Checkout** | [**Mini Cart**](mini-cart.md) | The cart that opens from the header, as a drawer or a popup |
| | [**Free Shipping Bar**](free-shipping-bar.md) | A switch for the bar, with an arrow that opens its messages and colors |
| | **Checkout** | The [Checkout Steps](checkout-steps.md) options, then WooCommerce's own fields for the [Checkout](../checkout.md) |

[Buy Now](buy-now.md) and [Product Videos](product-videos.md) have no section here. Their options are on the product page's **Add to Cart** and **Product Gallery** elements.

### Turn shop features on

Go to **Kalium** -> **Settings** -> **Shop** and turn a feature's switch on. The section shows while WooCommerce is active, and a change saves as you make it.

<figure><img src="../../../.gitbook/assets/product-videos-settings.png" alt="The Shop settings with the Product Videos switch on, below Wishlist, Compare, Swatches, Size Guide and Buy Now"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

| Switch | Starts | What it turns on |
| --- | --- | --- |
| [**Wishlist**](wishlist.md) | Off | The wishlist button, the **Wishlist Page**, and the wishlist's block, shortcode and elements |
| [**Compare**](compare.md) | Off | The Compare button, the bar that holds the marked products, and the comparison |
| [**Swatches**](swatches.md) | On | Buttons, colors and images in place of a variable product's dropdowns |
| [**Size Guide**](size-guide.md) | Off | The **Size Guide** link on product pages. It also needs **Template Parts** on, in **Kalium** -> **Settings** -> **Template Parts** |
| [**Buy Now**](buy-now.md) | Off | A second button beside **Add to Cart** that goes straight to the checkout |
| [**Product Videos**](product-videos.md) | Off | Videos in a product's gallery, and the links that add them in the product editor |

**Wishlist**, **Compare** and **Buy Now** show options of their own once they're on. Each feature's page lists them.

While a feature is off, its Customizer section asks you to turn it on, and the builder grays out its elements with the same note, such as *Turn on Wishlist in Kalium → Settings → Shop.* An element already in a layout stays there and shows nothing on the site until the feature is back on.

{% hint style="info" %}
Coming from Kalium 4? An updated site starts with **Swatches** off, so its products keep their dropdowns until you turn it on. See [What Changes in Kalium 5](../../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
{% endhint %}

### Quantity

**Quantity** styles the quantity field on product pages, in the cart and in the mini cart.

* **Style**: **Classic** (the default) puts one frame around the number and its buttons. **Divided** adds a line between them, **Filled** is a colored field without a border, **Minimal** has round buttons and no frame, and **Native** is the browser's own number field.
* **Width**: the field's width on product pages, 120px by default. The cart and the mini cart keep a smaller field.
* **Border Radius**: when empty, it follows **Styling** -> **Forms** -> **Border Radius**. **Minimal** doesn't have it.
* **Field Background**, for **Filled**.
* **Plus and Minus**: the **Icon** and **Background** colors of the two buttons, **Normal** and **Hover**. **Native** doesn't have them.

On product pages the field is as tall as the **Add to cart** button beside it. A product with **Sold individually** checked has no field.

{% hint style="warning" %}
Screenshot needed: open a simple product's page five times in the Customizer, once for each Style of General Settings -> Quantity (Classic, Divided, Filled, Minimal, Native). Show: only the quantity field and the Add to cart button beside it, the five crops stacked or side by side in one image. Caption: "Classic, Divided, Filled, Minimal and Native".
{% endhint %}

Nothing in the Customizer goes live until you click **Publish**, so try a style and watch the preview. [Product Badges](product-badges.md) is a good section to start with.
