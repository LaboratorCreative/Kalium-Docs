---
description: Fix bundled plugins that won't update, two lightboxes opening at once, Elementor Pro taking over the header, a gray Google Map, and blocks or elements missing from a page builder.
---

# Plugin Problems and Conflicts

Kalium bundles four premium plugins: ACF Pro, WPB Page Builder (WPBakery), Slider Revolution and Layer Slider. Your Kalium license covers them, so you install and update them in **Kalium** -> **Plugins**. When you can't tell which plugin causes a problem, run the [plugin conflict test](README.md#test-for-a-plugin-conflict).

### A bundled plugin says "Update package not available"

A bundled plugin has no public download. Kalium supplies the file, and it can only supply the version it carries.

1. Check the **Theme License** card on **Kalium** -> **Dashboard**. Without an active license there are no plugin downloads.
2. Update Kalium. A newer bundled plugin arrives with a theme update.
3. Update the plugin in **Kalium** -> **Plugins**.

If it still won't update, the plugin's author has released a version newer than the one your Kalium carries. Wait for the next Kalium release. See [Bundled Plugins](../getting-started/installation/bundled-plugins.md).

### WPBakery asks for a license key

You can ignore it. Your Kalium license covers the bundled copy, and its updates come from **Kalium** -> **Plugins**.

Kalium hides WPBakery's license prompts while **Theme plugin mode** is on. If they show, open WPBakery's **General Settings** and tick **Enable** beside **Theme plugin mode**. With a WPBakery license of your own activated, the prompts and updates are WPBakery's again. See [WPBakery Page Builder](../other/page-builders/wpbakery.md).

### Parameters and Options is missing

The box holds ACF fields, such as a project's item type and gallery. Without ACF Pro active, the editor has no box to show them in.

1. Go to **Plugins** -> **Installed Plugins** and activate **Advanced Custom Fields PRO**.
2. If it isn't installed, install it from **Kalium** -> **Plugins**.
3. Reload the edit screen.

A page has the box only with the **Portfolio Page** template, and posts and products have none: their settings are in the Kalium sidebar. Saved project settings keep working on the site without ACF Pro. See [Parameters and Options](../other/parameters-and-options.md).

### `[acf]` shows nothing

Kalium turns off ACF's shortcode. To show a custom field, use the builder's **Post Custom Field** element.

### A page shows shortcodes like `[vc_row]` as text

WPBakery is deactivated, so nothing turns its shortcodes into the page. Install or activate it in **Kalium** -> **Plugins**. Your content is still there.

### A Google Map shows a gray box

Google needs an API key before it draws a map. Most likely first:

1. No key is entered. Add one in **Kalium** -> **Settings** -> **Integrations** -> **Google Maps API Key**.
2. The **Maps JavaScript API** isn't enabled for the key's project.
3. The key is restricted to another domain. A key for `example.com` doesn't work on `staging.example.com`.
4. The Google Cloud account has no billing set up.

The gray box usually prints the reason. See [Integrations](../other/integrations.md).

### A Map block shows a list of places instead of a map

The map couldn't be drawn, so visitors get its pins as a list. Log in as an editor and open the page: a message above the list names the reason. Most likely first:

1. An ad blocker, a firewall or a cookie plugin stops the map's files.
2. With Google Maps, Google refused the key. Go through the list for the gray box above.
3. With OpenStreetMap, the map service didn't answer. Try again later, or set another one in **OpenStreetMap Style URL**.

See [Map](../other/page-builders/map.md).

### Menus, sliders or galleries stop working with a caching plugin

The plugin combines, defers or delays the theme's JavaScript, which breaks what runs on scripts and can leave images hidden behind their placeholder.

Turn its JavaScript optimization off, then exclude the theme's scripts and turn the options back on one at a time, checking the site after each. The steps are in [the four checks](README.md#the-four-checks).

### Two lightboxes open at once

Kalium opens its lightbox only for images set to use it. A gallery or lightbox plugin that claims every image link opens a second one on top.

Give those images to one of the two:

* To keep Kalium's, exclude them in the other plugin's settings.
* To keep the plugin's, change the image's own setting: a **Post Image** whose **Link** is **Lightbox**, an Elementor image whose lightbox is **Kalium Default**, or a WPBakery image set to **Open in theme default lightbox**.

See [Lightbox](../other/lightbox.md).

### The header and footer disappeared after I activated Elementor Pro

Elementor Pro's Theme Builder prints its own header and footer on the pages its templates match.

Build both in Elementor's Theme Builder, or remove its header and footer templates. Kalium shows its own header where no Elementor header matches the page, and its own footer where no Elementor footer does.

### An Elementor template replaced an archive

An Elementor Pro template whose conditions match an archive's address replaces Kalium's archive there, the way a Page template part does.

Narrow the template's conditions so it no longer matches, or build the listing in Elementor.

### A page builder can't open an archive page

An archive is generated by the theme and isn't stored as a page, so a page builder has nothing to open.

* Blog, custom post type, search and store archives are builder layouts. Edit them in **Appearance** -> **Customize**, in the section for that content. See [The Builder](../builder/README.md).
* For a portfolio archive, create a Page template part whose conditions match the archive, and build it with your page builder. See [Replace a Page](../template-parts/creating-template-parts/replace-a-page.md).

### A plugin's output is missing from a store page

The store's layouts print in place of WooCommerce's templates, and a plugin's output goes missing when the element it belonged to is removed or hidden. See [Shop Problems](shop-problems.md).

### A plugin update broke the site

1. By FTP, rename the plugin's folder in `wp-content/plugins/` to deactivate it.
2. Reload the site to confirm it recovers.
3. If it's one of the four bundled plugins, reinstall it from **Kalium** -> **Plugins**. That copy matches what the theme expects.

See [Critical Errors and Blank Pages](critical-errors.md).

### A Kalium block or element is missing from the page builder

Kalium adds thirteen blocks, and four of them depend on something else. WPBakery's elements follow the same switches.

| Block or element | Shows while |
| --- | --- |
| **Posts List**, **Taxonomy Filter**, **Social Icons**, **Before/After**, **Carousel**, **Marquee**, **Overlay**, **Auto Type**, **Map** | Always |
| **Portfolio Items**, and WPBakery's **Portfolio**, **Masonry Portfolio**, **Portfolio Item** and **Like + Share** | **Portfolio Extension** is on in **Kalium** -> **Settings** -> **Portfolio** |
| **Content Section** | **Template Parts Extension** is on in **Kalium** -> **Settings** -> **Template Parts** |
| **Wishlist**, and WPBakery's **Products Carousel** | WooCommerce is active |
| **Product Card** | WooCommerce is active, and only inside a Product Collection's Product Template |

If no Kalium element shows at all, check that the builder plugin is active and up to date, then reload the editor. See [Page Builders](../other/page-builders/README.md).
