---
description: Find what overrides a setting that changes nothing on the site, from an unpublished change to a view, a page's own setting or a token.
---

# A Setting Isn't Working

When a setting changes nothing on the site, the setting is usually fine and something else takes priority over it. Check these causes in order. The first two take a minute.

### 1. The change isn't published

Changes in **Appearance** -> **Customize** show in the preview at once and reach the site only when you click **Publish**. That includes everything you do in the builder.

1. Open the Customizer.
2. If the button reads **Publish**, changes are waiting. Click it. **Published** means there are none.

The arrow beside **Publish** can save a draft or schedule the changes, and the site doesn't change until then. Settings outside the Customizer save on their own screen: **Kalium** -> **Settings** saves as you change it, and the Kalium sidebar saves with the post.

{% hint style="warning" %}
Screenshot needed: open Appearance -> Customize and change any setting without publishing. Show: the top of the Customizer panel with the Publish button active and the arrow beside it. Caption: "Publish means changes are waiting".
{% endhint %}

### 2. You're looking at an old copy of the page

A cache or an optimization plugin serves the page as it was before the change.

1. [Clear every cache](README.md#the-four-checks), then reload with a hard refresh.
2. Open the page in a private browser window, logged out.

A change that shows in the Customizer preview and not on the site is this cause or the first one.

### 3. Another view, header or footer shows on that page

A part of the site can have several views, and the header and footer several headers and footers. On each page, the last one in the list that is switched on and whose **Display Conditions** match wins. You may be editing one that doesn't show on the page you're checking.

1. Open the section you edited, for example **Blog** -> **Archive Page** or **Header**.
2. Look for other entries below the one you edited.
3. Open each and read its **Display Conditions**.
4. Edit the one that wins, or change the order or the conditions.

To see which one a page gets, browse the Customizer preview to that page. See [Views](../builder/views.md) and [Custom Headers](../general/header/custom-headers.md).

### 4. A template part replaces it

A Header, Footer or Page template part replaces the built-in one on the pages its conditions match. Where a Header part applies, the headers in the Customizer don't show at all.

1. Go to **Kalium** -> **Template Parts**.
2. Read the **Conditions** column of the Header, Footer and Page parts, and find one that matches the page.
3. Narrow its conditions, click **Disable** under its name, or edit the part instead.

See [Template Part Problems](template-part-problems.md).

### 5. The page has a setting of its own

When one post, page or portfolio item behaves differently from the rest, it holds its own settings in the Kalium sidebar.

1. Open it in the block editor and click the **Kalium** icon in the toolbar.
2. Check the **Layout**, **Header**, **Footer** and **Custom CSS** panels. A setting on **Inherit**, or a switch left off, follows the site.
3. Set back what shouldn't differ, and save.

Portfolio items, and pages with the **Portfolio Page** template, also keep settings in the **Parameters and Options** box below the editor. A field there set to anything but **Use from Theme Options** or **Inherit from Theme Options** replaces the Customizer's setting. See [Kalium Sidebar](../other/kalium-sidebar.md).

### 6. The element is hidden

An element, or the row or column that holds it, can be hidden on some pages or devices. Open its settings in the builder and check:

* **Show When**, in the **Advanced** tab under **Display Conditions**. With rules, the element shows only where they match, and its name carries a funnel in the builder.
* **Visible On**, in the **Content** tab under **Responsive**. A device turned off hides it there.
* **Hide**, in the header of its settings. It hides the element everywhere, and the builder grays out its name.

See [Element Settings](../builder/element-settings.md).

### 7. The setting follows a token, or holds a value

A setting can follow a style token, such as a spacing or a radius, or hold a value of its own.

* You changed a token and a setting didn't move: it holds a value. Click **Use a token**, the hexagon button beside it, and pick the token. Layouts converted from Kalium 4 hold pixel values.
* A setting moved when you edited a token: it follows that token. Click **Use a value** and enter one.
* A setting went back to its default after you switched it to a value: the field starts empty, and an empty field keeps the default. Enter a value.
* A color didn't follow a token: pick the token from the first row of swatches in the color picker. A color picked any other way is its own.

See [Style Tokens](../styling/style-tokens/README.md).

### 8. A store page's Layout Builder is off

The **Cart Page**, **Empty Cart Page**, **Checkout Page**, **Login/Register Page**, **Account Page** and **Thank You Page** each have a **Layout Builder** switch. While it's off, WooCommerce prints the page its own way and the layout changes nothing.

1. Open the page's section, for example **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page**.
2. Turn on **Layout Builder**.
3. Click **Publish**.

A site updated from Kalium 4 may have it off on purpose. See [WooCommerce](../post-types/woocommerce/README.md).

### 9. The content comes from a page builder element

**Blog Posts**, **Portfolio Items** and product lists placed as a block, an Elementor widget or a WPBakery element carry settings of their own. They look like the archive and don't read its layout.

Edit the element itself. The Customizer's Blog, Portfolio and WooCommerce sections govern only the theme's own pages. See [Page Builders](../other/page-builders/README.md).

### 10. The feature needs something that's missing

| The setting | Needs |
| --- | --- |
| **Language Switcher** shows nothing | WPML, Polylang or TranslatePress active. See [Adding a Language Switcher](../translation/adding-a-language-switcher.md) |
| The breadcrumb trail shows nowhere | A **Breadcrumb** element in the header or a layout. See [Breadcrumbs](../other/breadcrumbs.md) |
| A project doesn't show in the portfolio | A featured image. A project without one is left out of every listing |
| Portfolio cards have no like button | Layout **Type 2**, with **Like Feature** and **Hover Overlay** on. See [Portfolio Page](../post-types/portfolio/portfolio-page.md) |
| `[kalium_ajax_like_button]` shows nothing | Likes on for the post's type. See [Post Likes](../post-types/post-features/post-likes.md) |
| A video ignores **Autoplay Videos** | A `[video]` shortcode. Blocks, featured videos and product videos have settings of their own. See [Video and Audio](../other/video-and-audio.md) |
| A Google Map is a gray box | An API key. See [Plugin Problems and Conflicts](plugin-conflicts.md) |
| The Customizer has no **WooCommerce** panel | WooCommerce active |
| The cart is missing from the header | See [Shop Problems](shop-problems.md) |
| The free shipping bar never appears | See [Shop Problems](shop-problems.md) |
| A sidebar or its widgets don't show | A **Widget Area** element in the layout. See [Footer and Sidebar Problems](footer-and-sidebar-problems.md) |

### The setting isn't on the screen

A setting that depends on another stays hidden until that one is on. A header row's **Sticky Header** section shows only while the header's **Sticky Header** is on, for example. Look at the switch above where the setting should be.

When a whole section is missing:

* Its feature is switched off in **Kalium** -> **Settings**. **Template Parts Extension**, **Portfolio Extension**, **Typography Extension** and **Custom Post Types Extension** each remove their screens when off, and a custom post type has a Customizer section only while its own switch under **Manage Post Types**, such as **Manage Books**, is on. Switching a feature off deletes nothing. See [Theme Settings](../getting-started/theme-settings/README.md).
* A portfolio post type's section is gone: the post type was removed from **Portfolio Post Types** in **Kalium** -> **Settings** -> **Portfolio**. Add it back and its settings return as they were. After adding one, reload the Customizer. See [Portfolio Post Types](../post-types/portfolio/portfolio-post-types.md).
* A page of the **Kalium** menu is gone: White Label hides it. See [License and Activation Problems](license-and-activation.md).
* It moved in Kalium 5. See [What Changes in Kalium 5](../getting-started/migrating-from-kalium-4-to-5/what-changes.md).

### Projects or posts return a 404

WordPress hasn't rebuilt its permalinks since a slug changed, the portfolio was turned on, or a post type was added to or removed from **Portfolio Post Types**.

1. Go to **Settings** -> **Permalinks**.
2. Click **Save Changes** without changing anything.
