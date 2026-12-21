---
description: >-
  The menu small screens get: its layout and templates, its type, the
  breakpoint, where its toggle appears, and its styling.
---

# Mobile Menu

At and below a set screen width, the header hands its navigation over to the mobile menu, a panel that opens from a toggle. This page covers building the mobile menu, its type and options, the breakpoint, where the toggle appears, and its styling.

***

### Open the Mobile Menu section

1. Go to **Appearance** -> **Customize** -> **Header** -> **Global Header**.
2. Click **Mobile Menu**, after **Sticky Header** and **Transparent Header**.

The preview switches to the mobile device and opens the mobile menu, so you see your changes as you make them. Leaving the section closes it and restores the device.

<figure><img src="../../.gitbook/assets/mobile-menu-section.png" alt="The Mobile Menu section of the Global Header, General tab, with the Layout builder holding a Menu group and a Search group, and the Type choices Dropdown, Fullscreen and Off-Canvas below it, beside the open Off-Canvas mobile menu in the mobile preview"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Mobile Menu</p></figcaption></figure>

#### On a header you added

A header you add has a **Mobile Menu** section too, with **Inherit from Global Header** at the top. It's on by default: the header uses the Global Header's mobile menu, with its layout, its options and its **Breakpoint**, and the section shows only the switch.

Turn it off to give the header a mobile menu of its own. The section then shows the same options as the Global Header's. See [Custom Headers](custom-headers.md).

***

### Build the mobile menu

The **Layout**, at the top of the **General** tab, is the mobile menu's content, built with the builder in the Customizer sidebar. See [How the Builder Works](../../builder/README.md).

* **At its root, the layout holds groups.** Click **Add Element** under the layout to add one.
* **Inside a group** you can add the header's elements, except **Menu Trigger**, plus **Widget Area**. See [Elements](header-layout/elements.md#the-same-elements-in-the-footer-and-the-panels).
* **A Menu added here** starts vertical, with its submenus as an accordion and an arrow caret. The Language Switcher starts on the **List** design. See [Menu](header-layout/menu.md).
* **Adding an element leaves its settings closed.** Click its name to open them.

The starting layout is one group holding a Menu set to the **Mobile Menu (location)**. Assign a menu to that location in **Appearance** -> **Menus**. To show the header's menu instead, set the Menu to **Main Menu (location)**.

#### Templates

Click **Templates** to start from a ready layout. Applying one replaces the layout.

* **Standard**: the Menu alone. This is the starting layout.
* **Search**: a full width search field above the Menu.
* **Social Icons**: Social Icons under the Menu.
* **Centered**: the Menu and its content centered.
* **Contact**: the Menu above phone and email lines.
* **Call to Action**: the Menu above a full width *Get Started* button.

#### Groups and the bottom of the panel

In a **Fullscreen** or **Off-Canvas** menu, or a **Dropdown** of **Full** height, each group at the root grows to share the panel's height. In a group stacked from top to bottom, **Horizontal Alignment** works vertically:

* **Space Between** puts the group's last element at the bottom of the panel, for example social icons or a language switcher under the menu. The templates do it this way.
* **A second group at the root** starts partway down the panel, since the two share the height. To pin items to the bottom, put them in the same group as the Menu and use **Space Between**. Wrap several bottom items in a nested group with **Direction** **Stack**.

On a site updated from Kalium 4, the old Main Content and Footer Content are two root groups. The first has a **Height** of 100%, so the second one stays at the bottom, as in Kalium 4.

***

### Type

**Type** sets how the mobile menu opens. Each type shows its own options below it.

| Type | Opens | Its options |
| --- | --- | --- |
| **Dropdown** | Under the header | **Reveal Mode** and, for **Over**, **Height** |
| **Fullscreen** | Over the whole page | |
| **Off-Canvas** (the default) | From the side, over a dimmed page | **Side**, **Width** and **Shift Wrapper** |

**Dropdown**:

* **Reveal Mode**: **Over** (the default) opens the menu on top of the page. **Push** opens it in the page, moving the content down.
* **Height**: for **Over**, **Content** (the default) is as tall as the menu, and **Full** reaches the bottom of the screen whatever the menu holds.

The dropdown follows a sticky or transparent header, and leaves the header usable while it's open.

**Off-Canvas**:

* **Side**: **Left** (the default) or **Right**.
* **Width**: 280px by default, from 240 to 600px or from 50 to 100%. On a smaller screen the panel stays within the window.
* **Shift Wrapper**: how far the page moves aside, as a share of the panel's width, 30% by default. The panel pushes the page: both move together until the page has moved its share, and the same on the way back. It's hidden while **Open Effect** is **None** or **Fade**. Set it to 0 to keep the page still.

***

### Animation

