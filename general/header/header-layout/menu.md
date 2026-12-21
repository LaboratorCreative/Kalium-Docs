---
description: >-
  The Menu element: which menu it shows, its display, submenus, carets, item
  states, colors and how it behaves on mobile.
---

# Menu

The **Menu** element prints a WordPress menu in a header, a footer or a menu panel. This page covers which menu it shows, how its submenus open, its carets, the look of its items in each state, and what it does on mobile.

The settings every element shares, such as **Visible On**, Margin and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md).

<figure><img src="../../../.gitbook/assets/menu-content-tab.png" alt="The Menu element's settings, Content tab, showing Menu, Direction, Include Submenus and the Submenu section"><figcaption><p>Menu element, Content tab</p></figcaption></figure>

***

### Add a menu to the header

1. Create the menu in **Appearance** -> **Menus**, and assign it to the **Main Menu** location.
2. Go to **Appearance** -> **Customize** -> **Header** -> **Global Header**.
3. In the Header Layout, in the dock, click the **+** at the top of the column that should hold the menu.
4. Pick **Menu**, in the **Site** group.
5. In **Menu**, choose **Main Menu (location)**, or the menu itself.
6. Click **Publish**.

The **Menu** list holds the theme's two locations, **Main Menu (location)** and **Mobile Menu (location)**, then every menu by name. **Main Menu (location)** is the default.

* **A location** shows whichever menu is assigned to it in **Appearance** -> **Menus**, so you can swap menus there without opening the header.
* **A menu by name** shows that menu wherever the element is, whatever the locations hold.
* **A location with no menu assigned** lists the site's pages as a menu, submenus included.

***

### Content

The **Content** section:

* **Menu**: the location or the menu to show.
* **Direction**: **Horizontal** (the default) runs the items in a row, with submenus as dropdowns. **Vertical** stacks them, with submenus in the flow below their item.
* **Include Submenus**: on by default. Off, the menu shows its top level only, and the **Submenu**, **Submenu Items** and **Caret** sections are hidden.

***

### Submenus

The **Submenu** section changes with **Direction**.

