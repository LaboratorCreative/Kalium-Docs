---
description: >-
  Bundled plugin updates, double lightboxes, caching plugins, and finding which
  two plugins don't get along.
---

# Plugin Problems and Conflicts

This page covers the plugins bundled with Kalium, the conflicts that come up most often, and how to find which two plugins don't get along.

Kalium bundles four premium plugins: **ACF Pro**, **WPB Page Builder** (WPBakery), **Slider Revolution** and **Layer Slider**. They're licensed through your Kalium license, so you install and update them from **Kalium** -> **Plugins**, not the usual WordPress plugin screen.

Two things follow from that, and between them they explain most plugin problems: **the theme supplies the download**, and **an inactive license means no downloads at all**.

***

## Bundled plugin problems

### "Update package not available"

The most common one, usually on ACF Pro or Slider Revolution.

The plugin author has released a new version, but WordPress has nowhere to download it from, because a bundled premium plugin has no public download. Kalium supplies the file, and it can only supply a version it carries.

**Check first:**

1. **Is your license active?** Look at the **Theme License** card on **Kalium** -> **Home**. An expired license means no plugin downloads.
2. **Is the theme itself up to date?** **Kalium** -> **Home** says **New update available** when it isn't. A newer bundled plugin usually arrives with a theme update.

**The fix:**

1. Update Kalium first.
2. Open **Kalium** -> **Plugins** and update the plugin from there.

{% hint style="warning" %}
**If it still won't update**, the plugin author has released a version newer than the one your Kalium version carries. Wait for the next Kalium release, which will bundle it.

**Don't download the plugin from anywhere else.** A copy from elsewhere won't match your license and will be overwritten.
{% endhint %}

***

### WPBakery is asking for a license key

The bundled copy is licensed through Kalium and never needs its own key. Being asked for one means it was installed from somewhere else, or your Kalium license is inactive.

Check the **Theme License** card on **Kalium** -> **Home**, then reinstall WPBakery from **Kalium** -> **Plugins**.

***

### A project's settings are missing from the editor

The portfolio's per-project fields, such as the item type and the gallery, are ACF fields. Without **ACF Pro** active, the editor has no box to show them in.

1. Go to **Plugins** -> **Installed Plugins** and check that *Advanced Custom Fields PRO* is active.
2. If it isn't installed, install it from **Kalium** -> **Plugins**.
3. Reload the project's edit screen.

ACF Pro is needed only for the Portfolio Extension and for starter sites that use it. The rest of Kalium works without it.

***

### My widgets disappeared

WordPress replaced the classic widget screen with a block-based one. Your widget areas still exist, the new screen just may not show them as you expect.

1. Install and activate the **Classic Widgets** plugin.
2. Open **Appearance** -> **Widgets**. Your widget areas and their content are there.

{% content-ref url="../general/sidebars/troubleshooting-sidebar.md" %}
[troubleshooting-sidebar.md](../general/sidebars/troubleshooting-sidebar.md)
{% endcontent-ref %}

***

## Finding a conflict

A conflict is when two things work on their own but not together. The method is always the same.

1. Note exactly what's broken and how to reproduce it.
2. Deactivate all plugins except the ones the problem needs, such as WooCommerce for a store problem.
3. Test. If the problem is gone, reactivate plugins one at a time, testing after each.
4. The plugin that brings the problem back is one half of the pair.

Do this on a staging copy if you have one.

***

### Caching and optimization plugins

**The most frequent conflict of all.** Combining, deferring or delaying the theme's JavaScript breaks menus, sliders and galleries, and can leave images hidden behind their placeholder.

1. Switch off **minify JS**, **combine JS** and **delay JavaScript execution**.
2. Clear all caches and test.
3. Re-enable them one at a time, testing after each.

**If you need those settings on**, exclude Kalium's own scripts from optimization. Most plugins accept a path pattern: exclude anything in the theme's `assets/js` folder.

{% content-ref url="image-problems.md" %}
[image-problems.md](image-problems.md)
{% endcontent-ref %}

***

### Two lightboxes open at once

Kalium opens its lightbox only for images set to use it: a **Post Image** whose **Link** is **Lightbox**, portfolio galleries, and Elementor or WPBakery images whose lightbox option is set to Kalium's (**Kalium Default** in Elementor, **Open in theme default lightbox** in WPBakery). A gallery or lightbox plugin that applies its own lightbox to every image link opens a second one on top.

**Either** set those images to another link or lightbox option, so the other plugin owns them, **or** exclude them in the other plugin's settings.

{% content-ref url="../other/lightbox.md" %}
[lightbox.md](../other/lightbox.md)
{% endcontent-ref %}

***

### My header and footer disappeared after activating Elementor Pro

Elementor Pro's Theme Builder takes over headers and footers once it's active.

**Either** build a header and footer in Elementor's Theme Builder, **or** let Kalium handle them. Kalium keeps its own header where no Elementor header matches the page, and its own footer where no Elementor footer does.

***

### An Elementor template replaced my portfolio archive

An Elementor template whose display conditions match the portfolio's address replaces Kalium's archive entirely.

Narrow that template's conditions so it no longer matches, or accept it and build the listing in Elementor.

***

### A page builder can't edit an archive page

Archives are generated by the theme rather than stored as page content, so a page builder has nothing to open.

* **Blog, custom post type, search and store archives** are builder layouts. Edit them in **Appearance** -> **Customize**, in the section for that content. See [How the Builder Works](../builder/README.md).
* **For a portfolio archive**, create a **Template Part** of type *Page* with conditions targeting the archive. That gives the page builder a real canvas to work on.

{% content-ref url="../template-parts/creating-template-parts/replace-a-page.md" %}
[replace-a-page.md](../template-parts/creating-template-parts/replace-a-page.md)
{% endcontent-ref %}

***

### A plugin's output is missing from a store page

Kalium's store layouts print the shop, products, cart, checkout and account in place of WooCommerce's own templates. A plugin's output stays beside the element it sat next to, and goes missing when that element is removed or hidden.

{% content-ref url="../post-types/woocommerce/plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](../post-types/woocommerce/plugins-on-store-pages.md)
{% endcontent-ref %}

***

### Custom CSS is being ignored

Usually specificity rather than a conflict.

**Check** **Appearance** -> **Customize** -> **Additional CSS** and your child theme's stylesheet for existing rules using `!important` on the same property.

**The fix:** remove the competing `!important`, or make your own selector more specific. Better still, set the value through the Customizer where one exists: it survives updates and avoids the fight entirely.

***

### A slider doesn't appear

1. Is the slider plugin active?
2. Does the slider have at least one **published** slide?
3. Is a caching plugin combining or deferring JavaScript? Sliders are script-driven and are often broken by it.

***

### A plugin update broke the site

1. Connect to your site by FTP and rename the plugin's folder in `wp-content/plugins/` to disable it.
2. Reload to confirm the site recovers.
3. If it was one of the four bundled plugins, reinstall it through **Kalium** -> **Plugins**. That copy matches what the theme expects.

{% content-ref url="critical-errors.md" %}
[critical-errors.md](critical-errors.md)
{% endcontent-ref %}

***

### Kalium's blocks are missing from the inserter

Kalium adds six blocks to the inserter. **Blog Posts**, **Social Icons**, **Before/After** and **Carousel** are always there. The other two depend on a switch in **Kalium** -> **Settings**:

* **Portfolio Items** appears only while the **Portfolio Extension** is on.
* **Content Section** appears only while the **Template Parts Extension** is on.

{% content-ref url="../getting-started/theme-settings/" %}
[theme-settings](../getting-started/theme-settings/)
{% endcontent-ref %}
