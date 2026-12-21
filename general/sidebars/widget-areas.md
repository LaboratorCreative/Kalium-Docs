---
description: >-
  The widget areas Kalium registers, how to fill them with widgets, and how to
  place one in a layout, the footer or a menu panel with the Widget Area element.
---

# Widget Areas

A widget area holds widgets, and a **Widget Area** element shows them where you place it. This page covers the widget areas Kalium registers, the ones a custom post type can add, adding widgets, and placing a widget area with the element.

***

### The widget areas Kalium registers

**Appearance** -> **Widgets** lists the page widget areas first, then the footer and panel ones:

| Widget area | Shown by default in |
| --- | --- |
| **Blog Archive** | The blog's **Archive Page** layout and the **Search Page** layout |
| **Single Post** | The blog's **Single Page** layout |
| **Shop Archive** | The store's **Product Catalog** layout |
| **Single Product** | The store's **Product Page** layout |
| A custom post type's widget areas | That post type's layouts, once you switch them on (see below) |
| **Footer Widget Area 1** to **Footer Widget Area 6** | Nowhere until you place one with a **Widget Area** element, in a footer or a menu panel |
| **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)** | Nowhere until you place one with a **Widget Area** element, in a footer or a menu panel |

"Shown by default" means a **Widget Area** element left on **Default** in that layout shows this area. A layout only shows a widget area when it holds a **Widget Area** element, for example from a template with a sidebar. See [Sidebars](README.md#where-a-sidebar-can-go).

The two **(Legacy)** areas hold the off-canvas menu widgets of sites updated from Kalium 4. On a new site, use the footer areas or any other area in a menu panel instead.

#### Custom post type widget areas

A post type from a plugin or your own code can have a widget area for its archive pages and one for its single pages. Both are off by default.

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Find the post type's group, for example **Projects Post Type**.
3. Make sure the post type's **Manage** switch is on, for example **Manage Projects**.
4. Turn on **Archive Widget Area**, **Single Widget Area**, or both.

The settings save as soon as you change them. The new areas appear in **Appearance** -> **Widgets**, named after the post type, for example **Projects Archive** and **Single Project**. A **Widget Area** element left on **Default** in that post type's layouts shows them.

**Archive Widget Area** shows only for post types that have archive pages or taxonomies. See [Custom Post Types](../../getting-started/theme-settings/custom-post-types.md).

***

### Add widgets to a widget area

You can add widgets on the Widgets screen or in the Customizer. Both change the same widget areas.

{% tabs %}
{% tab title="Widgets screen" %}
1. Go to **Appearance** -> **Widgets**.
2. Click the widget area's name to open it, for example **Blog Archive**.
3. Click the **+** at the end of the area.
4. Pick a block, for example **Search** or **Latest Posts**.
5. Change the block's settings, if needed.
6. Click **Update**.
{% endtab %}

{% tab title="Customizer" %}
1. Go to **Appearance** -> **Customize** -> **Widgets**.
2. Click the widget area, for example **Blog Archive**.
3. Click the **+** in the area.
4. Pick a block.
5. Change the block's settings, if needed.
6. Click **Publish**.

The Customizer lists the widget areas that the page in the preview shows. If an area is missing from the list, browse the preview to a page that shows it, for example the blog for **Blog Archive**.
{% endtab %}
{% endtabs %}

<figure><img src="../../.gitbook/assets/widget-areas-widgets-screen.png" alt="Appearance -> Widgets with Blog Archive open, holding a search form, a Book Club form and Recent Posts, and below it Single Post, Shop Archive, Single Product and Footer Widget Area 1"><figcaption><p>Appearance -> Widgets</p></figcaption></figure>

***

### Place a widget area in a layout

1. Go to **Appearance** -> **Customize** and open the layout's section, for example **Blog** -> **Archive Page**.
2. In the dock, find the row that holds the content.
3. Click **+** (**Add Column**) on the row's title bar to add a column for the sidebar.
4. Click the new column, which reads *Click to add an element*.
5. Click **Widget Area**, under **Core**. Its settings open.
6. Leave **Widget Area** on **Default** to show the page's own area, or pick another one.
7. Open the column's settings and set its **Width**, for example **3/12**, and the content column's, for example **9/12**.
8. Click **Publish**.

<figure><img src="../../.gitbook/assets/widget-areas-archive-builder.png" alt="The Archive Page builder in the dock, with a row holding a 9/12 column with the Posts Loop and a 3/12 column with a Widget Area named Blog Archive, whose settings are open"><figcaption><p>Archive Page builder</p></figcaption></figure>

To start from a ready-made layout instead, apply a template with a sidebar, such as **Sidebar**. See [Templates](../../builder/README.md#templates).

To put the sidebar on the left, drag its column before the content column. See [Move an element](../../builder/README.md#move-an-element).

#### Widget Area settings

The element's **Content** tab holds:

* **Widget Area**: the area it shows. **Default** is the page layout's own widget area, from the table above. On **Pages** and the store's Cart, Checkout and My Account pages there's none, so pick an area there.
* **Widgets Per Row** (per device): sets the widgets side by side, 1 to 6 per row. Leave it empty for one widget under another.
* **Sidebar Style**, in page layouts only: styles the widgets as a sidebar, as set in **Sidebars**. On by default. See [Sidebar Styles](sidebar-styles.md#how-a-widget-area-takes-a-style).

The element also has the settings every element shares, such as **Visible On** and **Show When**. See [Element Settings](../../builder/element-settings.md).

In the dock, a **Widget Area** is named by the area it shows.

***

### Place a widget area in the footer or a menu panel

The footer, the mobile menu, the fullscreen menu and the two off-canvas menus offer the **Widget Area** element too. The header doesn't.

1. Open the footer or the panel in the Customizer, for example **Footer** -> **Global Footer**.
2. Click the **+** on a column's title bar, or on a group's in a panel.
3. Click **Widget Area**.
4. In **Widget Area**, pick an area, for example **Footer Widget Area 1**.
5. Optional: set **Widgets Per Row** to lay the widgets out side by side.
6. Click **Publish**.

These places have no widget area of their own, so **Default** shows nothing there. A **Widget Area** here has no **Sidebar Style**: it takes the colors of its footer row or panel.

The footer's **Widgets** template places **Footer Widget Area 1** with **Widgets Per Row** at 4, 2 on tablets and 1 on phones. See [Footer](../footer/README.md) and [Mobile Menu](../header/mobile-menu.md).
