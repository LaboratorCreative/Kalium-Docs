---
description: >-
  The Fullscreen Menu, Off-Canvas Side Menu and Off-Canvas Top Menu: how a
  Menu Trigger opens them, how to build their content, and their options.
---

# Menu Panels

A menu panel is a layout that opens over or beside the page when a visitor clicks the header's hamburger icon. Kalium has three: the **Fullscreen Menu**, the **Off-Canvas Side Menu** and the **Off-Canvas Top Menu**. This page covers how to open one, how to build its content, and the options of each.

The mobile menu works the same way and has its own page: [Mobile Menu](mobile-menu.md).

***

### Add a menu panel

1. Go to **Appearance** -> **Customize** -> **Header** -> **Global Header**, or a header you added.
2. In the Header Layout, add a **Menu Trigger** to a column. It's in the add list's **Site** group.
3. In the trigger's **Opens**, choose **Fullscreen Menu**, **Off-Canvas Side Menu** or **Off-Canvas Top Menu**.
4. In the header's section, under the **Off-Canvas** heading, click the panel's name, for example **Fullscreen Menu**.
5. Build the panel in **Panel Content**, or start from one of its **Templates**.
6. Set the panel's options.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/menu-panels-off-canvas-link.png" alt="The Customizer at Header -> Global Header with a Menu Trigger's settings open in the dock; its Opens list, set to Fullscreen Menu, is marked 1 and the Fullscreen Menu link under the Off-Canvas heading in the sidebar is marked 2"><figcaption><p>Opens on the Menu Trigger and the Fullscreen Menu link</p></figcaption></figure>

Things to know:

* **A panel's link shows only while the header's layout holds a Menu Trigger that opens it.** It appears and disappears as you edit the layout, before you publish. A hidden trigger, or one inside a hidden row or column, doesn't count.
* **The site prints a panel only while the published layout holds its trigger.** A panel you built stays saved after you remove its trigger, and comes back when you add one.
* **Each header has its own panels.** A header you add has its own Fullscreen Menu, Off-Canvas Side Menu and Off-Canvas Top Menu, separate from the Global Header's.
* **Opening a panel's section opens the panel in the preview**, and leaving the section closes it.
* **Below the mobile menu's breakpoint, every Menu Trigger opens the mobile menu** instead of its panel. See [Mobile Menu](mobile-menu.md).

The Menu Trigger's own options, such as its **Label** and **Icon**, are described on [Elements](header-layout/elements.md#menu-trigger).

***

### Build the panel content

Each panel's **Panel Content** is a layout built with the builder, as the header is. See [How the Builder Works](../../builder/README.md).

| Panel | Where you build it | Holds at its root |
| --- | --- | --- |
| **Fullscreen Menu** | The dock under the preview | Rows, with columns inside |
| **Off-Canvas Top Menu** | The dock under the preview | Rows and groups |
| **Off-Canvas Side Menu** | The Customizer sidebar | Groups |

Inside them you can add the header's elements, except **Menu Trigger**, plus **Widget Area**. See [Elements](header-layout/elements.md#the-same-elements-in-the-footer-and-the-panels).

* **In the Fullscreen Menu**, a row's **Text**, **Headings**, **Links** and **Menu Links** colors start at the Site Background color, to read on the panel's Color 1 background.
* **In the Off-Canvas Side Menu**, a Menu starts vertical, with its submenus as an accordion, an arrow caret placed **After Text**. The Language Switcher starts on the **List** design.
* **In the Off-Canvas Side Menu, a group at the root** fills the panel's height. Its **Horizontal Alignment** then sets where its elements sit from top to bottom: **Space Between** puts the last one at the bottom. Two root groups share the height, so the second starts partway down.

#### Templates

Click **Templates** to start the panel from a ready layout. Applying one replaces the panel's content.

| Panel | Templates |
| --- | --- |
| **Fullscreen Menu** | **Left** (the starting content), **Centered**, **Horizontal** and **Split** |
| **Off-Canvas Side Menu** | **Standard** (the starting content) and **Contact** |
| **Off-Canvas Top Menu** | **Standard** (the starting content) and **Columns** |

<figure><img src="../../.gitbook/assets/menu-panels-fullscreen-templates.png" alt="The Fullscreen Menu's Templates tab in the dock, showing the Left, Centered, Horizontal and Split templates"><figcaption><p>Fullscreen Menu, Templates tab</p></figcaption></figure>

***

### Panel options

{% tabs %}
{% tab title="Fullscreen Menu" %}
Fades in over the whole page, inside the site frame. A click on empty space or on a menu link closes it.

**General** tab:

