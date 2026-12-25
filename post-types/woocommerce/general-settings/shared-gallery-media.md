---
description: >-
  Add an image or a video once, such as your shipping or warranty details, and
  show it in the gallery of every product it's for.
---

# Shared Gallery Media

Many stores repeat the same picture in one product gallery after another: shipping, warranty, materials, how it's made. With **Shared Gallery Media** you add it once and pick its products, and it shows in their galleries next to their own images. Nothing is added to the products themselves, so you change or remove it in one place.

{% hint style="warning" %}
Screenshot needed: add an image entry named Shipping in General Settings -> Shared Gallery Media, with Position set to Last, and open a product that has three images of its own. Show: the product page's gallery with the shared image as its last thumbnail, and the Customizer's sidebar with the entry in the list. Caption: "A shared image, last in a product's gallery".
{% endhint %}

### Add an image or a video

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Shared Gallery Media**. Click **Show Page in Preview**, the eye icon in the section's title bar, to see a product.
2. Click **Add Media**, then pick **Image** or **Video**.
3. Choose the file, or paste the video's link.
4. Click **Publish**.

It now shows last in the gallery of every product. To change that, set its **Position** and its **Display Conditions**.

There's no switch to turn on: with an empty list, the galleries show the products' own images and videos. Shared videos don't need [Product Videos](product-videos.md) on either.

{% hint style="warning" %}
Screenshot needed: in General Settings -> Shared Gallery Media, click Add Media. Show: the section with the Add Media button and its two choices, Image and Video, above a list with one entry and its eye icon. Caption: "WooCommerce -> General Settings -> Shared Gallery Media".
{% endhint %}

### Options

{% tabs %}
{% tab title="Image" %}
* **Label**: a name for the entry in the list, such as *Shipping*. Visitors never see it. When empty, the list shows the image's title.
* **Image**: the picture, from the Media Library.
* **Link**: a page the image opens, such as your shipping policy. A click then opens the page instead of zooming or enlarging the image. The **Enlarge Icon** still enlarges it.
* **Open in New Tab** (shown once there's a **Link**).
* **Position** and **Item Number**: see [Where it shows in the gallery](#where-it-shows-in-the-gallery).
{% endtab %}

{% tab title="Video" %}
* **Label**: a name for the entry in the list. Visitors never see it. When empty, the list shows the video's title or link.
* **Source**: **Media Library** (the default), for a file such as an MP4, or **YouTube or Vimeo**.
* **Video**, for **Media Library**: the file. The picture before it plays is the video's **Featured image**, set in **Media** -> **Library** under **Edit more details**. Without one, visitors see its first frame.
* **Link**, for **YouTube or Vimeo**: the address of one video, which has to be public and allow embedding. Its picture is copied to your Media Library when you publish.
* **Position** and **Item Number**: see [Where it shows in the gallery](#where-it-shows-in-the-gallery).

Shared videos play as a product's own do. See [How a video plays](product-videos.md#how-a-video-plays).
{% endtab %}
{% endtabs %}

To take an entry out of the galleries and keep it in the list, click the eye beside it.

### Pick its products

Without conditions, an entry shows on every product. To show it on some:

1. Click the entry in the list, then open its **Display Conditions** section.
2. Click **Add Condition**.
3. Set the condition:

| Products | Condition |
| --- | --- |
| A category's, a tag's or a brand's | **Current Product** -> **Has** -> **Category**, **Tag** or **Brand** |
| Every product but a category's | **Current Product** -> **Has Not** -> **Category** |
| Products on sale | **Current Product** -> **Is** -> **On Sale** |
| Products you choose | **Singular Content** -> **Is** -> **Custom Post Type Single** -> **Products**, then the products |

**WooCommerce** -> **Product Category Archive** is the page that lists a category, so it matches none of the category's products. See [Display Conditions](../../../builder/display-conditions.md) for building a rule.

{% hint style="warning" %}
Screenshot needed: click an entry in the Shared Gallery Media list and open its Advanced tab, with one condition added: Current Product -> Has -> Category -> a category. Show: the entry's Advanced tab with the Display Conditions section and the condition's three fields. Caption: "An entry shown on one category's products".
{% endhint %}

### Where it shows in the gallery

* **Position** set to **Last** (the default) puts it after the product's own images and videos.
* **After Item** puts it after the one you set in **Item Number**, which counts the product's own images and videos. After item 1 is right after the main image.

In a gallery with fewer items than the number, it goes last. When several entries have the same place, they keep the order of the list, so drag them to reorder them.

* The product's own first item always stays first.
* A product with no image or video of its own shows its placeholder, without shared media.
* **Max Items** in the **Product Gallery** element limits the product's own items. Shared media comes on top of it.
* An image or a video the product already has in its gallery is left out, so nothing shows twice.
* When a shopper picks a variation, the product's images change and shared media stays.
* Shared media shows in the product page's gallery alone. Product cards don't show it, and search engines and social networks still get the product's own images.

The gallery's own options are on [Product Gallery](../product-gallery.md).
