---
description: >-
  How a sidebar is put together, the quickest way to add one, and how to
  move, size or hide it.
---

# Sidebars

A sidebar in Kalium is a widget area shown in a column of a page layout. It has three parts: the widgets you add in **Appearance** -> **Widgets**, a **Widget Area** element in a column of the layout, and a sidebar style from **Appearance** -> **Customize** -> **Sidebars** that sets its look.

### Add a sidebar

The quickest way is a template that has one.

1. Go to **Appearance** -> **Customize** and open the layout, for example **Blog** -> **Archive Page**.
2. In the layout's card, click **All Templates**, then **Sidebar**.
3. Confirm *Replace current builder content?*.
4. Click **Publish**.
5. Go to **Appearance** -> **Widgets** and add blocks to the layout's widget area, here **Blog Archive**.

The sidebar shows once its widget area holds a widget.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page with the Sidebar template applied and two or three widgets in Blog Archive. Show: the preview with the posts beside the sidebar, and the dock under it with the 9/12 column holding the Posts Loop and the 3/12 column holding the Widget Area. Caption: "A sidebar is a Widget Area in a column".
{% endhint %}

| Layout | Templates with a sidebar |
| --- | --- |
| Blog [Archive Page](../../post-types/blog/archive-page.md), [Search Page](../../post-types/search-page.md), a custom post type's **Archive Page** | **Sidebar** |
| Blog [Single Page](../../post-types/blog/single-page.md), a custom post type's **Single Page** | **Sidebar**, **Boxed + Sidebar**, **Wide + Sidebar**, **Full Width + Sidebar**, **No Image + Sidebar**, **Documentation** |
| WooCommerce [Product Catalog](../../post-types/woocommerce/product-catalog/README.md) and [Product Page](../../post-types/woocommerce/product-page.md) | **Sidebar** |

A template replaces the whole layout. To keep yours, or to add a sidebar to **Pages**, place the element by hand as shown on [Widget Areas](widget-areas.md).

### Move, size or hide the sidebar

The sidebar's column decides where it sits and how wide it is. Open the layout and:

| To | Do this |
| --- | --- |
| Put it on the other side | Drag its column before or after the content's column in the dock |
| Change its width | Set the column's **Width**, for example **3/12**, and the content column's, **9/12** |
| Change the gap to the content | Set the row's **Horizontal Gap** |
| Show it above the content on phones | Click the **Mobile** icon beside the column's **Order** and set it to **-1** |
| Hide it on phones | Turn off **Mobile** in the column's **Visible On** |

{% hint style="info" %}
Coming from Kalium 4? **Sidebar Width**, **Sidebar Gap**, **Mobile Position** and **Visible On** have left the **Sidebars** section. The sidebar's column sets them now, as in the table above. See [What Changes in Kalium 5](../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
{% endhint %}

The Kalium sidebar of the block editor is something else: the panel of per-page settings described on [Kalium Sidebar](../../other/kalium-sidebar.md).

Next, [Widget Areas](widget-areas.md) lists the areas and the element's settings, and [Sidebar Styles](sidebar-styles.md) covers the look and **Sticky Sidebar**.
