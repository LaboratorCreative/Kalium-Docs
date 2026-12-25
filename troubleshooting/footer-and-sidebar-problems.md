---
description: >-
  Fixes for a footer that doesn't show or is the wrong one, and for a sidebar
  that doesn't show, has the wrong widgets, ignores its style or won't stick.
---

# Footer and Sidebar Problems

### The footer doesn't show

Check these in order.

1. **Global Footer** is switched off. Go to **Appearance** -> **Customize** -> **Footer**, turn on its switch and click **Publish**.
2. The page's own **Footer** setting is on **Hide**. Edit the page, click the **Kalium** icon and set **Footer** back to **Inherit** in the **Footer** panel. Set on the Shop page, **Hide** also covers the shop's category and tag archives, and on the posts page the blog.
3. A Page template part replaces the page and has **Show Footer** turned off. Edit the template part in **Kalium** -> **Template Parts** and turn it on.
4. **Maintenance Mode** is on. Its page has no header or footer.
5. The page is a portfolio item of the **Fullscreen** type, which has no footer.
6. The footer is empty. A footer whose rows hold nothing takes no space on the page, so add an element or apply a template.

Which footer a page gets is explained on [Custom Footers](../general/footer/custom-footers.md#which-footer-a-page-gets).

### The wrong footer shows, or my changes show on some pages only

Another footer wins on those pages: a custom footer whose conditions match, or a Footer template part.

1. In the Customizer, browse the preview to the page.
2. Point at the footer and click the edit button over it. The footer that page uses opens.
3. Edit that footer, or change its **Display Conditions** or its place in the **Footer** list. The last custom footer that matches wins.

A footer that isn't in the **Footer** list is a Footer template part. Find it under the **Footers** tab of **Kalium** -> **Template Parts** and edit it, or its conditions, there.

### A widget area in the footer is blank

1. Open the footer and click the **Widget Area** element. If **Widget Area** reads **Default**, pick an area, for example **Footer Widget Area 1 (Legacy)**. A footer has no default area.
2. Go to **Appearance** -> **Widgets** and check that the area holds widgets.

See [Footer Layout](../general/footer/footer-layout.md#widgets-in-the-footer).

### The sidebar doesn't show

A sidebar is a **Widget Area** element in a page layout, so most of the causes are in the layout. The most likely first:

1. The layout has no **Widget Area** element. **Sidebars** in the Customizer only styles sidebars, and the default templates have none. Apply a template with a sidebar or add the element by hand: see [Sidebars](../general/sidebars/README.md).
2. The widget area has no widgets. An empty area prints nothing. Add widgets in **Appearance** -> **Widgets** to the area the element shows, which is the name it has in the dock. On the search page that's **Blog Archive**.
3. The element is on **Default** where the page has no area: **Pages**, the store's Cart, Checkout and My Account pages, and a custom post type whose widget areas aren't switched on. Pick an area in **Widget Area**.
4. The element, its column or its row is hidden. Check each for **Hide**, for a device turned off in **Visible On**, and for **Show When** rules that don't match the page. In the dock, a grayed-out name means hidden and a funnel means **Show When** rules.
5. Another view shows on that page, and its layout has no **Widget Area**. Browse the preview to the page, open its section and add the element to the view that matches. See [Views](../builder/views.md).

In the shop, a **Filters Toggle** can also hide the sidebar, and on tablets and phones it turns the sidebar into a panel that opens from a button. See [Shop Problems](shop-problems.md).

### The sidebar shows the wrong widgets

The element shows another area than you expect. On **Default** it shows the layout's own: **Blog Archive** on the blog's archives and the search page, **Single Post** on posts, **Shop Archive** and **Single Product** in the store. Open the element and pick the area in **Widget Area**. [Widget Areas](../general/sidebars/widget-areas.md) lists them.

### The sidebar ignores the Sidebars settings

1. **Sidebar Style** is off on the element. Open the **Widget Area** and turn it on, in the **Content** tab.
2. Another sidebar style applies on that page. Point at the sidebar in the Customizer's preview and click its edit button to open the style in use.
3. The option needs **Type 2**. **Inner Spacing**, **Separate Widgets** and the **Container** options do nothing on **Type 1**.
4. The widget titles keep their font. A block widget's title is its first **Heading** block, so start the widget with one.
5. The widget area is in the footer or a menu panel, where sidebar styles never apply. Style it with its row's colors and the element's own **Typography** and **Padding**, on the **Advanced** tab.

The options are on [Sidebar Styles](../general/sidebars/sidebar-styles.md).

### A sidebar style I added applies nowhere

1. It has no Display Conditions. Open the style and add at least one under **Display Conditions**.
2. Its switch is off in the **Sidebars** list.
3. A style lower in the list matches the same page, and the lower one wins. Drag your style below it.

Click **Publish** after the first two. The new order saves by itself.

### A new sidebar style doesn't look like the global one

A style started from **Blank** takes the theme's defaults, and an option you leave untouched never follows **Global Sidebar Style**. Set the options in the new style, or delete it and add it again with **Start from** on **Global Sidebar Style**.

### The sticky sidebar doesn't stick

1. The screen is narrower than 992px. The sidebar sticks on wider screens only.
2. **Sticky Sidebar** is on in another style than the one the page uses, or **Sidebar Style** is off on the **Widget Area**. Point at the sidebar in the preview and click its edit button to open the style in use.
3. The sidebar's column isn't set to stack. In a layout you built yourself, open the sidebar column's settings and set **Direction** to **Stack**. The **Sidebar** templates set it already.
4. The row aligns its columns to the **Top**, **Center** or **Bottom**. Set the row's **Vertical Alignment** back to **Default**, so the sidebar's column is as tall as the content.
5. The content beside the sidebar is no taller than the sidebar, which leaves it no room to move.

**Sticky Sidebar** and its options are on [Sidebar Styles](../general/sidebars/sidebar-styles.md).
