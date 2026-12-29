---
description: Fix the wrong header on a page, a missing menu or row, a mega menu that doesn't open, the mobile menu and its toggle, a sticky or transparent header that doesn't work, and a language switcher that shows nothing.
---

# Header and Menu Problems

Every header is built in **Appearance** -> **Customize** -> **Header**, so most fixes are a setting there. If a fix changes nothing, update Kalium and [clear your caches](README.md#the-four-checks) first.

### The wrong header shows

A page gets one header: a Header template part that matches the page, else the last custom header in the list that is switched on and matches, else the **Global Header**.

1. Go to **Kalium** -> **Template Parts** and look for a Header part whose **Conditions** match the page and that isn't **Disabled**. It replaces every header in the Customizer.
2. Go to **Appearance** -> **Customize** -> **Header** and look for a custom header lower in the list that matches the page too. Drag the narrow one below the broad one.
3. Open each custom header's **Display Conditions**. A header with none shows nowhere, and **General Page** **Is** **Entire Site** matches every page.
4. Open the page in the block editor and check the Kalium sidebar's **Header** panel. **Hide** removes the header, and **Show** shows the Global Header even while it's switched off.

Reordering saves at once and changes the live site. Switches and conditions wait for **Publish**. To see which header a page gets, browse the Customizer preview to it. See [Custom Headers](../general/header/custom-headers.md).

{% hint style="warning" %}
Screenshot needed: go to Appearance -> Customize -> Header on a site with the Global Header and two custom headers. Show: the list of headers with their switches and drag handles; crop out the preview. Caption: "The last header that is on and matches the page wins".
{% endhint %}

### No header shows

Four things remove the header from a page. Most likely first:

1. No custom header matches the page and the Global Header's switch is off. Go to **Appearance** -> **Customize** -> **Header** and turn the **Global Header** on.
2. The page's own **Header** is set to **Hide**. Open the page in the block editor and set it to **Inherit** in the Kalium sidebar's **Header** panel.
3. A Page template part matches the page with **Show Header** off. Open it in **Kalium** -> **Template Parts** and turn **Show Header** on.
4. Maintenance Mode is on. Its page has no header.

A page without a header has no mobile menu and no menu panels either, since both belong to the header.

### The Top Row is missing on phones

The row's **Visible On** leaves **Mobile** out, as the **Top Bar** and **Shop** templates set it.

1. Open the header and click the cog on the **Top Row**'s title bar.
2. On the **Content** tab, turn on **Mobile** in **Visible On**.
3. Click **Publish**.

### I can't delete a header row

The header's three rows are fixed. Remove a row's columns and it takes no space on the site, or click the cog on its title bar, then **Hide**, to keep its content for later. See [Header Layout](../general/header/header-layout/README.md).

### An element is grayed out in the add list

The element needs something that isn't active yet, and its warning icon says what.

| Element | Needs |
| --- | --- |
| **My Account**, **Cart Totals**, **Cart** | WooCommerce |
| **Wishlist** | **Wishlist** on and a **Wishlist Page** picked in **Kalium** -> **Settings** -> **Shop** |
| **Compare** | **Compare** on in **Kalium** -> **Settings** -> **Shop** |
| **Language Switcher** | WPML, Polylang or TranslatePress |

**Dark Mode** isn't in the list at all until you turn it on in **Appearance** -> **Customize** -> **Styling**. See [Dark Mode](../styling/dark-mode.md).

See [Elements](../general/header/header-layout/elements.md).

### The menu doesn't show

The menu is the **Menu** element of the header's layout.

1. Open the header and look for a **Menu** element in the dock under the preview. Add one if there is none.
2. Check its **Menu** setting. A location, such as **Main Menu (location)**, shows the menu assigned to it in **Appearance** -> **Menus**.
3. Check that it isn't hidden: **Visible On** in the **Content** tab, **Show When** in the **Advanced** tab, and **Hide** in the header of its settings.
4. Check the width of the window. At and below the mobile menu's **Breakpoint**, a header Menu hides and the mobile menu takes over, unless **Mobile** is on in its **Visible On**.

See [Menu](../general/header/header-layout/menu.md).

### The menu lists my pages instead of my menu

The Menu element is set to a location that has no menu assigned, and an empty location lists the site's pages.

1. Go to **Appearance** -> **Menus** and select your menu.
2. Under **Menu Settings**, tick **Main Menu**, or **Mobile Menu** for the mobile menu.
3. Click **Save Menu**.

You can also set the Menu element's **Menu** to the menu by name.

### The menu colors don't apply

Each link color has **Normal**, **Hover** and **Active** states, and a Menu at its defaults takes its colors from the row and the header.

1. Set all three states. A change to **Normal** alone looks ignored as soon as the pointer moves over the menu.
2. If the colors come from somewhere else, check **Menu Links** on the row's **Style** tab, then **Links** on the header's.
3. If the header is transparent or stuck, set the colors in the row's **Transparent Header** or **Sticky Header** section.

See [Menu](../general/header/header-layout/menu.md).

### The mobile menu toggle doesn't appear

The header has nothing to turn into the toggle. A **Menu Trigger** is the toggle, and without one a visible Menu with **Mobile** off in its **Visible On** becomes it below the breakpoint.

1. Open the header in **Appearance** -> **Customize** -> **Header**.
2. Add a **Menu Trigger** where the toggle should go.
3. Set its **Opens** to **Mobile Menu**.
4. Click **Publish**.

See [Mobile Menu](../general/header/mobile-menu.md).

### The mobile menu appears at the wrong screen width

**Breakpoint** sets the width at and below which the mobile menu takes over. It's 768px by default.

1. Open the header, then its **Mobile Menu** section.
2. On a header you added, turn off **Inherit from Global Header**. While it's on, the Global Header's breakpoint applies and the setting is hidden.
3. Set **Breakpoint**, the last setting on the **General** tab. Raise it if the menu wraps onto two lines on tablets.

### The mobile menu doesn't open, or closes at once

The theme's script didn't run, in most cases because an optimization plugin combines or delays JavaScript.

1. [Turn off JavaScript optimization](README.md#the-four-checks) and clear your caches.
2. Test on a phone.
3. If it still fails, open the browser's console on a computer and look for an error from another plugin.

### The mobile menu is empty, or shows the wrong menu

The mobile menu shows the Menu in its own **Layout**, which starts on **Mobile Menu (location)**.

Assign a menu to the **Mobile Menu** location in **Appearance** -> **Menus**, or set that Menu to **Main Menu (location)** to show the header's menu.

### The bottom items sit in the middle of the mobile menu or a side panel

They are in a second group at the root of the panel's layout, and root groups share the panel's height. Move the items into the same group as the **Menu** and set that group's **Vertical Alignment** to **Space Between**. See [Mobile Menu](../general/header/mobile-menu.md).

### The sticky header doesn't stick

Each header has its own **Sticky Header** switch and settings, and a page can turn it off for itself.

1. Open the header that shows on the page and turn on **Sticky Header** on its **General** tab. Turning it on for the Global Header doesn't turn it on for the headers you add.
2. In its **Sticky Header** settings, check that **Enable On** includes the device you're testing on.
3. Check **Offset**. The header sticks only after the page scrolls that far.
4. Check **Sticky Rows**. A row that isn't picked scrolls away with the page.
5. Open the page in the block editor and check **Sticky Header** in the Kalium sidebar's **Header** panel.

Related cases:

* The header disappears as you scroll down: **Mode** is **Auto Hide**. Set it to **Standard**.
* The sticky colors or logo don't change: they're set on each row and element, in its **Sticky Header** section, and the sticky logo is on the **Logo** element's **Content** tab.
* It stops sticking while a panel is open: an **Off-Canvas Top Menu** with **Reveal Mode** on **Push** unsticks the header while it's open.

See [Sticky Header](../general/header/sticky-header.md). For an element in a page layout that should stick, see [Element Settings](../builder/element-settings.md).

### The header is never transparent

**Transparent Header** is off for the header that shows on the page, or its conditions or devices leave the page out.

1. Open the header and turn on **Transparent Header**.
2. Check its **Display Conditions**. With none, it's transparent nowhere.
3. Check that **Enable On** includes the device you're testing on.
4. Open the page in the block editor and check **Transparent Header** in the Kalium sidebar's **Header** panel. **Off** keeps it solid on that page.

The header is never transparent on a password-protected page or while Maintenance Mode is on. See [Transparent Header](../general/header/transparent-header.md).

### The header is transparent on every page

Its **Display Conditions** start on **General Page** **Is** **Entire Site**. Narrow them, for example to **Front Page**.

### The links are invisible on a transparent header

A transparent header starts with white text and links, which disappear over a light page. Set the row's colors in its **Transparent Header** section, or keep the header transparent only on pages with a dark top.

### The page's content is hidden behind the header

A transparent header sits over the page, and **Spacing** is what pushes the content down. It's set per device.

1. Open the header, then **Transparent Header**.
2. Click the device icon beside **Spacing** and set a value for each device that needs one.
3. Click **Publish**.

A page's own **Spacing** in the Kalium sidebar replaces it on that page.

### A submenu is cut off

The dropdown opens past the edge of the window, or a container around the Menu clips it.

1. Open the Menu element's **Submenu** section and turn on **Flip at the Edge**. It's on by default, and it opens a dropdown toward the side with room.
2. Set **Alignment** in the same section. **End** suits a menu at the right edge of the header.
3. Check **Overflow** on the row, column or Group around the Menu, in its **Advanced** tab under **Layout**. Set it back to **Default**.

### A mega menu doesn't open

The menu item has no mega menu chosen, or the one it had was deleted or is empty. Its normal submenu shows in its place.

1. Go to **Appearance** -> **Menus** and open the item. It has to be a top-level item, since the items below have no **Dropdown**.
2. Set **Dropdown** to **Mega Menu**, choose the mega menu and click **Save Menu**.
3. Click **Edit in the builder** and check that **Panel Content** holds something.
4. Open the header and check its **Menu** element: **Menu** shows the menu you edited, **Direction** is **Horizontal** and **Include Submenus** is on.
5. Check the width of the window. At and below the mobile menu's **Breakpoint**, the mobile menu shows the normal submenu.

See [Mega Menus](../general/header/mega-menus.md).

### The Language Switcher shows nothing

The translation plugin returned no other language for that page.

1. Check that the plugin has more than one language set up.
2. Check the element's **Missing Translations**. On **Skip**, a page translated into no other language lists only the current one.
3. Check **Hide Current Language**. In a design that lists every language, it can leave nothing to show.

When a language links to the home page instead of the page, the page has no translation in that language. Translate it, or set **Missing Translations** to **Skip**. See [Adding a Language Switcher](../translation/adding-a-language-switcher.md).
