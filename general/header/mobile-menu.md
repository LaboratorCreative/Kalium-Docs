---
description: >-
  The menu phones and small screens get: its content, how it opens, the
  breakpoint, where its toggle sits and how it looks.
---

# Mobile Menu

At and below a set screen width, the header hides its menu and shows a toggle. The toggle opens the mobile menu, a panel with its own content. By default it slides in from the left at 768px and below.

### Set up the menu phones show

The mobile menu has a menu location of its own, **Mobile Menu**. The header's menu sits in **Main Menu**.

1. Go to **Appearance** -> **Menus** and open your menu.
2. Under **Menu Settings**, tick **Mobile Menu**. Keep **Main Menu** ticked to use one menu for both.
3. Click **Save Menu**.

{% hint style="info" %}
With no menu in the **Mobile Menu** location, phones list the site's pages in place of your menu.
{% endhint %}

### Open the Mobile Menu section

1. Go to **Appearance** -> **Customize** -> **Header** -> **Global Header**.
2. Click **Mobile Menu**.

The preview switches to the mobile device and opens the mobile menu, so you see each change. Leaving the section closes the menu and restores the device.

<figure><img src="../../.gitbook/assets/mobile-menu-section.png" alt="The Mobile Menu section of the Global Header, General tab, with the Layout builder holding a Menu group and a Search group, and the Type choices Dropdown, Fullscreen and Off-Canvas below it, beside the open Off-Canvas mobile menu in the mobile preview"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Mobile Menu</p></figcaption></figure>

A custom header's **Mobile Menu** section starts with **Inherit from Global Header**, on by default: the header uses the Global Header's mobile menu, breakpoint included. Turn it off to give that header a mobile menu of its own.

### Build the mobile menu

**Layout**, first on the **General** tab, is the mobile menu's content. Its builder is in the Customizer sidebar and works like the one in the dock.

The layout holds groups. Click **Add Element** under it to add one, then add elements inside the group: any of the header's elements except **Menu Trigger**, plus **Widget Area**. Click an element's name to open its settings.

The starting layout is one group holding a **Menu** set to **Mobile Menu (location)**. To show the header's menu, set that **Menu** to **Main Menu (location)**. A **Menu** added here starts vertical, with its submenus as an accordion. Items that open columns or a [mega menu](mega-menus.md) in the header show their normal submenu here. See [Menu](header-layout/menu.md).

#### Templates

Click **Templates** to start from a ready layout. Applying one replaces the layout.

| Template | What it holds |
| --- | --- |
| **Standard** | The **Menu** alone. This is the starting layout. |
| **Search** | A full width search field above the **Menu**. |
| **Social Icons** | **Social Icons** under the **Menu**. |
| **Centered** | The **Menu** and its content centered. |
| **Contact** | The **Menu** above phone and email lines. |
| **Call to Action** | The **Menu** above a full width *Get Started* button. |

{% hint style="warning" %}
Screenshot needed: open Header -> Global Header -> Mobile Menu and click Templates above the Layout. Show: the six templates, Standard, Search, Social Icons, Centered, Contact and Call to Action; crop out the preview. Caption: "Mobile Menu templates".
{% endhint %}

#### Put items at the bottom of the panel

To pin social icons or a language switcher to the bottom, put them in the same group as the **Menu** and set the group's **Horizontal Alignment** to **Space Between**. In a group stacked from top to bottom that setting works vertically, and it sends the last element to the bottom. Wrap several bottom items in a nested group with **Direction** set to **Stack**.

A second group at the root doesn't do this. Root groups share the panel's height, so the second one starts partway down.

### Type

**Type** sets how the mobile menu opens.

| Type | Opens | Its options |
| --- | --- | --- |
| **Dropdown** | Under the header | **Reveal Mode** and, for **Over**, **Height** |
| **Fullscreen** | Over the whole page | |
| **Off-Canvas** (the default) | From the side, over a dimmed page | **Side**, **Width** and **Shift Wrapper** |

{% hint style="warning" %}
Screenshot needed: open the front page at phone width with the mobile menu open, once for each Type. Show: three phone-width captures side by side, Dropdown, Fullscreen and Off-Canvas, each with the menu open. Caption: "The three mobile menu types".
{% endhint %}

#### Dropdown

* **Reveal Mode**: **Over** (the default) opens the menu on top of the page. **Push** opens it in the page and moves the content down.
* **Height**: for **Over**, **Content** (the default) is as tall as the menu, and **Full** reaches the bottom of the screen.

A dropdown follows a sticky or transparent header, and the header stays usable while it's open.

#### Off-Canvas

* **Side**: **Left** (the default) or **Right**.
* **Width**: 280px by default, from 240 to 600px or from 50 to 100%. On a smaller screen the panel stays within the window.
* **Shift Wrapper**: how far the page moves aside as the panel opens, as a share of the panel's width. 30% by default, and 0 keeps the page still. Hidden while **Open Effect** is **None** or **Fade**.

