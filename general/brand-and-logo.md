---
description: >-
  Set your site title, tagline, logo, site icon and browser tab color in
  General -> Brand.
---

# Brand and Logo

Your site's name, logo and browser icon are set once, in **General** -> **Brand**. Every header and footer that shows a logo draws it from here unless you give it one of its own.

### Set your logo

1. Go to **Appearance** -> **Customize** -> **General** -> **Brand**.
2. Enter your **Site Title** and **Tagline**.
3. Turn on **Site Logo**, click **Select Site Logo** and pick your image.
4. Set **Logo Width**.
5. Under **Browser**, pick a **Site Icon**.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/brand-and-logo-brand-section.png" alt="The Brand section with Site Title, Tagline, the Site Logo switch on with a logo picked, Logo Width, the note about the header builder, Tab Color and Site Icon"><figcaption><p>General -> Brand</p></figcaption></figure>

The preview shows the logo in your header. While **Site Logo** is off, the header shows the site title as text.

### The Brand settings

| Setting | What it is |
| --- | --- |
| **Site Title** | Your site's name, the WordPress setting of the same name |
| **Tagline** | A short description of your site, also WordPress's own |
| **Site Logo** | The logo image for the whole site |
| **Dark Mode Logo** (shown once a logo is picked, while [Dark Mode](../styling/dark-mode.md#use-another-logo-in-dark-mode) is on) | The logo's version for dark mode |
| **Logo Width** (shown while **Site Logo** is on) | The logo's width in pixels, per device. It starts at 150 |
| **Tab Color** | The color of the browser's tab or toolbar, in browsers that support it. It starts on **Color 1** of your [Style Tokens](../styling/style-tokens/README.md) |
| **Site Icon** | The small image browsers show in tabs and bookmarks. Use a square image of at least 512 × 512 pixels |

### Another logo for a header or a page

The logo in a header is a **Logo** element. Its **Image** starts on **Site Logo**, which draws the image you set here, at Brand's **Logo Width** while the element's own is empty. The element can also show the site title and tagline beside the image, take a **Custom** image of its own, and switch to other images while the header is sticky or transparent. See [Elements](header/header-layout/elements.md).

One post or page can swap the header's logo from the **Kalium** sidebar. See [Header Settings for One Page](header/in-page-options.md).

With your brand in place, build the header around it: [Header](header/README.md).
