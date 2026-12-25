---
description: >-
  The Performance settings in Kalium -> Settings: which theme and WordPress
  files load, and how much JPEG images are compressed.
---

# Performance

The **Performance** settings decide which of the theme's and WordPress's own files load on your pages, and how much WordPress compresses JPEG images.

1. Go to **Kalium** -> **Settings**.
2. Click **Performance**.

Each setting saves as soon as you change it.

<figure><img src="../.gitbook/assets/performance-settings.png" alt="The Performance settings with the Theme, WordPress Libraries and Images groups"><figcaption><p>Kalium -> Settings -> Performance</p></figcaption></figure>

### Theme

* **Enqueue style.css**: loads the theme's `style.css` on the front end. Off by default. The file holds the theme's name and version and no styling, so you don't need it. A child theme's own `style.css` loads either way.
* **Preload Theme Icons**: loads the theme's icon font ahead of the stylesheet that asks for it, so icons don't appear a moment after the rest of the page. Off by default.

### WordPress Libraries

* **Always Include jQuery**: Kalium loads jQuery only where something needs it. Turn this on if a plugin breaks without it. Off by default.
* **jQuery Migrate Script** (shown while **Always Include jQuery** is on): a compatibility layer for old jQuery code. On by default. Turn it off if none of your plugins needs it.
* **WordPress Emoji Script**: shows emoji in older browsers. On by default. With it off, browsers with built-in emoji still show them.
* **WordPress Embed Script**: shows embedded posts from other WordPress sites. On by default. With it off, those embeds become plain links. YouTube and other video embeds don't use it.

### Images

* **JPEG Image Quality**: how much WordPress compresses JPEG images, from 50% to 100%. Empty, WordPress uses its own 82%. After a change, regenerate your thumbnails so existing images follow it. [Image Problems](../troubleshooting/image-problems.md) has the steps.

### What these settings leave out

* Fonts have their own loading settings, in **Kalium** -> **Settings** -> **Typography**. See [Font Loading](../typography/fonts/font-loading.md).
* These settings are saved apart from the Customizer's options, so an export doesn't carry them to another site. Set them again there.

### When the site is still slow

These settings are finishing touches. Images, hosting and plugins weigh far more:

* [Image Problems](../troubleshooting/image-problems.md), for images that are too large or load slowly.
* [Hosting Problems](../troubleshooting/bad-hosting-environment.md), for a slow server.
* [Plugin Problems and Conflicts](../troubleshooting/plugin-conflicts.md), for a plugin that slows pages down or breaks them once a caching plugin minifies or delays scripts.

A stylesheet that only one part of the site needs, such as the shop, can load there alone as a [CSS snippet](../template-parts/creating-template-parts/code-snippets/css-and-javascript-snippets.md) with conditions.