{% tabs %}
{% tab title="Dropdowns, in a horizontal menu" %}
* **Opens On**: **Hover**, **Click**, or **Hover, Click on Mobile** (the default). "Mobile" means at and below the mobile menu's **Breakpoint**.
* **Parent Link**: what a click on an item with a submenu does, where a click opens the submenu. See [What a parent link does](#what-a-parent-link-does).
* **Alignment**: where the dropdown sits under the item that opens it: **Start** (the default), **Center** or **End**. It moves the first level. Deeper levels open beside their parent.
* **Flip at the Edge**: on by default. A dropdown that would open past the edge of the window opens toward the side with room instead. Turn it off to keep every dropdown on one side.

How a dropdown opens:

* **On hover**, it opens after a short pause, and stays open while the pointer crosses the gap to it.
* **Keyboard focus** opens it at once.
* **On a touch screen**, the first tap on a parent item opens its submenu instead of following the link.
{% endtab %}

{% tab title="Accordions, in a vertical menu" %}
* **Submenus**: **Always Open** (the default, except in the mobile menu and the Off-Canvas Side Menu), **Accordion**, or **Accordion, One at a Time**, which closes the other submenus of the same list when one opens. An accordion starts closed and opens in the flow.
* **Opens On**: for an accordion, **Hover**, **Click** (the default) or **Hover, Click on Mobile**.
* **Animate Opening**: on by default. The submenu slides open. Hidden while the accordion opens on hover.
* **Parent Link**: for an accordion. See below.

In the mobile menu and the Off-Canvas Side Menu, a Menu starts **Vertical**, with **Submenus** set to **Accordion** and the **Arrow** caret.
{% endtab %}
{% endtabs %}

#### What a parent link does

**Parent Link** sets what a click on an item that has a submenu does, where a click opens the submenu:

| Parent Link | First click | Second click |
| --- | --- | --- |
| **Opens, Then Follows** (the default) | Opens the submenu | Follows the link, or closes the submenu when the link points to the page you're on |
| **Opens and Closes** | Opens the submenu | Closes it. The link is never followed |
| **Follows** | Follows the link | Follows the link. Only the caret opens the submenu |
| **Follows when There Is a Caret** | **Follows** where the item has a caret, **Opens, Then Follows** where it has none | |

{% hint style="info" %}
With **Follows**, add a **Caret**. Without one, a click can't open the submenu.
{% endhint %}

***

### Carets

The **Caret** section adds a small icon after each item that has a submenu. It shows where a submenu opens, a dropdown or an accordion, so not for a vertical menu set to **Always Open**.

* **Caret**: **None** (the default, except in the mobile menu and the Off-Canvas Side Menu, which start on **Arrow**), **Arrow**, **Caret** or **Plus**.
* **Submenu Caret**: the caret on items inside the submenus: **Same as the caret**, or another shape, or **None**.
* **Turns when Open**: the caret rotates while its submenu is open. Off by default.
* **Position**: for a vertical accordion, **After Text** or **End** (the default), at the end of the row. The Off-Canvas Side Menu starts on **After Text**.

A caret beside a link is a button of its own: clicking it opens the submenu without following the link. In the **Buttons** display, the caret is drawn inside the button.

***

### Display

The Style tab's **Links** section starts with **Display**:

* **Plain** (the default): text links.
* **Animated**: the links take the **Link Style** set in **Appearance** -> **Customize** -> **Styling** -> **Links**, such as **Underline**, **Swap** or **Fill**. **Animation in Submenu**, on by default, applies it to the submenus too. See [Link Styles](../../../styling/link-styles.md).
* **Buttons**: each top-level item is a button, in the theme's button colors. **Buttons in Submenu**, off by default, makes the submenu items buttons too.

<figure><img src="../../../.gitbook/assets/menu-style-links-display.png" alt="The Menu element's Style tab with the Links section open, showing the Plain, Animated and Buttons wireframes of Display"><figcaption><p>Menu element, Style tab, Links section</p></figcaption></figure>

The rest of the **Links** section:

* **Link**: the link colors, **Normal**, **Hover** and **Active**.
* **Text**: the links' typography, per device.
* **Gap** (per device): the space between top-level items. In a header it starts from the header's spacing between items.
* **Text Alignment** (per device): **Start**, **Center** or **End**, for a vertical menu.

***

### Item states: Normal, Hover and Active

Each item has three states:

* **Normal**: how it looks at rest.
* **Hover**: while the pointer is over it, or while its submenu is open.
* **Active**: the item of the page you're on, and the items above it in the menu.

The **Link** colors cover the three states. The **Items** section styles the box around each top-level item:

* **Padding** (per device): a vertical and a horizontal value.
* **Radius** (per device).
* **Normal**, **Hover** and **Active** tabs, each with a **Border**, and for the **Buttons** display a **Background** and a **Text** color.

A Hover or Active tab left empty keeps the Normal look. A border needs only a width: its color starts as the link's.

The **Buttons** display uses the theme's button colors until you change them. A **Background** can be cleared, for example to make buttons that fill only on hover and for the current page.

#### Where the link colors come from

The Menu's **Link** colors start at the headings color, with the link hover color for **Hover**. While a state is left at its default, it follows the colors around the Menu, in this order:

1. The Menu's own **Link** color, once you change it.
2. The row's **Menu Links**, in the row's Style tab.
3. The header's **Links**, in the header's **Style** tab, or the footer's or the mobile menu's **Links**.
4. The Menu's default.

So to recolor every menu in a row, set the row's **Menu Links** and leave the Menus at their defaults.

***

### Submenu styling

The **Submenu** section styles the dropdown panel of a horizontal menu:

* **Background**: the panel's color, the headings color by default.
* **Link**: the submenu's link colors, **Normal**, **Hover** and **Active**, the Site Background color by default.
* **Text**: the submenu's typography. Empty, it takes the menu's. A vertical menu's submenus use it too.
* **Border**, **Radius**, **Shadow** and **Padding**.
* **Min Width**: the panel's narrowest width.
* **Distance**: the gap between the item and its dropdown.
* **Indent**: how far a vertical menu's submenus are indented.

The **Submenu Items** section styles the items inside it:

* **Item Spacing** and **Separator**: the space and a line between dropdown items.
* **Padding** and **Radius**: empty, they take the top-level items'.
* **Normal**, **Hover** and **Active** tabs, each with a **Background** and a **Border**, or a **Background** and **Text** for buttons while **Buttons in Submenu** is on.

***

### Sticky and transparent header colors

In a header whose Sticky Header or Transparent Header is on, the Style tab adds:

* **Sticky Header**: **Link** colors while the header is stuck. For the **Buttons** display, a **Background** and a **Text** for the buttons too. Empty, the normal ones stay.
* **Transparent Header**: **Link** colors while the header is transparent, white by default. For the **Buttons** display, a **Background** and a **Text** for the buttons too.

Submenus open over the page, so they keep their own colors in both states. See [Sticky Header](../sticky-header.md) and [Transparent Header](../transparent-header.md).

***

### On mobile

At and below the mobile menu's **Breakpoint**, a header hands its navigation over to the mobile menu:

* **Visible On**, in the **Responsive** section: with **Mobile** off, the default, the Menu hides below the breakpoint. Turn **Mobile** on to keep it in place, for a short menu that fits a phone.
* **The Menu Trigger** shows the mobile menu's toggle. If the header has no Menu Trigger, one hidden Menu turns into the toggle in its place. See [Mobile Menu](../mobile-menu.md#where-the-toggle-appears).
* **The mobile menu** shows the menu you put in its own layout, usually the **Mobile Menu (location)**.

**Mobile** means below the breakpoint only in the header. In the footer and the menu panels, a Menu's **Mobile** is the phone width, as for any element.

{% content-ref url="../mobile-menu.md" %}
[mobile-menu.md](../mobile-menu.md)
{% endcontent-ref %}

***

### Mega menus

Kalium has no mega menu of its own. With the Max Mega Menu plugin active on a menu location, the plugin prints its own menu in the Menu element's place:

* **The Menu's Link colors and Style options don't reach it.** Style it in the plugin.
* **Gap** reaches it only through a Mega Menu theme that reads Kalium's menu item spacing, as the starter sites' themes do.
