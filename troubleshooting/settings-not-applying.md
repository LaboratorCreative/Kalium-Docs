---
description: >-
  The setting is right, but something else is overriding it: an unpublished
  change, another view or header, a per-page setting, a hidden element, a
  token, or a stale cache.
---

# A Setting Isn't Working

This page covers settings that seem to change nothing on the site. In almost every case the setting is fine, and something else is taking priority over it.

Here are the usual causes, in the order they're worth checking.

***

### 1. The change isn't published

Changes in **Appearance** -> **Customize** show in the preview at once, but nothing reaches your site until you click **Publish**. That includes every change you make in the builder.

**Check:** open the Customizer. If the button reads **Publish** rather than **Published**, you have changes waiting. Click it.

* **A draft or a schedule.** The arrow beside **Publish** can save the changes as a draft, or schedule them for later. Either way, the live site doesn't change until then.
* **Some actions save at once**, without **Publish**: adding, duplicating, renaming, deleting and reordering views, headers and footers. The switch and the Display Conditions of a view or header still need **Publish**.
* **Settings outside the Customizer** save on their own screen. **Kalium** -> **Settings** saves as you change it, and the Kalium sidebar saves with the post.

{% content-ref url="../builder/README.md" %}
[README.md](../builder/README.md)
{% endcontent-ref %}

***

### 2. Another view or header is showing

Pages laid out in the builder can have more than one view, and the header and footer can have more than one header and footer. You may be editing one that doesn't show on the page you're looking at.

On each page, **the last view that is switched on and whose Display Conditions match wins**. When none matches, the default view shows. Headers work the same way, with the **Global Header** in the default's place.

**Check:**

1. Open the section you edited, for example **Blog** -> **Archive Page** or **Header**.
2. Look at the list of views, or of headers. Are there others below the one you edited?
3. Open each and look at its Display Conditions. Does a lower one match your page?

**The fix:** edit the view that wins, or change the order or the conditions. To see which view a page gets, browse the Customizer preview to that page: it shows the view that wins there.

{% content-ref url="../builder/views.md" %}
[views.md](../builder/views.md)
{% endcontent-ref %}

{% content-ref url="../general/header/custom-headers.md" %}
[custom-headers.md](../general/header/custom-headers.md)
{% endcontent-ref %}

***

### 3. A Template Part has taken over

An active Template Part **replaces** the built-in version on the pages its conditions match. Where a Header part applies, the headers in **Appearance** -> **Customize** -> **Header** no longer govern that page at all. Footer and Page parts work the same way.

**Check:** open **Kalium** -> **Template Parts** and look for an active *Header*, *Footer* or *Page* part whose display conditions match the page you're looking at.

{% content-ref url="../template-parts/what-are-template-parts.md" %}
[what-are-template-parts.md](../template-parts/what-are-template-parts.md)
{% endcontent-ref %}

***

### 4. A per-page setting is overriding the site setting

If **one** post, page or portfolio item behaves differently from the rest, it probably has settings of its own.

**Check:** open it in the block editor and click the **Kalium** icon in the toolbar to open the Kalium sidebar. Look at its panels:

* **Layout**: **Custom Container Width** and **Custom Block Spacing** replace the site's on this page.
* **Header**: **Header**, **Transparent Header** and **Sticky Header** replace the header's own choices, and **Custom Logo** replaces the logo.
* **Footer**: **Footer** can hide the footer, or show the Global Footer.
* **Custom CSS**: CSS for this page alone, which can override any setting.

A setting on **Inherit**, or a switch left off, follows the site. Set it back to hand control back to the Customizer, then save the page.

Portfolio items also keep their own settings in the **Parameters and Options** box below the editor.

