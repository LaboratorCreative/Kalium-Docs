---
description: >-
  The widget areas Kalium registers, how to fill one with widgets, and how to
  place it in a layout with the Widget Area element.
---

# Widget Areas

A widget area holds widgets, and a **Widget Area** element shows them wherever you place it: beside the content as a sidebar, in a footer or in a menu panel.

### The widget areas

**Appearance** -> **Widgets** lists them in this order:

| Widget area | A **Widget Area** left on **Default** shows it in |
| --- | --- |
| **Blog Archive** | **Blog** -> **Archive Page** and **Search Page** |
| **Single Post** | **Blog** -> **Single Page** |
| **Shop Archive** | **WooCommerce** -> **Product Catalog** |
| **Single Product** | **WooCommerce** -> **Product Page** |
| A custom post type's areas | That post type's **Archive Page** and **Single Page** |
| **Footer Widget Area 1 (Legacy)** to **Footer Widget Area 6 (Legacy)** | No layout. They hold the footer widgets of a site updated from Kalium 4. Pick one in the element |
| **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)** | No layout. They hold the widgets of a Kalium 4 site's top and side menus. Pick one in the element |

A new site doesn't have the **(Legacy)** areas. A site updated from Kalium 4 keeps the ones that hold widgets or that a footer or menu panel shows, and the six footer areas stay together.

**Pages** and the store's Cart, Checkout and My Account layouts have no area of their own, so pick one in the element there.

#### Custom post type widget areas

A post type from a plugin or your own code gets its two areas once you switch them on:

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. In the post type's group, for example **Projects Post Type**, make sure its **Manage** switch is on, for example **Manage Projects**.
3. Turn on **Archive Widget Area**, **Single Widget Area**, or both.

The settings save as you change them, and the areas appear in **Appearance** -> **Widgets** under the post type's name, for example **Projects Archive** and **Single Project**. **Archive Widget Area** is offered only for post types with archive pages or taxonomies. See [Custom Post Types Settings](../../post-types/custom-post-types/settings.md).

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> Custom Post Types on a site with one custom post type, its Manage switch on. Show: that post type's group with Archive Widget Area and Single Widget Area both turned on; crop out the other groups. Caption: "A custom post type's widget areas".
{% endhint %}

### Add widgets

1. Go to **Appearance** -> **Widgets**.
2. Click the widget area's name, for example **Blog Archive**.
3. Click the **+** at the end of the area and pick a block, for example **Search** or **Latest Posts**.
4. Click **Update**.

<figure><img src="../../.gitbook/assets/widget-areas-widgets-screen.png" alt="Appearance -> Widgets with Blog Archive open, holding a search form, a Book Club form and Recent Posts, and below it Single Post, Shop Archive, Single Product and Footer Widget Area 1"><figcaption><p>Appearance -> Widgets</p></figcaption></figure>

**Appearance** -> **Customize** -> **Widgets** edits the same areas with a live preview. It lists only the areas the previewed page shows, so browse the preview to the blog to find **Blog Archive**.

### Place a widget area in a layout

To add a sidebar to a layout you've already built:

1. Go to **Appearance** -> **Customize** and open the layout, for example **Blog** -> **Archive Page**.
2. On the title bar of the row that holds the content, click **+** (**Add Column**).
3. Click the new column, then **Widget Area**, under **Core**.
4. Leave **Widget Area** on **Default** to show the layout's own area, or pick another.
5. Open the new column's settings. Set **Width** to **3/12** and **Direction** to **Stack**.
6. Set the content column's **Width** to **9/12**.
7. In both columns, click the **Mobile** icon beside **Width** and pick **12/12**.
8. Click **Publish**.

<figure><img src="../../.gitbook/assets/widget-areas-archive-builder.png" alt="The Archive Page builder in the dock, with a row holding a 9/12 column with the Posts Loop and a 3/12 column with a Widget Area named Blog Archive, whose settings are open"><figcaption><p>Archive Page builder</p></figcaption></figure>

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page with a sidebar column, then click the cog on the sidebar column's title bar. Show: the column's Content tab with Width on 3/12 and Direction on Stack; crop out the preview. Caption: "The sidebar column's settings".
{% endhint %}

The **12/12** on **Mobile** stacks the two columns on phones. Without it they keep their desktop widths there, since a device with no value takes the larger device's ([Responsive Settings](../../other/responsive-settings.md)). **Direction** on **Stack** lets the sidebar stay in view when its style has **Sticky Sidebar** on. To move the sidebar to the other side or above the content on phones, see [Move, size or hide the sidebar](README.md#move-size-or-hide-the-sidebar).

### Widget Area settings

The element's **Content** tab holds:

* **Widget Area**: the area to show. **Default** is the layout's own area, from the table above.
* **Widgets Per Row** (per device): 1 to 6 widgets side by side. Empty, the widgets stack.
* **Sidebar Style** (page layouts only, on by default): styles the widgets as a sidebar, as set in **Sidebars**. Turn it off for a widget area that isn't a sidebar, such as a row of widgets across the page. See [Sidebar Styles](sidebar-styles.md).

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page with the Sidebar template, then click the Widget Area's name in the dock. Show: the element's Content tab with Widget Area on Default, Widgets Per Row and Sidebar Style turned on; crop out the preview. Caption: "Widget Area settings in a page layout".
{% endhint %}

In the dock, the element is named after the area it shows. An area with no widgets prints nothing, and neither does a column that holds nothing else.

#### Different widgets on some pages

One element shows one area. To give some pages other widgets, add a [view](../../builder/views.md) for those pages and pick another area in its **Widget Area** element. Within one layout, you can place two **Widget Area** elements and limit each with **Show When**, described on [Element Settings](../../builder/element-settings.md).

### In the footer and the menu panels

The footer, the mobile menu, the fullscreen menu, the two off-canvas menus and mega menus offer the **Widget Area** element too. The header doesn't. These places have no area of their own, so pick one in **Widget Area**, and the element has no **Sidebar Style** there: its widgets take the colors of their footer row or panel. See [Footer Layout](../footer/footer-layout.md#widgets-in-the-footer) and [Menu Panels](../header/menu-panels.md).

With widgets on the page, set their look in [Sidebar Styles](sidebar-styles.md).
