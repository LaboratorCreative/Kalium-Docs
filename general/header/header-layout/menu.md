---
description: >-
  The Menu element: which menu it shows, how submenus open, columns and mega
  menus, carets, the look of its items, and what it does on small screens.
---

# Menu

The **Menu** element prints a WordPress menu. It's offered in every layout: headers, footers, menu panels and page layouts. You build the menu itself in **Appearance** -> **Menus**, and the element decides how it looks and how its submenus open.

<figure><img src="../../../.gitbook/assets/menu-content-tab.png" alt="The Menu element's settings, Content tab, showing Menu, Direction, Include Submenus and the Submenu section"><figcaption><p>Menu element, Content tab</p></figcaption></figure>

### Choose the menu

Click the element's name in the dock to open its settings. **Menu** lists the theme's two locations, **Main Menu (location)** and **Mobile Menu (location)**, then every menu by name. **Main Menu (location)** is the default.

* A location shows whichever menu is assigned to it in **Appearance** -> **Menus**, so you can swap menus there without opening the header.
* A menu by name shows that menu wherever the element is, whatever the locations hold.
* A location with no menu assigned lists the site's pages, submenus included.

{% hint style="info" %}
The mobile menu reads **Mobile Menu (location)**. Assign your menu to both locations, or phones list the site's pages.
{% endhint %}

### Content

* **Menu**: the location or the menu to show.
* **Direction**: **Horizontal** (the default) runs the items in a row, with submenus as dropdowns. **Vertical** stacks them, with submenus in the flow below their item.
* **Include Submenus**: on by default. Off, the menu shows its top level only, and the **Submenu**, **Submenu Items** and **Caret** sections are hidden.

### Submenus

The **Submenu** section changes with **Direction**.