{% content-ref url="../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../other/kalium-sidebar.md)
{% endcontent-ref %}

***

### 5. The element is hidden

A builder element can be left out on some pages or devices on purpose. Open the element's settings and check:

* **Show When**, in the **Advanced** tab's **Display Conditions** section. With rules, the element shows only where they match. An element with rules shows a funnel beside its name in the builder.
* **Visible On**, in the **Content** tab's **Responsive** section. A device turned off hides the element on that device.
* **Hide**, in the header of the element's settings. It hides the element on every device. A hidden element's name is grayed out in the builder, with a crossed-out eye at the end of its line.

Rows and columns have the same settings, so check the row that holds the element too.

{% content-ref url="../builder/element-settings.md" %}
[element-settings.md](../builder/element-settings.md)
{% endcontent-ref %}

***

### 6. The setting follows a token, or doesn't

Many settings can follow a style token, such as a Spacing or Radius token, instead of holding a value of their own.

* **You changed a token and a setting didn't move.** That setting holds a typed value. Layouts built by the Kalium 4 upgrade hold pixel values, for example. Click **Use a token**, the hexagon button beside the setting, and pick the token.
* **A setting changed when you edited a token.** It follows that token. Click **Use a value** and enter a value of its own.
* **You switched a setting to a value and it went back to the default.** Switching between a token and a value converts nothing. The field starts empty, and an empty field keeps the theme's default until you enter a value.
* **A color didn't follow a token.** Pick the token from the first row of swatches in the color picker. A color you pick any other way is a color of its own.

{% content-ref url="../styling/style-tokens/settings-that-follow-a-token.md" %}
[settings-that-follow-a-token.md](../styling/style-tokens/settings-that-follow-a-token.md)
{% endcontent-ref %}

***

### 7. The layout's Layout Builder switch is off

The store's **Cart Page**, **Empty Cart Page**, **Checkout Page**, **Login/Register Page**, **Account Page** and **Thank You Page** each have a **Layout Builder** switch. While it's off, WooCommerce prints the page its own way, and the layout, its views and its elements change nothing.

**Check:** open the page's section, for example **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**, and turn on **Layout Builder**.

A site updated from Kalium 4 may have it off on purpose, for a Cart or Checkout page built with WooCommerce's blocks. See [Is a layout in use?](../builder/README.md#is-a-layout-in-use).

***

### 8. A page-builder element has its own settings

**Blog Posts**, **Portfolio Items** and product lists placed as a WPBakery element, an Elementor widget or a block carry **their own settings**. They look like the archive, but they don't read the archive's layout.

**The fix:** edit the element itself. The Blog, Portfolio and WooCommerce sections of the Customizer govern only the theme's own pages.

{% content-ref url="../other/page-builders/README.md" %}
[README.md](../other/page-builders/README.md)
{% endcontent-ref %}

***

### 9. A plugin or a feature is missing

Some settings depend on a plugin, or on another setting, and do nothing without it:

| The setting | Needs |
| --- | --- |
| **Language Switcher** is grayed out or shows nothing | WPML, Polylang or TranslatePress active |
| **Breadcrumb** shows nowhere | A **Breadcrumb** element placed in the header or a layout |
| The whole **WooCommerce** section is missing | WooCommerce active |
| The **cart** is missing from the header | WooCommerce active, a **Cart** element in the header, and **Hide when Empty** off or something in the cart |
| The **free shipping bar** never appears | A free shipping method with a minimum order in WooCommerce, the **Free Shipping Bar** switch on in **WooCommerce** -> **General Settings**, and a **Free Shipping Bar** element in the layout for store pages |

See [Adding a Language Switcher](../translation/adding-a-language-switcher.md), [Breadcrumbs](../other/breadcrumbs.md) and [Free Shipping Bar](../post-types/woocommerce/general-settings/free-shipping-bar.md).

***

### 10. The page is stale

The change is published, but you're seeing an older copy of the page.

1. **Clear every cache**, hosting, plugin and CDN
2. **Check CSS/JavaScript optimization** isn't serving an older combined file
3. **Load the page signed out**, or in a private browsing window

{% hint style="info" %}
**A change shows in the Customizer preview but not on the live site** is nearly always this, or an unpublished change (see the first section). The preview bypasses caching; your visitors don't.
{% endhint %}

***

### Specific cases

<details>

<summary>Project or portfolio URLs return 404</summary>

Permalinks need rebuilding after the portfolio slug or its assigned post types change.

Go to **Settings** -> **Permalinks** and click **Save Changes** once. Nothing needs changing: saving rebuilds them.

</details>

<details>

<summary>The sidebar doesn't show, or shows the wrong widgets</summary>

A layout shows a widget area only where it holds a **Widget Area** element. Check the layout of that page, then the widgets in that widget area.

{% content-ref url="../general/sidebars/troubleshooting-sidebar.md" %}
[troubleshooting-sidebar.md](../general/sidebars/troubleshooting-sidebar.md)
{% endcontent-ref %}

</details>

<details>

<summary>An Elementor template replaced my archive</summary>

Elementor Pro templates whose conditions match an archive address replace Kalium's archive entirely, the same way Kalium's own Template Parts do.

{% content-ref url="plugin-conflicts.md" %}
[plugin-conflicts.md](plugin-conflicts.md)
{% endcontent-ref %}

</details>

***

### If a setting has vanished from the screen

Many settings are hidden until a related setting is switched on. For example, a header row's **Sticky Header** section shows only while that header's **Sticky Header** is on.

Check the setting directly above the one you're looking for. If a whole section is missing:

* **A feature is switched off** in **Kalium** -> **Settings**. The Template Parts, Custom Post Types, Portfolio and Typography extensions each have a switch there. A custom post type has a Customizer section only while its **Manage** switch is on.
* **The section moved in Kalium 5.** See [Problems After Updating](after-an-update.md#i-cant-find-a-screen-or-setting).

{% content-ref url="../getting-started/theme-settings/README.md" %}
[README.md](../getting-started/theme-settings/README.md)
{% endcontent-ref %}
