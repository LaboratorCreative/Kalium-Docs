---
description: Fix blurry, cropped, slow or missing images, and images that stay hidden behind the placeholder.
---

# Image Problems

Three things decide how an image looks: which saved size is loaded (**Image Size**), the shape it's cropped to (**Aspect Ratio**), and whether its files were made again after a size changed.

Changing the dimensions of a size doesn't resize images you've already uploaded. After a change in **Settings** -> **Media**, in WooCommerce's product image sizes or to **JPEG Image Quality**, regenerate your thumbnails with a plugin such as Regenerate Thumbnails. Picking another **Image Size** or **Aspect Ratio** on an element needs no regeneration.

### Images are blurry

The area shows the image larger than the file it loads. Each area picks its own **Image Size**:

| Area | Where its Image Size is |
| --- | --- |
| Blog, custom post type and search cards | The card's **Post Image** element. See [Post Card](../post-types/blog/post-card.md) |
| An image in a layout, header or footer | The **Image** element. See [Elements](../builder/elements.md) |
| Portfolio items | **Portfolio Page** -> **Featured Image**. See [Portfolio Page](../post-types/portfolio/portfolio-page.md) |
| A project's gallery | **Project Page**. See [Project Page](../post-types/portfolio/project-page.md) |
| Products and the product gallery | WooCommerce's **Main image width** and **Thumbnail width**. See [Product Images](../post-types/woocommerce/general-settings/product-images.md) |
| The lightbox | **Appearance** -> **Customize** -> **General** -> **Lightbox** -> **Main Image** |

1. Open the setting for the area.
2. Pick a larger size, for example **Large** in place of **Medium**.
3. Click **Publish**.
4. If the upload itself is small, replace it with a larger image.

High-density screens show blur that a standard screen hides, so test on the device that showed it.

### Images are cropped oddly, or the wrong shape

That's **Aspect Ratio**, which sits beside **Image Size** on the same element and is set per device.

1. Open the element's settings.
2. Pick **Original** to stop cropping, or a ratio such as **Square - 1:1** or **Wide - 16:9** to crop every image to one shape.
3. Click the tablet and mobile icons and check each. A ratio that suits a desktop can crop badly on a phone.

For product thumbnails, the shape is WooCommerce's **Thumbnail cropping**. See [Product Images](../post-types/woocommerce/general-settings/product-images.md).

### Pages with many images load slowly

The page loads files much larger than it shows.

1. Look for an **Image Size** set to **Full Size**, which loads the original upload. Pick **Large** or smaller unless the image fills the screen.
2. Look for a **Custom Size** such as `600x400`. It doesn't create a new file: WordPress loads the smallest saved size of that shape that's at least as large, and the original when none matches. Pick a listed size and crop with **Aspect Ratio**.
3. In **Appearance** -> **Customize** -> **General** -> **Lightbox**, set **Main Image** to **Large**. The default, **Full Size**, opens originals, and a photo straight from a phone is several megabytes.

Images below the first screen load as the visitor scrolls to them. That's WordPress's lazy loading. See [Lightbox](../other/lightbox.md).

### Images stay hidden behind the placeholder

Kalium keeps each image hidden until its script marks it as loaded, then fades it in. If the script doesn't run, the placeholder stays.

1. In your optimization plugin, turn off delay JavaScript, or exclude the theme's scripts in `wp-content/themes/kalium/assets/js/`. See [the four checks](README.md#the-four-checks).
2. Open the browser's console and look for an error. One earlier on the page can stop the theme's scripts.
3. Clear every cache, your CDN included.

### Blurred Preview shows a plain color

**Blurred Preview** shows a blurred copy of each image while it loads. When no copy can be made, the placeholder shows the **Custom Background**.

1. Check that the image is in the Media Library. No preview is made for an image linked from elsewhere.
2. Check that your server can write WebP, since each preview is a small WebP file. **Tools** -> **Site Health** -> **Info** -> **Media Handling** shows the image library your server uses. Ask your host to enable WebP for it.
3. View the image once. A preview is made at upload, or on the first view of an image uploaded earlier.

**Dominant Color** reads each Media Library image once in the same way. See [Image Placeholder](../other/image-placeholder.md).

### Images look worse than the files I uploaded

WordPress recompresses JPEG uploads, and **JPEG Image Quality** sets how much.

1. Go to **Kalium** -> **Settings** -> **Performance**.
2. Under **Images**, raise **JPEG Image Quality**. It saves as you change it.
3. Regenerate your thumbnails. The setting reaches only new uploads and regenerated sizes.

See [Performance](../other/performance.md).

### An image fills its column instead of the size I picked

**Image Size** picks the file that loads. The image still fills the card, column or element it sits in.

Set **Width** or **Max Width** in the element's **Advanced** tab, under **Size**. See [Element Settings](../builder/element-settings.md).

### Images don't load at all

After a move to another address, images can still point at the old one.

1. Open a broken image in a new tab and read its address.
2. If it holds the old or a staging domain, run a search and replace on the database for that domain. Your host or a migration plugin can do it.
3. If the address is right, check that the file is in **Media**, then clear every cache, your CDN included.

After a starter site install, missing images mean the media didn't download. See [Starter Site Import Problems](starter-site-imports.md).
