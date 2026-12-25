---
description: >-
  The Fullscreen Menu, the Off-Canvas Side Menu and the Off-Canvas Top Menu:
  opening one from the header, building its content, and each panel's options.
---

# Menu Panels

A menu panel is a layout that opens over or beside the page when a visitor clicks the header's hamburger icon. Kalium has three: the **Fullscreen Menu**, the **Off-Canvas Side Menu** and the **Off-Canvas Top Menu**. At and below the mobile menu's breakpoint, the same icon opens the [Mobile Menu](mobile-menu.md).

{% hint style="warning" %}
Screenshot needed: open the front page on a desktop with each panel open in turn, each on its starting content. Show: three captures, the Fullscreen Menu over the page, the Off-Canvas Side Menu at the right over a dimmed page, and the Off-Canvas Top Menu above the pushed-down page. Caption: "Fullscreen Menu, Off-Canvas Side Menu and Off-Canvas Top Menu".
{% endhint %}

### Add a menu panel

The quickest way is a header template: **Fullscreen**, **Off-Canvas Side** or **Off-Canvas Top** on [Header Layout](header-layout/README.md). To add a panel to the header you have:

1. Go to **Appearance** -> **Customize** -> **Header** -> **Global Header**, or a custom header.
2. In the dock, add a **Menu Trigger** to a column. It's in the add list's **Site** group.
3. In the trigger's **Opens**, choose **Fullscreen Menu**, **Off-Canvas Side Menu** or **Off-Canvas Top Menu**.
4. In the sidebar, under the **Off-Canvas** heading, click the panel's name.
5. Build the panel in **Panel Content**, or start from one of its **Templates**.
6. Set the panel's options.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/menu-panels-off-canvas-link.png" alt="The Customizer at Header -> Global Header with a Menu Trigger's settings open in the dock; its Opens list, set to Fullscreen Menu, is marked 1 and the Fullscreen Menu link under the Off-Canvas heading in the sidebar is marked 2"><figcaption><p>Opens on the Menu Trigger and the Fullscreen Menu link</p></figcaption></figure>

A panel's link under **Off-Canvas** shows only while the header's layout holds a **Menu Trigger** that opens it. A hidden trigger, or one in a hidden row or column, doesn't count. Remove the trigger and the site stops printing the panel, but what you built stays saved and comes back with the next trigger.

Each header has its own three panels. Opening a panel's section opens the panel in the preview.

### Build the panel content

**Panel Content** is a layout, built as the header is.

| Panel | Where you build it | Holds at its root |
| --- | --- | --- |
| **Fullscreen Menu** | The dock under the preview | Rows, with columns inside |
| **Off-Canvas Top Menu** | The dock under the preview | Rows and groups |
| **Off-Canvas Side Menu** | The Customizer sidebar | Groups |

Inside them you can add any of the header's elements except **Menu Trigger**, plus **Widget Area**.

* In the **Fullscreen Menu**, a row's **Text**, **Headings**, **Links** and **Menu Links** colors start at the **Site Background** color, to read on the panel's **Color 1** background.
* In the **Off-Canvas Side Menu**, a **Menu** starts vertical, with its submenus as an accordion and an arrow caret after the text.
* In the **Off-Canvas Side Menu**, a root group fills the panel's height. To pin an element to the bottom, keep it in the same group as the **Menu** and set the group's **Horizontal Alignment** to **Space Between**. Two root groups share the height, so the second starts partway down.

{% hint style="warning" %}
Screenshot needed: add a Menu Trigger set to Off-Canvas Side Menu, then open Header -> Global Header -> Off-Canvas Side Menu. Show: the sidebar with Panel Content's builder holding a group with a Menu, and the open panel in the preview. Caption: "Off-Canvas Side Menu, Panel Content".
{% endhint %}

#### Templates

Click **Templates** to start the panel from a ready layout. Applying one replaces the panel's content.

| Panel | Templates |
| --- | --- |
| **Fullscreen Menu** | **Left** (the starting content), **Centered**, **Horizontal** and **Split** |
| **Off-Canvas Side Menu** | **Standard** (the starting content) and **Contact** |
| **Off-Canvas Top Menu** | **Standard** (the starting content) and **Columns** |

<figure><img src="../../.gitbook/assets/menu-panels-fullscreen-templates.png" alt="The Fullscreen Menu's Templates tab in the dock, showing the Left, Centered, Horizontal and Split templates"><figcaption><p>Fullscreen Menu, Templates tab</p></figcaption></figure>

### Panel options

{% tabs %}
{% tab title="Fullscreen Menu" %}
Fades in over the whole page, inside the site frame. A click on empty space or on a menu link closes it.

**General** tab:

* **Panel Content**: the panel's layout.
* **Animation**: **Effect**, **Stagger** and **Delay**. **Effect** starts on **Fade and Slide from Bottom**.
* **Close Button**: on by default.
* **Alignment**: the close button on the **Left** or the **Right** (the default).

**Style** tab:

* **Background**: **Color 1** at 90% opacity by default. A color, a gradient or an image.
* **Padding** (per device): the **L** spacing token, 30px, on every side.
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
* **Background**: the **Site Background** color by default.
* **Padding** (per device): the **M** spacing token, 20px, on every side.
* **Shift Wrapper**: how far the page moves aside, as a share of the panel's width. 30% by default, and 0 keeps the page still.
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
* **Padding** (per device): the **XL** spacing token, 40px, above and below, and nothing at the sides.
* **Close Button**: **Color** (**Normal** and **Hover**), white by default, and **Size** (per device), 23px.
{% endtab %}
{% endtabs %}

### Animation

A panel's **Animation** sets how its elements and menu items come in once it opens.

* **Effect**: **None**, **Fade**, **Fade and Slide from Left**, **Fade and Slide from Right**, **Fade and Slide from Top**, **Fade and Slide from Bottom** or **Fade and Scale**.
* **Stagger**: the delay between one item and the next, from 0 to 300ms. 0 brings them in together.
* **Delay**: the wait before the first item, from 0 to 1000ms, counted from when the panel starts to open.

**Stagger** and **Delay** show once **Effect** is set. **Delay** starts at the time the panel takes to open: the **Fast** duration token for the **Fullscreen Menu**, **Slow** for the **Off-Canvas Side Menu**, and 0 for the **Off-Canvas Top Menu**. Change a duration token and the panel's opening and its **Delay** change together. Empty the field to go back to that default.

Visitors who ask their device for reduced motion see the panels open without the slides.

### Closing a panel

A visitor closes a panel in any of these ways:

* The trigger, which turns into an X while its panel is open, or an arrow for an **Off-Canvas Top Menu** in **Push** mode.
* The close button, while **Close Button** is on.
* The Escape key, or a click on the overlay.
* In the **Fullscreen Menu**, a click on a menu link or anywhere but a link, a button or a field.

Only one panel is open at a time. Opening a panel moves keyboard focus into it, and closing it returns focus to the trigger.

While an **Off-Canvas Top Menu** in **Push** mode is open, a sticky header stops sticking until the panel closes.

Next, wide panels that open under the menu's own items: [Mega Menus](mega-menus.md).
