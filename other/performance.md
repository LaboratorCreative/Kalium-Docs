---
description: >-
  The seven Performance settings in Kalium -> Settings, and the things that
  make a bigger difference than any of them.
---

# Performance

This page covers the seven settings on Kalium's Performance screen, where the font loading settings are, and what to fix first when a site is slow.

The settings are finishing touches. Your images, your hosting and the number of plugins you run make a far bigger difference, so get those right first (see [The things that matter more](#the-things-that-matter-more)).

To open the screen:

1. Go to **Kalium** -> **Settings**.
2. Click **Performance**.

Settings on this screen save as soon as you change them. There is no Save button.

<figure><img src="../.gitbook/assets/performance-settings.png" alt="The Performance settings with the Theme, WordPress Libraries and Images groups"><figcaption><p>Kalium -> Settings -> Performance</p></figcaption></figure>

{% hint style="info" %}
These settings aren't theme options, so a Customizer export doesn't carry them to another site. Set them again on each site.
{% endhint %}

***

### Theme

#### Enqueue style.css

**Off by default.** Loads the theme's `style.css` file on the front end. The file holds only the theme's details, such as its name and version, and no styling, so you don't need it on. A site that saved this setting before keeps its choice.

It doesn't affect your child theme's own `style.css`.

#### Preload Theme Icons

**Off by default.** Loads the theme's icon font ahead of the stylesheet that asks for it, so icons don't appear a moment after the rest of the page.

***

### WordPress Libraries

#### Always Include jQuery

**Off by default.** Kalium loads jQuery only where something needs it. Turn this on only if a plugin breaks without it. Some older plugins assume jQuery is always there.

#### jQuery Migrate Script

**On by default.** It shows only while **Always Include jQuery** is on. It's a compatibility layer for old jQuery code. If no plugin on your site uses old jQuery code, turn it off to save a file.

#### WordPress Emoji Script

**On by default, which means the script loads.** Turn it off to drop it.

WordPress loads this script to support emoji in older browsers. Browsers with built-in emoji support still show emoji with it off.

#### WordPress Embed Script

**On by default, which means the script loads.** Turn it off to drop it.

This script turns links into embedded frames, such as a post from another WordPress site. If you don't embed content that way, you don't need it.

***

### Images

#### JPEG Image Quality

How much WordPress compresses your JPEG images, from 50% to 100%. Left empty, WordPress uses its own default, 82%.

After you change it, regenerate your thumbnails so existing images are compressed again. The setting's description links to the steps.

***

### Font loading

Font settings are in **Kalium** -> **Settings** -> **Typography**, under **Font Loading**: **Font Preload**, **Pull Google Fonts**, **Reinstall Fonts**, **Font Import Placement** and **Font Face Rendering**.

Two of them help speed most:

* **Pull Google Fonts** downloads your Google Fonts and serves them from your own server. It's off by default.
* **Font Face Rendering** decides what visitors see while a font downloads. **Swap**, the default, shows the text right away in a fallback font.

{% content-ref url="../typography/typography-settings.md" %}
[typography-settings.md](../typography/typography-settings.md)
{% endcontent-ref %}

***

### The things that matter more

If your site is slow, these make a far bigger difference than any setting above.

#### 1. Your images

Images are usually the biggest cause of a slow site.

* **Resize before uploading.** 2000px on the longest edge is plenty. A photo straight from a phone is several times larger than any screen needs.
* **Compress them**, with an image optimization plugin or before uploading.
* **Set sensible image sizes** in each area, and regenerate thumbnails afterwards.

{% content-ref url="../troubleshooting/image-problems.md" %}
[image-problems.md](../troubleshooting/image-problems.md)
{% endcontent-ref %}

#### 2. Your hosting

Cheap shared hosting is slow in a way no setting can fix. If your site is slow and your images are already optimized, this is usually why.

{% content-ref url="../troubleshooting/bad-hosting-environment.md" %}
[bad-hosting-environment.md](../troubleshooting/bad-hosting-environment.md)
{% endcontent-ref %}

#### 3. Your plugins

Every active plugin adds work to every page load. Deactivate and **delete** anything you're not using. A deactivated plugin still takes up space and still needs updating.

#### 4. A caching plugin

One good caching plugin makes more difference than every setting on the Performance screen combined.

{% hint style="warning" %}
**Be careful with the optimization features**\
Minify, combine and delay JavaScript. They can speed a site up, and they're also the most common cause of broken menus, sliders and galleries.

Turn them on **one at a time**, checking your site after each. If something breaks, you know which one did it.
{% endhint %}

{% content-ref url="../troubleshooting/plugin-conflicts.md" %}
[plugin-conflicts.md](../troubleshooting/plugin-conflicts.md)
{% endcontent-ref %}

#### 5. Load styles only where they're needed

If you have a long stylesheet that only applies to your shop, a CSS snippet with conditions loads it on shop pages and nowhere else.

{% content-ref url="../template-parts/creating-template-parts/code-snippets/css-and-javascript-snippets.md" %}
[css-and-javascript-snippets.md](../template-parts/creating-template-parts/code-snippets/css-and-javascript-snippets.md)
{% endcontent-ref %}

***

### Measuring it

Test before and after you change anything, or you're guessing.

**PageSpeed Insights** and **GTmetrix** are both free. Test the same page each time, and test more than once. The first load after a change is always slower, because caches are empty.

Pay attention to how the page _feels_ as well as the score. A site that scores 85 and shows text instantly is better than one scoring 95 that sits blank for two seconds.
