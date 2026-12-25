---
description: Turn the store into a catalog without buying, hide prices, and set what the shop and category pages list and in which order.
---

# Catalog Options

Catalog Options holds five settings that apply to every page of the [Product Catalog](../product-catalog/README.md), whichever view it shows. Open it in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Catalog Options**.

{% hint style="warning" %}
Screenshot needed: open Appearance -> Customize -> WooCommerce -> General Settings -> Catalog Options and turn Catalog Mode on. Show: the section with Catalog Mode, Hide Prices, Shop page display, Category display and Default product sorting, and the shop in the preview without add to cart buttons. Caption: "WooCommerce -> General Settings -> Catalog Options".
{% endhint %}

### Catalog Mode

**Catalog Mode** lets customers browse your products without buying them. Off by default.

1. Turn on **Catalog Mode**.
2. Optional: turn on **Hide Prices**, which shows once **Catalog Mode** is on.
3. Click **Publish**.

While it's on:

* The add to cart buttons and forms are gone from the product cards and the product page, and the [Buy Now](buy-now.md) button with them.
* The cart and checkout pages send visitors to the shop page.
* With **Hide Prices** on, no product shows a price anywhere on the site.

The [Compare](compare.md) button and a product's [size guide](size-guide.md) still show.

### What the shop lists

These three are WooCommerce's own:

* **Shop page display**: **Show products**, **Show categories** or **Show categories & products**.
* **Category display**: **Show products**, **Show subcategories** or **Show subcategories & products**.
* **Default product sorting**: the order products start in, **Default sorting (custom ordering + name)** unless you change it.

Categories show in the [Category Card](../product-catalog/category-card.md).

A catalog layout can go its own way on both. Its **Product Categories** element follows the two display settings while its **Show** is **Auto**, and its **Query** follows the sorting while its **Order By** is **Default**. See [Product Catalog](../product-catalog/README.md#products-loop).
