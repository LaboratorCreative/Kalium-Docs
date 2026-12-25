---
description: Choose how a product's images and videos show on its page, as a slider with thumbnails, a grid or a carousel, with zoom, a lightbox and the sale badge.
---

# Product Gallery

The **Product Gallery** element shows a product's images and videos on its page. Its **Type** sets the arrangement, from a slider with thumbnails to a grid or a carousel.

To open it, go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page** and click the cog beside **Product Gallery** in the dock. The preview shows a product that has gallery images, so try each type.

### Type

**Thumbnails Bottom** is the default.

| Type | Layout |
| --- | --- |
| **Thumbnails Bottom** | A slider with thumbnails below it |
| **Thumbnails Right** | A slider with thumbnails on its right |
| **Thumbnails Left** | A slider with thumbnails on its left |
| **Grid 1** to **Grid 4** | The images in a grid, each in its own arrangement |
| **Simple** | A slider without thumbnails |
| **Carousel** | Several images side by side, sliding |

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-bottom.jpg" alt="" width="375"><figcaption><p>Thumbnails Bottom</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-left.jpg" alt="" width="375"><figcaption><p>Thumbnails Left</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-right.jpg" alt="" width="375"><figcaption><p>Thumbnails Right</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-1.jpg" alt="" width="375"><figcaption><p>Grid 1</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-2.jpg" alt="" width="375"><figcaption><p>Grid 2</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-3.jpg" alt="" width="375"><figcaption><p>Grid 3</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-4.jpg" alt="" width="375"><figcaption><p>Grid 4</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-simple.jpg" alt="" width="375"><figcaption><p>Simple</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-carousel.jpg" alt="" width="375"><figcaption><p>Carousel</p></figcaption></figure></div>

### Options

The type you pick decides which of these show.

| Section | Option | What it sets |
| --- | --- | --- |
| **Layout** | **Gap** (per device) | The space between images, 30px when empty. Every type but **Simple** |
| | **Max Items** | 1 to 6. Empty shows all |
| | **Item Max Width** (per device) | For **Carousel**: the widest a slide can be. It starts at WooCommerce's **Main image width** |
| **Thumbnails** | **Carousel Thumbnails** | The thumbnails slide. On by default |
| | **Auto Thumbnails Per View** | For **Thumbnails Right** and **Thumbnails Left**: the thumbnails keep their own height instead of a set number |
| | **Thumbnails Per View** (per device) | 2 to 6, 4 when empty |
| **Grid** | **Stretch** | The grid reaches the edge of the window |
| | **Carousel on Mobile** | The grid turns into a slider on phones. On by default |
| **Slider** | **Auto Play** | For the slider types: the seconds each image shows, 5 by default. 0 turns it off |
| | **Navigation** | **Arrows** (ticked by default) and **Dots** |
| | **Animation** | **Slide** (the default) or **Fade**. Every slider type but **Carousel** |
| **Content** | **Enlarge Icon** | Opens the image in a lightbox. On by default |
| | **Mouse/Touch Behavior** | What the pointer or a tap does on the image: **Zoom** (the default), **Lightbox** or **None** |
| | **Video Playback** | How product videos play: **Player** (the default) or **Silent Loop**. See [Product Videos](general-settings/product-videos.md) |

The **Slider** section also applies to a grid on phones.

### Sale Badge

**Sale Badge**, listed inside the gallery in the dock, is the product's sale, featured, out of stock or backorder badge. It can have a style, a corner and an offset of its own, and **Hide** in its settings leaves it out of the gallery. See [Product Badges](general-settings/product-badges.md).

Beside thumbnails, the badge sits in the main image's corner. In the other gallery types it sits in the corner of the whole gallery.

### What the gallery shows

* The product's image and its gallery images, set in the product's editor.
* Its videos, once **Product Videos** is on. See [Product Videos](general-settings/product-videos.md).
* An image or video you add once for many products, such as your shipping details. See [Shared Gallery Media](general-settings/shared-gallery-media.md).

When a customer picks a variation that has an image of its own, that image takes the place of the gallery's first image. A variation with several images of its own replaces all of the product's images. Videos and shared media keep their places, and the product's images come back when the selection is cleared.

The images are saved at WooCommerce's **Main image width**, and the thumbnails beside them are 220px wide. See [Product Images](general-settings/product-images.md).

A product page built with Elementor's own product widgets shows WooCommerce's gallery, without these options.

Next, the rest of the page's elements:

{% content-ref url="product-page-elements.md" %}
[product-page-elements.md](product-page-elements.md)
{% endcontent-ref %}
