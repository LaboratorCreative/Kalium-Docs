---
description: >-
  Show videos in a product's gallery, next to its images, from your Media
  Library, YouTube or Vimeo.
---

# Product Videos

Kalium has product videos of its own, with no plugin. You add a video to a product's gallery, next to its images, and shoppers play it there, on the product's page. This page covers turning product videos on, adding one from the Media Library or from YouTube or Vimeo, the picture shown before it plays, the two ways it can play, and how the gallery treats it.

<figure><img src="../../../.gitbook/assets/product-videos-product-page.png" alt="A tote bag's product page: the gallery shows a close-up video of the bag with a round play button, and the video's thumbnail in the row below has a play mark"><figcaption><p>A video in a product's gallery</p></figcaption></figure>

***

### Turn on product videos

Product videos are off by default.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Product Videos**.

The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/product-videos-settings.png" alt="The Shop settings with the Product Videos switch on, below Wishlist, Compare, Swatches, Size Guide and Buy Now"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

With **Product Videos** off, no product shows its videos and the product editor doesn't offer them. They aren't lost: turn it back on and they show again.

***

### Add a video to a product

1. Edit the product and find its **Product gallery** box.
2. Add the video with one of the links below the images:
   * **Add product gallery videos**: pick one or more videos from the Media Library, or upload them, then click **Add to gallery**. Use MP4 files, which every browser plays.
   * **Add YouTube or Vimeo video**: paste the video's link in the field that opens. It's added as soon as you paste it.
3. Drag the video to its place among the images.
4. Click **Update**.

<div><figure><img src="../../../.gitbook/assets/product-videos-gallery-box.png" alt="The Product gallery box with five images and a video with a play mark, and three links below them: Add product gallery images, Add product gallery videos and Add YouTube or Vimeo video" width="280"><figcaption><p>A video among the images</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/product-videos-gallery-box-link.png" alt="The same box with a field in place of the last link, which reads Paste a YouTube or Vimeo link" width="280"><figcaption><p>Add YouTube or Vimeo video</p></figcaption></figure></div>

To take a video out, point at it and click the **x** on its corner, as you do with an image, then click **Update**. A file stays in your Media Library.

The **Product image** always comes first in the gallery, so a video can be second at the earliest.

#### YouTube and Vimeo links

* The link has to open one video. YouTube Shorts work too.
* The video has to be public and allow embedding. If it doesn't, the field says so and doesn't add it.
* If the video is deleted or made private later, the gallery leaves it out. It stays in the **Product gallery** box until you take it out.

***

### The picture before a video plays

Until a video plays, the gallery and its thumbnails show a picture of it with a play mark:

* **A file from the Media Library** shows its **Featured image**. To set it, open the video in **Media** -> **Library**, click **Edit more details** and choose the image under **Featured image**. Without one, visitors see the video's first frame.
* **A YouTube or Vimeo video** shows the picture it has there. Kalium copies it to your Media Library when you save the product.

{% hint style="info" %}
**Give your video files a featured image.** Without one, every visitor's browser downloads the start of the video, only to show its first frame.
{% endhint %}

***

### How a video plays

**Video Playback** sets how product videos play. It's an option of the product page's gallery:

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. In the builder, click the cog beside **Product Gallery**.
3. Open the **Content** section and choose a **Video Playback**.
4. Click **Publish**.

<figure><img src="../../../.gitbook/assets/product-videos-playback.png" alt="The Product Gallery element's Content tab with the Content section open: Enlarge Icon on, Mouse/Touch Behavior set to Zoom, and Video Playback with Player selected and Silent Loop beside it" width="296"><figcaption><p>Product Gallery -> Content</p></figcaption></figure>

* **Player** (the default): the video waits for a click, then plays in its place in the gallery, with sound and controls.
* **Silent Loop**: the video plays by itself while it's in view, without sound and on repeat. It has no controls: a click pauses it, and another click plays it again.

The player is the one set in [Video and Audio](../../../other/video-and-audio.md), except for Vimeo videos, which always play in Vimeo's own. **Autoplay Videos** and **Auto Repeat**, set there too, don't apply to product videos.

Visitors who ask their device for less motion or for data saving see the picture of a **Silent Loop**, which plays once they click it.

***

### Videos in the gallery

* **Every Type of gallery shows them**, sliders and grids alike. A video keeps its own shape, so in a grid there can be some space below it, next to a taller image.
* **In a slider, a video stops when the shopper moves on.** **Auto Play** waits while a video plays with sound, and goes on once it pauses or ends.
* **A Carousel with a video** goes back to its first item after the last one. With images alone, it goes round without an end.
* **A click on a video plays it**, whatever **Mouse/Touch Behavior** is set to. The **Enlarge Icon** opens it in the lightbox, along with the images.
* **Max Items** counts videos too.
* **When a shopper picks a variation**, the images change and the videos stay. A variation can't have videos of its own.
* **Product cards** show images only, on hover too.

#### When YouTube and Vimeo load

* With **Player**, a page loads nothing from YouTube or Vimeo until a visitor clicks the video. Its picture is the copy in your Media Library. If that copy is missing, the page shows the picture from YouTube or Vimeo itself, until you click **Update** on the product again.
* With **Silent Loop**, it loads the video once it's in view.
* The lightbox loads a video as soon as it shows the item beside it.

***

### Common questions

<details>

<summary>A video doesn't show in the gallery.</summary>

Check these, in order:

* **Product Videos** is on in **Kalium** -> **Settings** -> **Shop**.
* You clicked **Update** on the product after adding the video.
* **Max Items** in the **Product Gallery** element is high enough to reach it.
* A file is still in the Media Library, and a YouTube or Vimeo video is still public and allows embedding.
* The page isn't built with Elementor. A product page made there shows WooCommerce's gallery, without these videos.

</details>

<details>

<summary>My YouTube or Vimeo link isn't accepted.</summary>

The message below the field says why:

* *This link is not a video*: use the link that opens the video itself, not a channel's or a playlist's.
* *This video cannot be shown here*: the video is private or deleted, or its owner doesn't allow embedding. If the video is yours, change that in its settings on YouTube or Vimeo.

</details>

<details>

<summary>Can I use the same video on many products?</summary>

Yes. Add it to each product, or add it once in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Shared Gallery Media**, which shows it on every product or on the ones you choose.

</details>

<details>

<summary>WooCommerce has Product gallery videos. Do I need it?</summary>

No. It's an experimental feature of WooCommerce, in **WooCommerce** -> **Settings** -> **Advanced** -> **Features**, and separate from Kalium's. Videos added with it show in WooCommerce's own gallery, not in Kalium's.

</details>

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}
