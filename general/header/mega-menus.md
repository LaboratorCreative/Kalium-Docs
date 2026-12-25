---
description: >-
  Build a wide panel of links, images or text in the Customizer and open it
  under an item of the header's menu.
---

# Mega Menus

A mega menu is a wide panel that opens under an item of the header's menu, with columns of links, images, text or buttons. You build it in the Customizer, then pick it for a menu item. It needs no plugin.

{% hint style="warning" %}
Screenshot needed: add a mega menu from the Links and Image template, pick an image for it, set it on a top-level item of the header's menu, then open the front page on a desktop and hover that item. Show: the header with the open panel under it; crop out the page below the panel. Caption: "A mega menu under the header".
{% endhint %}

If the links are already in your menu, you may not need one. An item with **Dropdown** set to **Columns** shows the items below it side by side. See [Menu](header-layout/menu.md).

### Add a mega menu

1. Go to **Appearance** -> **Customize** -> **Header** -> **Mega Menus**.
2. Click **Add Mega Menu**.
3. Enter a **Title**. In **Start from**, keep **Blank**, which gives you four columns of links to change, or choose a mega menu to copy.
4. Click **Create**. The mega menu is saved at once and its section opens.
5. Build it in **Panel Content** and set its options.
6. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: open Appearance -> Customize -> Header -> Mega Menus on a site with one mega menu and click its name. Show: the section's General tab with Panel Content and Width in the sidebar, the open panel in the preview and its layout in the dock. Caption: "Appearance -> Customize -> Header -> Mega Menus, a mega menu's section".
{% endhint %}

The preview holds the panel open while its section is open, also before a menu item uses it. It needs a page whose header has a horizontal **Menu**. On any other page a note in the section says that the preview can't show the mega menu, so browse to another page.

### Open it under a menu item

1. Go to **Appearance** -> **Menus** and select the menu your header shows.
2. Open a top-level item and set **Dropdown** to **Mega Menu**.
3. Choose your mega menu in the list under it.
4. Click **Save Menu**.

{% hint style="warning" %}
Screenshot needed: open Appearance -> Menus, open a top-level item that has items below it and set Dropdown to Mega Menu with a mega menu chosen. Show: the open item with the Dropdown choices List, Columns and Mega Menu, the list of mega menus and the Edit in the builder and Add New links; crop out the rest of the screen. Caption: "Dropdown on a menu item".
{% endhint %}

**Edit in the builder** opens the chosen mega menu in the Customizer. **Add New** opens the **Mega Menus** list. To see a mega menu you add there, save the menu and load the **Menus** screen again.

Only top-level items have **Dropdown**, and only on this screen, not in the Customizer's own **Menus** section. One mega menu can open under several items, in more than one menu.

In the header, the mega menu replaces the items below that item. Leave them in the menu: [phones](#on-phones) show them.

### Build the panel

**Panel Content** is a layout of rows and groups, built in the dock under the preview. A row holds columns side by side, and a column stacks its elements. [Building a Layout](../../builder/building-a-layout.md) covers adding and arranging them.

You can use any of the header's elements except **Menu Trigger**, plus **Widget Area**.

* **Links**: a **Text** element with one link per line, as the templates have it, or a **Menu** set to a menu of its own. A **Menu** starts vertical here, and its items open no mega menus.
* **Images**: a gray picture marks an **Image** you haven't chosen yet. It shows only while you edit. The site prints nothing there.
* **Content from a page builder**: a **Section** element. See [Inserting a Section](../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).

#### Templates

Click **Templates** to start from a ready panel. Applying one replaces the panel's content.

| Template | What it holds |
| --- | --- |
| **Links** | Four columns, each a heading over a list of links. This is the starting content |
| **Links and Image** | Three columns of links, and an image over a heading |
| **Image Cards** | Four images, each over a heading with a link |
| **Intro and Links** | A heading, a short text and a button beside two columns of links |
| **Compact** | Two columns of links, for a **Custom** width |

### Options

**General** tab, under **Panel**:

* **Width**:
  * **Container** (the default) is as wide as the site's content.
  * **Full Width** spans the whole header, with the content of the panel lined up with the site's.
  * **Custom** opens under its menu item, at a width you set.
* **Custom Width** (shown while **Width** is **Custom**): 600px by default, from 200 to 1200px.

**Style** tab:

* **Background**, **Border Radius** (per device) and **Box Shadow**: empty, they follow the dropdown of the header's **Menu**.
* **Text**: the color of the panel's text, headings and links. Empty, it's the dropdown's link color.
* **Padding** (per device): the **XL** spacing token, 40px, on every side. In **Full Width** the left and right sides follow the site's container.

The dropdown's own look is in the **Submenu** section of the [Menu](header-layout/menu.md) element, on its **Style** tab. The panel takes its **Border** too.

### How it opens

Only the horizontal **Menu** of a header built in the Customizer opens mega menus, with **Include Submenus** on. The same menu in a footer or a menu panel shows its normal submenus.

* It opens on hover or on click, as **Opens On** says in the header's **Menu**. A **Custom** panel also follows **Alignment** and **Flip at the Edge**.
* **Container** and **Full Width** panels hang from the lower edge of the menu's row, in a sticky or transparent header too.
* Opening another item's dropdown closes it, and so does the Escape key.
* A panel taller than the window scrolls inside itself.
* Its images load when it opens, not with the page.

### On phones

At and below the mobile menu's **Breakpoint**, the [Mobile Menu](mobile-menu.md) takes over and shows the items below the menu item as a normal submenu. An item with none is a plain link there, so add the links phones need below it.

A header **Menu** you keep on phones, with **Mobile** on in its **Visible On**, still opens the mega menu.

### Rename, copy or delete a mega menu

The section's title bar has **Rename**, **Duplicate** and **Delete**, which save at once, as for a [view](../../builder/views.md). A mega menu has no switch and no Display Conditions: it shows under the items that pick it. The order of the list changes nothing on the site.

Delete a mega menu, and the items that used it go back to their normal submenu.

If a mega menu doesn't open, see [Header and Menu Problems](../../troubleshooting/header-and-menus.md).

Next, a different header for some pages: [Custom Headers](custom-headers.md).
