---
description: Blurry, cropped, invisible or slow-loading images, and the image placeholder.
---

# Image Problems

This page covers images that look blurry, cropped or stretched, that load slowly, that stay hidden behind the placeholder, or that don't load at all. Most come down to three things: **which saved size is loaded**, **the aspect ratio**, and **thumbnails that were never regenerated** after a size changed.

{% hint style="warning" %}
**Changing the dimensions of an image size doesn't resize images you've already uploaded.** That covers **Settings** -> **Media** in WordPress, WooCommerce's [Product Images](../post-types/woocommerce/product-images.md) and **JPEG Image Quality**. Regenerate your thumbnails afterwards, with a plugin such as Regenerate Thumbnails, or nothing visibly changes.

Picking another **Image Size** or **Aspect Ratio** on an element needs no regeneration. The sizes already exist, and the ratio is cropped in the browser.
{% endhint %}

***

### Images are blurry

The area shows an image larger than the file it loads.

**Each area picks its own Image Size.** Find the one for the area you're looking at:

| Area | Where its Image Size is |
| --- | --- |
| Blog, custom post type and search result cards | The card's **Post Image** element. See [Post Card](../post-types/blog/post-card.md#post-image) |
| An image placed in a layout, header or footer | The **Image** element. See [Elements](../builder/elements.md#image) |
| Portfolio items | **Portfolio Page** -> **Featured Image**. See [Portfolio Page](../post-types/portfolio/portfolio-page.md) |
| A project's gallery | **Project Page**. See [Project Page](../post-types/portfolio/project-page.md) |
| Products and the product gallery | WooCommerce's **Main image width** and **Thumbnail width**. See [Product Images](../post-types/woocommerce/product-images.md) |
| The lightbox | **Appearance** -> **Customize** -> **General** -> **Lightbox Settings** -> **Main Image** |

**The fix:**

1. Open the setting for that area.
2. Pick a larger **Image Size**, for example **Large** in place of **Medium**.
3. Click **Publish**.
4. If the original upload is small, replace it with a larger image. No setting can add detail the file doesn't have.

Retina screens show blur that a standard screen hides, so test on the device that showed the problem.

***

### Images are cropped oddly, stretched, or the wrong shape

That's **Aspect Ratio**, not **Image Size**. It sits beside **Image Size** on the same element, and it's set **per device**.

* **Original** stops cropping and lets each image keep its own shape.
* **A ratio**, such as **Square - 1:1** or **Wide - 16:9**, crops every image to the same shape, which usually looks tidier in a grid. **Custom** takes a ratio of your own.

Check tablet and mobile separately. A ratio that works on desktop can crop badly on a phone.

For products, the shape of the thumbnails is WooCommerce's **Thumbnail cropping**. See [Product Images](../post-types/woocommerce/product-images.md#thumbnail-cropping).

{% content-ref url="../other/responsive-settings.md" %}
[responsive-settings.md](../other/responsive-settings.md)
{% endcontent-ref %}

***

### Pages with many images load slowly

The page is loading files much larger than it shows.

**Check first:**

1. **Is an Image Size set to Full Size?** **Full Size** loads the original upload. Pick **Large** or smaller unless the image fills the screen.
2. **Is it a Custom Image Size?** A **Custom Size** such as `600x400` doesn't create a new file. WordPress loads the smallest saved size of the same shape that's at least that large, and the full image when none matches. Pick one of the listed sizes instead, and set **Aspect Ratio** to crop it.
3. **Is the lightbox loading originals?** In **Appearance** -> **Customize** -> **General** -> **Lightbox Settings**, set **Main Image** to **Large** in place of **Full Size**. A photo straight from a phone can be several megabytes, and the quality loss is rarely visible on screen.

Images below the first screen load only as the visitor scrolls to them. That's WordPress's lazy loading, and it's intended.

{% content-ref url="../other/lightbox.md" %}
[lightbox.md](../other/lightbox.md)
{% endcontent-ref %}

***

### Images stay hidden behind the placeholder

The placeholder color or loading animation shows, and the image never appears, or appears only after you scroll or click.

Kalium keeps each image hidden until its script marks the image as loaded, then fades it in. If the script doesn't run, the image stays hidden.

**Check first:**

1. **Is an optimization plugin delaying JavaScript?** "Delay JavaScript execution" and similar settings hold every script until the visitor interacts with the page. Turn it off, or exclude the theme's scripts in `wp-content/themes/kalium/assets/js/`.
2. **Is there a JavaScript error?** Open the browser console. An error earlier on the page can stop the theme's scripts.
3. **Clear all caches**, including your CDN, after changing either.

{% content-ref url="plugin-conflicts.md" %}
[plugin-conflicts.md](plugin-conflicts.md)
{% endcontent-ref %}

***

### Blurred Preview shows a plain color

**Blurred Preview**, in **Appearance** -> **Customize** -> **General** -> **Image Placeholder** -> **Style** -> **Background**, shows a blurred copy of each image while it loads. When no preview can be made, the placeholder shows the **Custom Background** alone.

**Check first:**

1. **Is the image from the Media Library?** Previews are made only for images uploaded to WordPress, not for images linked from elsewhere.
2. **Can your server write WebP?** Each preview is a tiny WebP image, made by WordPress's image library (GD or Imagick). If the library can't write WebP on your server, no previews are made. **Tools** -> **Site Health** -> **Info** -> **Media Handling** shows which library your server uses. Ask your host to enable WebP support for it.
3. **Has the image been viewed yet?** A preview is made when an image is uploaded, or on its first view for images uploaded earlier. That first view can be slower.

**Dominant Color** works the same way: it reads each Media Library image once, saves its main color, and shows it from then on.

{% content-ref url="../other/image-placeholder.md" %}
[image-placeholder.md](../other/image-placeholder.md)
{% endcontent-ref %}

***

### Image quality looks worse than the file I uploaded

WordPress recompresses JPEG uploads. Kalium lets you control how much.

1. Go to **Kalium** -> **Settings** -> **Performance**.
2. Under **Images**, raise **JPEG Image Quality**. It saves as soon as you change it.
3. Regenerate your thumbnails.

The setting applies only to new uploads and regenerated sizes, which is why the last step matters.

{% content-ref url="../other/performance.md" %}
[performance.md](../other/performance.md)
{% endcontent-ref %}

***

### Images fill the whole column instead of their set size

**Image Size** picks which file loads. It doesn't set how wide the image shows: an image fills the card, column or element it sits in.

To show it narrower, set a **Width** or **Max Width** in the element's **Advanced** tab, under **Size**. See [Element Settings](../builder/element-settings.md).

If you set neither, check your custom CSS for width rules on image containers.

***

### Images don't load at all

1. **Open a broken image in a new tab** and look at its address. If it contains an old or staging domain, the problem is the address. Run a search-and-replace across the database for the old domain.
2. **Clear all caches**, including your CDN.
3. **Check that the file exists** in **Media** in your admin.

{% content-ref url="after-an-update.md" %}
[after-an-update.md](after-an-update.md)
{% endcontent-ref %}

***

### Images are missing after importing a starter site

Media is imported last and is the slowest step, so a stall leaves you with content and no pictures.

{% content-ref url="starter-site-imports.md" %}
[starter-site-imports.md](starter-site-imports.md)
{% endcontent-ref %}

***

### Getting images right from the start

* **Upload at a reasonable size.** 2000px on the longest edge is plenty for most sites. Straight-from-camera files are far larger than any screen needs.
* **Use consistent shapes** within a grid: set an aspect ratio and let the theme crop.
* **Regenerate thumbnails** after changing the dimensions of an image size. It's the step everyone forgets.
* **Compress before uploading**, or use an optimization plugin. It's the single biggest thing you can do for page speed.
