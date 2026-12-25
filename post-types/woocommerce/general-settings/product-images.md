---
description: The sizes WooCommerce saves your product images at, and the shape of the images in product lists.
---

# Product Images

Product Images sets the sizes WooCommerce saves your product images at. The three settings are WooCommerce's own. Open them in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Product Images**.

<figure><img src="../../../.gitbook/assets/product-images-section.png" alt="The Product Images section with Main image width, Thumbnail width and Thumbnail cropping, and the shop in the preview"><figcaption><p>WooCommerce -> General Settings -> Product Images</p></figcaption></figure>

| Setting | What it sizes |
| --- | --- |
| **Main image width** | The images of the [Product Gallery](../product-gallery.md) on product pages. They're never cropped. |
| **Thumbnail width** | The images in lists of products: the product cards in the catalog, **Related Products**, **Upsells**, **Cross-sells** and WooCommerce's product shortcodes. |
| **Thumbnail cropping** | The shape of those thumbnails: **1:1** (a square), **Custom** (an aspect ratio you enter) or **Uncropped** (each image keeps its own shape, so the cards' images can differ in height). |

{% hint style="warning" %}
A new size doesn't reach images you've already uploaded right away. WooCommerce says under the section's title whether it regenerates them after you publish. If it doesn't, regenerate your thumbnails from WooCommerce's tools or with a plugin such as Regenerate Thumbnails.
{% endhint %}

An image that was uploaded smaller than the width you set stays blurry whatever the setting.

The small thumbnails beside a product's gallery are 220px wide. They have no setting.

How the images are shown is set where they show: the gallery's type, zoom and lightbox in [Product Gallery](../product-gallery.md), a card's image and its second image on hover in [Product Card Elements](../product-catalog/product-card-elements.md#image), and a category's image in [Category Card](../product-catalog/category-card.md).
