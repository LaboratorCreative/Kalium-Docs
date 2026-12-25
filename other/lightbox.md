---
description: >-
  Where Kalium's lightbox opens, how to turn it on in each place, and the
  options that set its look and controls.
---

# Lightbox

The lightbox opens an image or a video over the page, with arrows to move through the rest of the set. One group of settings styles it everywhere it opens.

{% hint style="warning" %}
Screenshot needed: on the site, open a gallery image in the lightbox with the Light color scheme and the thumbnails expanded. Show: the image, the counter at the top left, the toolbar buttons at the top right, the arrows and the thumbnail strip. Caption: "The lightbox, with its toolbar and thumbnails".
{% endhint %}

### Where the lightbox opens

Each place that can open the lightbox has its own setting for it:

| Where | How to turn it on |
| --- | --- |
| Blog posts, custom post types and their cards | Set the **Post Image** element's **Link** to **Lightbox**. In a list of posts, the arrows go through the list's images. See [Post Card](../post-types/blog/post-card.md). |
| Featured videos and sliders | Set their **Link** to **Lightbox** too. See [Featured Video and Slider](../post-types/post-features/featured-video-and-slider.md). |
| Portfolio | Give a project the **Lightbox** item type, covered in [Item Types](../post-types/portfolio/creating-a-portfolio-item/item-types.md). Project galleries open in it while **Lightbox** is on, as it is by default, in [Project Page](../post-types/portfolio/project-page.md). |
| Product gallery | The **Enlarge Icon**, on by default, opens it. Set **Mouse/Touch Behavior** to **Lightbox** to open it with a click on the image. See [Product Gallery](../post-types/woocommerce/product-gallery.md). |
| [WPBakery](page-builders/wpbakery.md) | In a **Single Image**, **Image Gallery** or **Image Carousel** element, choose **Open in theme default lightbox** as the click action. |
| [Elementor](page-builders/elementor.md) | In an **Image**, **Basic Gallery** or **Gallery** widget, set **Lightbox** to **Kalium Default**. |
| Greenshift | An **Image** block with its lightbox option on opens in Kalium's lightbox. |

### Lightbox options

Go to **Appearance** -> **Customize** -> **General** -> **Lightbox**.

<figure><img src="../.gitbook/assets/lightbox-settings-panel.png" alt="The Lightbox Settings section from Color Scheme and Blurred Backdrop Image through General Settings down to Main Image under Image Size"><figcaption><p>General -> Lightbox</p></figcaption></figure>

* **Color Scheme**: **Dark** or **Light**.
* **Blurred Backdrop Image**: fills the backdrop with a blurred copy of the image on show. Off by default.

#### General Settings

* **Captions**: shows an image's caption with it. On by default.
* **Fullscreen Toggle**: a toolbar button that opens the lightbox in full screen. On by default.
* **Download**: a toolbar button that downloads the image on show. Off by default.
* **Counter**: the number of the item on show and the total, at the top left. On by default.
* **Hide Controls Delay**: how many seconds the lightbox waits, with the visitor idle, before it hides its controls. Empty, it's 3.
* **Thumbnails**: a strip of thumbnails, with a toolbar button that shows or hides it. On by default. A lightbox that holds one item has no such button.
* **Collapsed** (shown while **Thumbnails** is on): starts with the strip hidden, until a visitor opens it. On by default.
* **Autoplay**: a slideshow that moves to the next item by itself. On by default, and the slideshow starts as the lightbox opens. In the product gallery it waits for the visitor to press play. Turn it off to let visitors move at their own pace.
* **Interval** (shown while **Autoplay** is on): the seconds each item stays. Empty, it's 5.
* **Zoom**: lets visitors zoom into an image, with a toolbar button for it. On by default.

#### Image Size

* **Main Image**: the size the lightbox loads. **Full Size** by default. A smaller size, such as **Large**, opens faster.
* **Thumbnail** (shown while **Thumbnails** is on): the size of the strip's images. **Thumbnail** by default.

#### Video Settings

* **Autoplay Videos**: starts a video as soon as its slide opens. On by default. It's separate from the **Autoplay Videos** of [Video and Audio](video-and-audio.md), which is for players on the page.

If a second lightbox opens over Kalium's, a lightbox plugin is handling the same images. See [Plugin Problems and Conflicts](../troubleshooting/plugin-conflicts.md).