{% tabs %}
{% tab title="Dropdowns, in a horizontal menu" %}
* **Opens On**: **Hover**, **Click**, or **Hover, Click on Mobile** (the default). "Mobile" here means at and below the mobile menu's **Breakpoint**.
* **Parent Link**: what a click on an item with a submenu does. See [What a parent link does](#what-a-parent-link-does).
* **Alignment**: where the dropdown sits under its item: **Start** (the default), **Center** or **End**. It moves the first level. Deeper levels open beside their parent.
* **Flip at the Edge**: on by default. A dropdown that would run past the edge of the window opens toward the side with room. Turn it off to keep every dropdown on one side.

On hover, a dropdown opens after a short pause and stays open while the pointer crosses the gap to it. Keyboard focus opens it at once. On a touch screen, the first tap on a parent item opens its submenu and doesn't follow the link.
{% endtab %}

{% tab title="Accordions, in a vertical menu" %}
* **Submenus**: **Always Open** (the default), **Accordion**, or **Accordion, One at a Time**, which closes the other submenus of the same list when one opens. An accordion starts closed and opens in the flow.
* **Opens On**: for an accordion, **Hover**, **Click** (the default) or **Hover, Click on Mobile**.
* **Animate Opening**: on by default. The submenu slides open. Hidden while the accordion opens on hover.
* **Parent Link**: for an accordion. See below.

In the mobile menu and the **Off-Canvas Side Menu**, a **Menu** starts **Vertical**, with **Submenus** set to **Accordion** and the **Arrow** caret.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Screenshot needed: set the header Menu's Caret to Arrow, open the front page on a desktop and hover a menu item that has a submenu with a nested submenu. Show: the header's menu with the open dropdown and the carets on parent items; crop out the page below the dropdown. Caption: "A dropdown with carets".
{% endhint %}

#### What a parent link does

**Parent Link** applies where a click opens the submenu:

| Parent Link | First click | Second click |
| --- | --- | --- |
| **Opens, Then Follows** (the default) | Opens the submenu | Follows the link, or closes the submenu when the link points to the page you're on |
| **Opens and Closes** | Opens the submenu | Closes it. The link is never followed |
| **Follows** | Follows the link | Follows the link. Only the caret opens the submenu |
| **Follows when There Is a Caret** | **Follows** where the item has a caret, **Opens, Then Follows** where it has none | |

{% hint style="info" %}
With **Follows**, add a **Caret**. Without one, a click can't open the submenu.
{% endhint %}

### List, columns or mega menu

In a header's horizontal menu, each top-level item has its own choice of what opens under it. You set it on the menu item:

1. Go to **Appearance** -> **Menus** and open a top-level item.
2. Pick a **Dropdown**.
3. Click **Save Menu**.

| Dropdown | What opens |
| --- | --- |
| **List** (the default) | The items below it, in a dropdown |
| **Columns** | The same items side by side, in a panel as wide as the site's content. The first level gives the columns their titles, and the deeper levels are the links under them |
| **Mega Menu** | A panel you build in the Customizer, chosen from the list that shows under **Dropdown**. See [Mega Menus](../mega-menus.md) |

{% hint style="warning" %}
Screenshot needed: open Appearance -> Menus, set Dropdown to Columns on a top-level item with three or four items below it, each with links of its own, then open the front page on a desktop and hover that item. Show: the header with the open columns under it; crop out the page below. Caption: "A menu item with Dropdown set to Columns".
{% endhint %}

**Columns** suits a submenu of two levels. An item below without links of its own is a column with only a title. Columns that don't fit side by side go on a second line.

The columns take the colors, text, border, radius and shadow of the **Submenu** options, as a list does. The panel's **Padding** and **Distance**, and the **Separator** between items, don't apply to them.

**Columns** and **Mega Menu** need **Include Submenus** on, in a header. In a footer, a menu panel or the mobile menu, the item shows its normal submenu.

### Carets

The **Caret** section adds a small icon after each item that has a submenu. It shows where a submenu opens as a dropdown or an accordion, so a vertical menu set to **Always Open** has none.

* **Caret**: **None** (the default), **Arrow**, **Caret** or **Plus**.
* **Submenu Caret**: the caret on items inside the submenus: **Same as the caret**, another shape, or **None**.
* **Turns when Open**: rotates the caret while its submenu is open. Off by default.
* **Position**: for a vertical accordion, **After Text** or **End** (the default), at the end of the row. The **Off-Canvas Side Menu** starts on **After Text**.

A caret beside a link is a button of its own: clicking it opens the submenu without following the link. In the **Buttons** display the caret is drawn inside the button.

### Display

The Style tab's **Links** section starts with **Display**:

* **Plain** (the default): text links.
* **Animated**: the links take the **Link Style** set in **Appearance** -> **Customize** -> **Styling** -> **Links**, such as **Underline**, **Swap** or **Fill**. **Animation in Submenu**, on by default, applies it to the submenus too. See [Link Styles](../../../styling/link-styles.md).
* **Buttons**: each top-level item is a button, in the theme's button colors. **Buttons in Submenu**, off by default, makes the submenu items buttons too.

<figure><img src="../../../.gitbook/assets/menu-style-links-display.png" alt="The Menu element's Style tab with the Links section open, showing the Plain, Animated and Buttons wireframes of Display"><figcaption><p>Menu element, Style tab, Links section</p></figcaption></figure>

The rest of the **Links** section:

* **Link**: the link colors, **Normal**, **Hover** and **Active**.
* **Text**: the menu's typography, per device. Set the menu's font and size here.
* **Gap** (per device): the space between top-level items. In a header it starts from the header's spacing between items.
* **Text Alignment** (per device): **Start**, **Center** or **End**, for a vertical menu.

A **Link** color you leave alone follows the row's **Menu Links**, then the header's **Links**. [Styling](../styling.md) has the full order.

### Item states

Each item has three states:

* **Normal**: at rest.
* **Hover**: while the pointer is over it, or while its submenu is open.
* **Active**: the item of the page you're on, and the items above it in the menu.

The **Link** colors cover the three states. The **Items** section styles the box around each top-level item:

* **Padding** (per device): a vertical and a horizontal value.
* **Radius** (per device).
* **Normal**, **Hover** and **Active** tabs, each with a **Border**, and for the **Buttons** display a **Background** and a **Text** color.

A **Hover** or **Active** tab left empty keeps the **Normal** look. A border needs only a width: its color starts as the link's.

The **Buttons** display uses the theme's button colors until you change them. You can clear a **Background**, for example for buttons that fill only on hover and on the current page.

{% hint style="warning" %}
Screenshot needed: open the header Menu's settings in the dock, Style tab, and open the Items section. Show: Padding, Radius and the Normal, Hover and Active tabs with Border; crop out the preview. Caption: "Menu element, Style tab, Items section".
{% endhint %}

### Submenu styling

The **Submenu** section styles the dropdown panel of a horizontal menu:

* **Background**: the panel's color, the headings color by default.
* **Link**: the submenu's link colors, **Normal**, **Hover** and **Active**, the **Site Background** color by default.
* **Text**: the submenu's typography. Empty, it takes the menu's. A vertical menu's submenus use it too.
* **Border**, **Radius**, **Shadow** and **Padding**.
* **Min Width**: the panel's narrowest width.
* **Distance**: the gap between the item and its dropdown.
* **Indent**: how far a vertical menu's submenus are indented.

The **Submenu Items** section styles the items inside it:

* **Item Spacing** and **Separator**: the space and a line between dropdown items.
* **Padding** and **Radius**: empty, they take the top-level items'.
* **Normal**, **Hover** and **Active** tabs, each with a **Background** and a **Border**, or a **Background** and **Text** for buttons while **Buttons in Submenu** is on.

{% hint style="warning" %}
Screenshot needed: open the header Menu's settings in the dock, Style tab, and open the Submenu section, with Submenu Items visible below it. Show: Background, Link, Text, Border, Radius, Shadow, Padding, Min Width and Distance; crop out the preview. Caption: "Menu element, Style tab, Submenu section".
{% endhint %}

### Sticky and transparent header colors

In a header with **Sticky Header** or **Transparent Header** on, the Style tab adds a section for each. Both hold the **Link** colors for that state, plus a **Background** and a **Text** for the **Buttons** display. The transparent **Link** colors start white. An empty sticky color keeps the normal one.

Submenus open over the page, so they keep their own colors in both states.

### On small screens

At and below the mobile menu's **Breakpoint**, a header hands its navigation over to the mobile menu:

* With **Mobile** off in the Menu's **Visible On**, the default, the Menu hides below the breakpoint. Turn **Mobile** on to keep a short menu in place.
* In a Menu kept in place, an item set to **Columns** opens as a list. A mega menu still opens.
* A **Menu Trigger** becomes the mobile menu's toggle. In a header with no trigger, a hidden Menu turns into the toggle in its place.
* The mobile menu shows the menu in its own layout, **Mobile Menu (location)** unless you change it.

**Mobile** means below the breakpoint only in a header. Everywhere else, a Menu's **Mobile** is the phone width, as for any element.

Next, what phones get: [Mobile Menu](../mobile-menu.md).