* **Open Effect**: how the menu itself opens: **None**, **Fade**, and by type **Wipe** and **Slide** for **Dropdown**, **Slide** for **Off-Canvas** and **Scale** for **Fullscreen**. The default is each type's own effect: **Wipe** for **Dropdown**, **Slide** for **Off-Canvas** and **Fade** for **Fullscreen**.
* **Items Effect**: how the elements and the menu items come in: **None** (the default), **Fade**, **Fade and Slide from Left**, **Fade and Slide from Right**, **Fade and Slide from Top**, **Fade and Slide from Bottom** or **Fade and Scale**.
* **Stagger** and **Delay**: the delay between items and the wait before the first one, shown once **Items Effect** isn't **None**. **Delay** starts on **Auto**, the time the menu takes to open, and counts from when the menu starts to open.

They work as a menu panel's Animation does. See [Menu Panels](menu-panels.md#animation).

***

### Close Button

For the **Off-Canvas** and **Fullscreen** types.

* **Close Button**: off by default. Without it, visitors close the menu with the toggle or the Escape key, or by tapping the overlay of an **Off-Canvas** menu.
* **Position**: for **Off-Canvas**, **Inside** the panel or **Outside** it (the default), on the page beside the panel.
* **Alignment**: **Left** or **Right** (the default), for **Fullscreen**, or **Off-Canvas** with **Position** **Inside**.

Its color and size are on the Style tab.

***

### Breakpoint

**Breakpoint**, last on the **General** tab, is the screen width at and below which the header hands over to the mobile menu. It's 768px by default, from 320 to 1600px.

At and below the breakpoint:

* **Header Menus hide**, unless **Mobile** is on in their **Visible On**.
* **Menu Triggers set to Mobile Menu show.** Above the breakpoint they're hidden.
* **Every Menu Trigger opens the mobile menu**, whatever its **Opens** says.
* **Menus whose submenus open on Hover, Click on Mobile** open them on click.

Raise it if your menu wraps onto two lines on tablets. Lower it if your menu is short and should stay in the header on smaller screens.

{% hint style="info" %}
**Visible On** uses its own device widths, which match the breakpoint only at the default 768px. If you change **Breakpoint**, an element hidden on **Mobile** doesn't follow it.
{% endhint %}

***

### Where the toggle appears

The mobile menu opens from a toggle in the header, the hamburger icon:

* **A Menu Trigger set to Mobile Menu** is the toggle, wherever you place it. It shows only at and below the breakpoint. The **Top Bar**, **Shop** and **Call to Action** header templates put one last in the right column, after Search, Cart and the Button.
* **Any other Menu Trigger** opens the mobile menu too, below the breakpoint. A header with a Fullscreen Menu trigger needs no second toggle.
* **A header with no Menu Trigger** still gets a toggle: below the breakpoint, one of its Menus turns into the toggle, in the same place, drawn in the Menu's link colors. It's the last Menu of the **Main Row**, or the last in the header if the main row has none, counting only Menus that are visible and have **Mobile** off in their **Visible On**.

To put the toggle somewhere else:

1. Open the header's Header Layout.
2. Add a **Menu Trigger** where the toggle should be, for example at the end of the Main Row's last column.
3. Set its **Opens** to **Mobile Menu**.
4. Click **Publish**.

The trigger's **Label**, **Icon** and colors are on [Elements](header-layout/elements.md#menu-trigger).

***

### Style

The **Style** tab of the Mobile Menu section:

* **Overlay**: the color over the page, for **Off-Canvas** and a **Dropdown** that opens **Over**. The theme's **Overlay** color by default.
* **Overlay Blur**: blurs the page behind the menu, from 0 to 10px, for **Off-Canvas**, a **Dropdown** that opens **Over** and **Fullscreen**. A Fullscreen menu shows it only through a see-through **Background**.
* **Background**: empty, each type keeps its own: the Site Background, or Color 1 at 90% for **Fullscreen**.
* **Padding** (per device): empty, each type keeps its own: the **M** Spacing token, or **L** for **Fullscreen**.
* **Text**: the color of text and headings in the menu.
* **Links**: **Normal**, **Hover** and **Active**. It also colors the Menus inside, while their own **Link** colors are left at their defaults.
* **Close Button**: **Color** (**Normal** and **Hover**) and **Size** (per device), 23px, or 25px for **Fullscreen**.

***

### Common questions

<details>

<summary>The menu shows at the wrong screen width</summary>

Change **Breakpoint** in the header's Mobile Menu section. On a header you added, check **Inherit from Global Header**: while it's on, the Global Header's breakpoint applies.

</details>

<details>

<summary>There's no toggle on mobile</summary>

Check that the header holds a Menu Trigger, or a Menu set to **Hide** on mobile and visible on **Mobile**. A header switched off, or no header at all on a page, means no mobile menu either.

</details>

<details>

<summary>The bottom items sit in the middle of the panel</summary>

They're in a second root group. Move them into the Menu's group and set its **Horizontal Alignment** to **Space Between**.

</details>

{% content-ref url="../../troubleshooting/header-and-menus.md" %}
[header-and-menus.md](../../troubleshooting/header-and-menus.md)
{% endcontent-ref %}
