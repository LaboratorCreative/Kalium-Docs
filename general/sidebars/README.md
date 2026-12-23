---
description: >-
  How a sidebar is put together in Kalium: a widget area, a Widget Area element
  in a layout's column, and a sidebar style from Customize -> Sidebars.
---

# Sidebars

A sidebar in Kalium is a **Widget Area** element placed in a column of a page layout, styled by **Sidebars** in the Customizer. This page covers how the parts fit together, where a sidebar can go, and what the Sidebars section controls.

***

### How a sidebar works

A sidebar takes three things:

1. **A widget area with widgets.** You fill it in **Appearance** -> **Widgets**, for example **Blog Archive** or **Single Product**. See [Widget Areas](widget-areas.md).
2. **A Widget Area element in the layout.** It sits in a column beside the content, in the layout of the page that shows it, for example **Blog** -> **Archive Page**. The column decides where the sidebar sits and how wide it is.
3. **A sidebar style.** It sets the sidebar's look and sticky behavior, in **Appearance** -> **Customize** -> **Sidebars**. See [Sidebar Styles](sidebar-styles.md).

Without the first two, no sidebar shows, whatever the style says.

{% hint style="info" %}
**The layout sets the sidebar's size and place.** Its width is its column's **Width**, its gap from the content is the row's **Horizontal Gap**, its place on phones is the columns' order, and the devices it shows on are set with **Visible On**. See [How the Builder Works](../../builder/README.md) and [Element Settings](../../builder/element-settings.md).
{% endhint %}

***

### Where a sidebar can go

A **Widget Area** element can go in any page layout. Left on **Default**, it shows the page's own widget area:

| Layout | Default widget area | Templates with a sidebar |
| --- | --- | --- |
| **Blog** -> **Archive Page** | **Blog Archive** | **Sidebar** |
| **Blog** -> **Single Page** | **Single Post** | **Sidebar**, **Boxed + Sidebar**, **Wide + Sidebar**, **Full Width + Sidebar**, **No Image + Sidebar** and **Documentation** |
| **Search Page** | **Blog Archive** | **Sidebar** |
| A custom post type's **Archive Page** and **Single Page** | Its own, once you switch it on (see [Widget Areas](widget-areas.md#custom-post-type-widget-areas)) | The same as the blog's |
| **WooCommerce** -> **Product Catalog** | **Shop Archive** | **Sidebar** |
| **WooCommerce** -> **Product Page** | **Single Product** | **Sidebar** |
| **Pages**, and the store's Cart, Checkout and My Account pages | None, so pick a widget area in the element | None |

The quickest way to add a sidebar is to apply one of these templates to the layout. To add one to a layout you've already built, see [Place a widget area in a layout](widget-areas.md#place-a-widget-area-in-a-layout).

The footer and the menu panels take a **Widget Area** element too, but it isn't styled as a sidebar there. The header doesn't offer one.

***

### The Sidebars section

Go to **Appearance** -> **Customize** -> **Sidebars**, in the **General Options** group.

With one sidebar style, the section shows that style's options directly, on two tabs:

* **General**: **Type**, **Inner Spacing**, **Widgets Vertical Spacing**, **Separate Widgets**, and **Sticky Sidebar** with **Sticky Behavior**, **Last Widgets** and **Offset From Top**.
* **Style**: the **Text** colors, the **Typography** of the widgets' titles and content, and the **Container**'s **Background**, **Border**, **Shadow** and **Border Radius**.

Once you add a second style, the section lists **Global Sidebar Style**, the styles you added, and **Add Sidebar Style**. Each added style applies where its Display Conditions match, and **Global Sidebar Style** everywhere else.

Every option, and the steps to add a style, are on [Sidebar Styles](sidebar-styles.md).

<figure><img src="../../.gitbook/assets/sidebars-global-general.png" alt="The global sidebar style open in Appearance -> Customize -> Sidebars, General tab, with the Duplicate icon in the title bar, Type, Widgets Vertical Spacing and the Sticky Sidebar switch"><figcaption><p>Appearance -> Customize -> Sidebars</p></figcaption></figure>

{% hint style="info" %}
To open the style a sidebar uses, point at the sidebar in the Customizer preview and click its edit button, for example **Edit Sidebars**.
{% endhint %}

***

### In this section

{% content-ref url="sidebar-styles.md" %}
[sidebar-styles.md](sidebar-styles.md)
{% endcontent-ref %}

{% content-ref url="widget-areas.md" %}
[widget-areas.md](widget-areas.md)
{% endcontent-ref %}

{% content-ref url="troubleshooting-sidebar.md" %}
[troubleshooting-sidebar.md](troubleshooting-sidebar.md)
{% endcontent-ref %}