* **Panel Content**: the panel's layout.
* **Animation**: **Effect**, **Stagger** and **Delay**. **Effect** starts on **Fade and Slide from Bottom**. See [Animation](#animation).
* **Close Button**: on by default.
* **Alignment**: the close button on the **Left** or the **Right** (the default).

**Style** tab:

* **Background**: Color 1 at 90% opacity by default. A color, a gradient or an image.
* **Padding** (per device): the **L** Spacing token, 30px, on every side.
* **Close Button**: **Color** (**Normal** and **Hover**), white by default, and **Size** (per device), 25px.
{% endtab %}

{% tab title="Off-Canvas Side Menu" %}
Slides in from the side of the window, over a dimmed page, and moves the page aside a little.

**General** tab:

* **Panel Content**: the panel's layout.
* **Side**: **Left** or **Right** (the default).
* **Width**: 360px by default, from 240 to 800px. On a smaller screen the panel stays within the window.
* **Animation**: **Effect**, **Stagger** and **Delay**. **Effect** starts on **None**.
* **Close Button**: on by default.
* **Position**: the close button **Inside** the panel (the default) or **Outside** it, on the page beside the panel.

**Style** tab:

* **Overlay**: the color over the page, the **Overlay** color from **Styling** -> **Colors** by default.
* **Background**: the Site Background color by default.
* **Padding** (per device): the **M** Spacing token, 20px, on every side.
* **Shift Wrapper**: how far the page moves aside, as a share of the panel's width. 30% by default. Set it to 0 to keep the page still.
* **Close Button**: **Color**, the link hover color by default, and **Size** (per device), 23px.
{% endtab %}

{% tab title="Off-Canvas Top Menu" %}
Opens from the top of the window.

**General** tab:

* **Panel Content**: the panel's layout.
* **Reveal Mode**: **Push** (the default) moves the page down to uncover the panel. **Over** slides the panel down on top of the page.
* **Animation**: **Effect**, **Stagger** and **Delay**. **Effect** starts on **None**.
* **Close Button**: on by default.
* **Alignment**: the close button on the **Left** or the **Right** (the default).

**Style** tab:

* **Overlay**: the color over the page, for **Over** only.
* **Background**: the link color by default.
* **Padding** (per device): the **XL** Spacing token, 40px, above and below, and nothing at the sides.
* **Close Button**: **Color** (**Normal** and **Hover**), white by default, and **Size** (per device), 23px.
{% endtab %}
{% endtabs %}

***

### Animation

Each panel's **Animation** group sets how the elements and the menu items come in once the panel opens. The close button shows with the panel.

* **Effect**: **None**, **Fade**, **Fade and Slide from Left**, **Fade and Slide from Right**, **Fade and Slide from Top**, **Fade and Slide from Bottom** or **Fade and Scale**.
* **Stagger**: the delay between one item and the next, from 0 to 300ms. 0 brings them in together.
* **Delay**: the wait before the first item comes in, from 0 to 1000ms, counted from when the panel starts to open.

**Stagger** and **Delay** show once **Effect** isn't **None**. **Delay** starts at the time the panel itself takes to open: the **Fast** Duration token for the Fullscreen Menu, the **Slow** token for the Off-Canvas Side Menu, and 0 for the Off-Canvas Top Menu. Change the Duration tokens and the panel's opening and its Delay change together. Empty the field to go back to the panel's own default.

Visitors who ask for reduced motion see the panels open without the slides.

***

### Closing a panel

* **The trigger** turns into an X while its panel is open, or an arrow for an Off-Canvas Top Menu in **Push** mode. Click it again to close the panel.
* **The close button**, while **Close Button** is on.
* **Escape**, or a click on the overlay.
* **In the Fullscreen Menu**, a click anywhere but a link, a button or a field, or a click on a menu link.

Only one panel is open at a time. Opening a panel moves keyboard focus into it, and closing it returns focus to the trigger.

***

### Widget areas from an upgraded site

On a site updated from Kalium 4, **Appearance** -> **Widgets** lists two widget areas named **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)**. They hold the widgets the Kalium 4 top and side menus showed.

* **The update places them for you.** Where the old top or side menu showed widgets, its panel gets a **Widget Area** element showing that widget area.
* **They stay editable.** Change their widgets in **Appearance** -> **Widgets** and the panels follow.
* **You can show them anywhere a Widget Area is offered**: in a footer or any menu panel. Pick them in the element's **Widget Area** list.
* **To stop using one**, remove its Widget Area element from the panel, or move its widgets into the panel's layout as builder elements.

A new site has the two widget areas too, empty. See [Widget Areas](../sidebars/widget-areas.md).