### Animation

* **Open Effect**: how the menu opens. **None**, **Fade**, and by type **Wipe** or **Slide** for **Dropdown**, **Slide** for **Off-Canvas** and **Scale** for **Fullscreen**. Each type starts on its own: **Wipe** for **Dropdown**, **Slide** for **Off-Canvas** and **Fade** for **Fullscreen**.
* **Items Effect**: how the elements and the menu items come in. **None** (the default), **Fade**, **Fade and Slide from Left**, **Fade and Slide from Right**, **Fade and Slide from Top**, **Fade and Slide from Bottom** or **Fade and Scale**.
* **Stagger**: the delay between one item and the next, from 0 to 300ms.
* **Delay**: the wait before the first item, from 0 to 1000ms. It starts on **Auto**, the time the menu takes to open.

**Stagger** and **Delay** show once **Items Effect** is set.

### Close Button

For the **Off-Canvas** and **Fullscreen** types.

* **Close Button**: off by default. Without it, visitors close the menu with the toggle or the Escape key, or by tapping the overlay of an **Off-Canvas** menu.
* **Position**: for **Off-Canvas**, **Inside** the panel or **Outside** it (the default), on the page beside the panel.
* **Alignment**: **Left** or **Right** (the default), for **Fullscreen** and for **Off-Canvas** with **Position** set to **Inside**.

### Breakpoint

**Breakpoint**, last on the **General** tab, is the screen width at and below which the header hands over to the mobile menu: 768px by default, from 320 to 1600px.

At and below it:

* A header's **Menu** hides, unless **Mobile** is on in its **Visible On**.
* A **Menu Trigger** set to **Mobile Menu** shows. Above the breakpoint it's hidden.
* Every **Menu Trigger** opens the mobile menu, whatever its **Opens** says.
* A **Menu** whose submenus open on **Hover, Click on Mobile** opens them on click.

Raise it if your menu wraps onto two lines on tablets. Lower it if your menu is short enough to stay in the header on smaller screens.

{% hint style="info" %}
**Visible On** has its own device widths, which match the breakpoint only at 768px. An element hidden on **Mobile** doesn't follow a **Breakpoint** you change.
{% endhint %}

### Where the toggle appears

The mobile menu opens from a toggle in the header, the hamburger icon. Which element becomes the toggle depends on the header:

* A **Menu Trigger** set to **Mobile Menu** is the toggle, wherever you place it. The **Top Bar**, **Shop** and **Call to Action** header templates put one last in the right column.
* Any other **Menu Trigger** opens the mobile menu too, below the breakpoint. A header with a **Fullscreen Menu** trigger needs no second toggle.
* In a header with no **Menu Trigger**, one of its menus turns into the toggle, in the same place and in the menu's link colors. It's the last **Menu** of the **Main Row**, or the last in the header if that row has none. Only a visible **Menu** with **Mobile** off in its **Visible On** counts.

{% hint style="warning" %}
Screenshot needed: open the front page of a site with the Standard header at phone width, mobile menu closed. Show: the header only, with the logo on the left and the toggle on the right. Caption: "The toggle in the header on a phone".
{% endhint %}

To put the toggle somewhere else:

1. Open the header's **Header Layout**.
2. Add a **Menu Trigger** where the toggle should be.
3. Set its **Opens** to **Mobile Menu**.
4. Click **Publish**.

The trigger's label, icon and colors are on [Elements](header-layout/elements.md#menu-trigger).

### Style

The **Style** tab of the **Mobile Menu** section:

* **Overlay**: the color over the page, for **Off-Canvas** and a **Dropdown** that opens **Over**. The theme's **Overlay** color by default.
* **Overlay Blur**: blurs the page behind the menu, from 0 to 10px, for every type but a **Dropdown** that opens with **Push**. A **Fullscreen** menu shows it only through a see-through **Background**.
* **Background**: empty, each type keeps its own: the **Site Background**, or **Color 1** at 90% for **Fullscreen**.
* **Padding** (per device): empty, each type keeps its own: the **M** spacing token, or **L** for **Fullscreen**.
* **Text**: the color of text and headings in the menu.
* **Links**: **Normal**, **Hover** and **Active**. It colors the menus inside too, while their own **Link** colors are left alone.
* **Close Button**: **Color** (**Normal** and **Hover**) and **Size** (per device), 23px, or 25px for **Fullscreen**.

{% hint style="warning" %}
Screenshot needed: open Header -> Global Header -> Mobile Menu and click the Style tab. Show: Overlay, Overlay Blur, Background, Padding, Text, Links and the Close Button's Color and Size, beside the open mobile menu in the preview. Caption: "Mobile Menu, Style tab".
{% endhint %}

If the menu doesn't open or shows at the wrong width, see [Header and Menu Problems](../../troubleshooting/header-and-menus.md).

Next, the menus a **Menu Trigger** opens on larger screens: [Menu Panels](menu-panels.md).
