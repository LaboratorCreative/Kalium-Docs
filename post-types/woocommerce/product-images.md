---
description: >-
  The sizes WooCommerce saves your product images at, opened from General
  Settings, and where Kalium's own image settings live.
---

# Product Images

**Product Images** sets the sizes WooCommerce saves your product images at. This page covers where to find it, its three settings, and which Kalium settings decide how those images are shown.

### Open Product Images

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Click **General Settings**.
3. Click **Product Images**.

<figure><img src="../../.gitbook/assets/product-images-section.png" alt="The Product Images section with Main image width, Thumbnail width and Thumbnail cropping, and the shop in the preview"><figcaption><p>WooCommerce -> General Settings -> Product Images</p></figcaption></figure>

{% hint style="info" %}
**This section comes from WooCommerce itself, not Kalium.** It decides the sizes WordPress generates for your product images. How those images are then shown, the gallery type and the card's layout and hover, is set in Kalium's layouts and cards (see [Where Kalium's own image settings live](#where-kaliums-own-image-settings-live)).
{% endhint %}

{% hint style="warning" %}
**Changing these settings doesn't resize images you've already uploaded right away.** WooCommerce says under the section's title whether it regenerates them by itself after you publish. If it doesn't, regenerate your thumbnails from WooCommerce's tools or with a plugin such as Regenerate Thumbnails, or nothing visibly changes.
{% endhint %}

***

### Main image width

The width of the main images on product pages. These images are never cropped. The **Product Gallery** shows its images at this size, and a **Carousel** gallery's **Item Max Width** starts at this width.

### Thumbnail width

The width of product images in lists of products: the product cards in the catalog, **Related Products**, **Upsells**, **Cross-sells** and WooCommerce's product shortcodes.

### Thumbnail cropping

The shape of those thumbnails:

* **1:1**: crops images into a square, so every card has the same image height.
* **Custom**: crops images to an aspect ratio you enter.
* **Uncropped**: keeps the aspect ratio each image was uploaded in, so thumbnail heights can vary.

{% hint style="info" %}
**1:1 is the safest choice for most shops.** Uncropped looks fine when every product photo is shot the same way. When they differ, a grid of mixed portrait and landscape images has uneven rows.
{% endhint %}

The thumbnails beside a **Product Gallery** are WooCommerce's gallery thumbnail size, which Kalium sets to 220px wide. It isn't a setting here.

***

### Where Kalium's own image settings live

To change how product images are shown rather than the size they're saved at:

| To change | Go to |
| --- | --- |
| The gallery type on a product page, its thumbnails, zoom and lightbox | The **Product Gallery** element in **WooCommerce** -> **Product Page**. See [Product Gallery](product-page.md#product-gallery) |
| The badge on the product page's gallery | The gallery's **Sale Badge**, in the same element |
| The image inside a product card, a second image or a gallery on hover | The **Image** element of **WooCommerce** -> **Product Catalog** -> **Grid Product Card** or **List Product Card**. See [Product Card](product-catalog/product-card.md#image) |
| A category's image and its size | The **Category Image** element of **WooCommerce** -> **Product Catalog** -> **Category Card**, which has its own **Image Size**. See [Category Card](product-catalog/category-card.md#category-image) |
| The image in product navigation | The **Product Navigation** element in **WooCommerce** -> **Product Page**. See [Product Navigation](product-page.md#product-navigation) |

{% content-ref url="product-page.md" %}
[product-page.md](product-page.md)
{% endcontent-ref %}

{% content-ref url="product-catalog/product-card.md" %}
[product-card.md](product-catalog/product-card.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>I changed a setting and nothing happened.</summary>

Regenerate your thumbnails. Existing images keep the sizes they were saved at.

</details>

<details>

<summary>My product images are blurry.</summary>

Raise **Main image width** or **Thumbnail width**, then regenerate thumbnails. If the original upload is small, no setting will help.

</details>

<details>

<summary>Images look stretched or oddly cropped.</summary>

That's **Thumbnail cropping**. Try **1:1** for consistency, or **Uncropped** to stop cropping entirely.

</details>

{% content-ref url="../../troubleshooting/image-problems.md" %}
[image-problems.md](../../troubleshooting/image-problems.md)
{% endcontent-ref %}
