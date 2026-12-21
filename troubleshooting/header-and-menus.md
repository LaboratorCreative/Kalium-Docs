---
description: >-
  The wrong header shows, the menu is missing, the mobile menu toggle doesn't
  appear, the sticky or transparent header doesn't work, or a submenu is cut off.
---

# Header and Menu Problems

This page covers the header showing the wrong way: the wrong header on a page, a missing menu, the mobile menu toggle, the sticky and transparent header, and submenus. Every header is built in **Appearance** -> **Customize** -> **Header**, so most fixes are a setting there. How each part works is on the [Header](../general/header/README.md) pages.

{% hint style="info" %}
**Update Kalium first**, then clear your caches. Several header and menu bugs have been fixed in past releases.
{% endhint %}

***

### The wrong header shows

A page gets one header. Kalium picks it in this order:

1. **A Header template part** whose Display Conditions match the page replaces every header.
2. **The custom headers**, in the order of the list. **The last one that is switched on and whose conditions match wins.**
3. **The Global Header**, when no custom header matches and its switch is on.
4. **No header**, when no custom header matches and the Global Header is off.

**Check first:**

1. **Kalium** -> **Template Parts**: is an active *Header* part matching the page?
2. **Appearance** -> **Customize** -> **Header**: is a custom header lower in the list matching the page too? Drag the narrow header below the broad one.
3. Each custom header's **Display Conditions**: a header with none shows nowhere, and **General Page** **Is** **Entire Site** matches every page.
4. The page's own setting: in the block editor, open the Kalium sidebar's **Header** panel. **Hide** removes the header, and **Show** shows the Global Header even while it's switched off.

{% hint style="warning" %}
**Reordering saves at once**, without **Publish**, and changes the live site right away. Switches and Display Conditions save with **Publish**.
{% endhint %}

To see which header a page gets, browse the Customizer preview to that page. The preview shows the header that wins there.

{% content-ref url="../general/header/custom-headers.md" %}
[custom-headers.md](../general/header/custom-headers.md)
{% endcontent-ref %}

#### No header at all

* **The Global Header's switch is off**, and no custom header matches the page.
* **The page's Header is set to Hide** in the Kalium sidebar.

Without a header, the page also has no mobile menu and no menu panels, since both belong to the header.

***

### The menu doesn't show

The menu is the **Menu** element in the header's **Header Layout**. Open the header, then check the Menu element.

**Check first:**

1. **Is there a Menu element?** Look for it in the dock under the preview. Add one from the add list if it's missing. See [Menu](../general/header/header-layout/menu.md).
2. **Which menu does it show?** Its **Menu** setting picks a location, **Main Menu (location)** or **Mobile Menu (location)**, or a menu by name. A location shows whichever menu you assigned to it in **Appearance** -> **Menus**.
3. **Is it hidden?** Check **Visible On** in the element's **Content** tab, its **Show When** rules in the **Advanced** tab, and whether it's hidden in the builder, its name grayed out with a crossed-out eye. See [Element Settings](../builder/element-settings.md).
4. **Is it a small screen?** At and below the mobile menu's **Breakpoint**, a header Menu hides by default and the mobile menu takes over. Turning on **Mobile** in its **Visible On** keeps it.

#### The menu shows my pages instead of my menu

The Menu is set to a location that has no menu assigned. A location with no menu lists the site's pages instead.

1. Go to **Appearance** -> **Menus**.
2. Select your menu.
3. Under **Menu Settings**, tick **Main Menu** (or **Mobile Menu** for the mobile menu).
4. Click **Save Menu**.

Or set the Menu element's **Menu** to the menu by name.

#### The menu colors don't apply

* **Each link color has Normal, Hover and Active states.** Changing only Normal leaves the others at their defaults, which looks like the setting being ignored when you move the pointer over the menu.
* **A Menu whose Link colors are at their defaults follows its surroundings**: the row's **Menu Links**, then the header's **Links**. If the colors come from somewhere you didn't expect, check the row's and the header's **Style** tabs. See [Menu](../general/header/header-layout/menu.md#where-the-link-colors-come-from).
* **The header is transparent or stuck.** It then shows its **Transparent Header** or **Sticky Header** colors. See [Transparent Header](../general/header/transparent-header.md) and [Sticky Header](../general/header/sticky-header.md).

***

### The mobile menu toggle doesn't appear

At and below the mobile menu's **Breakpoint**, the header shows a toggle that opens the mobile menu.

**Check first:**

1. **Does the header hold a toggle?** A **Menu Trigger** whose **Opens** is **Mobile Menu** is the toggle. Any other Menu Trigger opens the mobile menu below the breakpoint too.
2. **With no Menu Trigger**, one of the header's Menus turns into the toggle below the breakpoint. It must be visible and have **Mobile** off in its **Visible On**.
3. **Is there a header on this page?** No header means no mobile menu (see [No header at all](#no-header-at-all)).

**The fix:** add a **Menu Trigger** where the toggle should go and set its **Opens** to **Mobile Menu**.

{% content-ref url="../general/header/mobile-menu.md" %}
[mobile-menu.md](../general/header/mobile-menu.md)
{% endcontent-ref %}

#### The mobile menu appears at the wrong screen width

**Breakpoint**, last on the **General** tab of the header's **Mobile Menu** section, sets the width at and below which the mobile menu takes over. It's 768px by default.

Raise it if your menu wraps onto two lines on tablets. Lower it if your menu is short and should stay in the header on smaller screens.

On a header you added, check **Inherit from Global Header** in its **Mobile Menu** section. While it's on, the Global Header's breakpoint applies.

#### The mobile menu doesn't open, or closes immediately

Almost always a JavaScript problem.

1. Open your browser's developer console and look for errors.
2. In your optimization plugin, switch off **combine JavaScript** and **delay JavaScript**.
3. Clear your caches and test on a real phone, not just a narrow browser window.

#### The mobile menu is empty, or shows the wrong menu

The mobile menu shows the Menu in its own **Layout**, which starts on **Mobile Menu (location)**. Assign a menu to the **Mobile Menu** location in **Appearance** -> **Menus**, or set that Menu to **Main Menu (location)** to show the header's menu.

***

### The sticky header doesn't stick

**Check first:**

1. **Is Sticky Header on for this header?** Each header has its own switch, in its **General** tab. Turning it on for the Global Header doesn't turn it on for the headers you add.
2. **Enable On**, in the header's **Sticky Header** settings: is the device you're testing on picked?
3. **The page's own setting:** the Kalium sidebar's **Header** panel can set **Sticky Header** to **Off** for that page.
4. **Offset**: the header sticks only after the page scrolls that far.

<details>

<summary>The header disappears as I scroll down</summary>

**Mode** is **Auto Hide**, which hides the bar while visitors scroll down and brings it back as they scroll up. Set it to **Standard** to keep it on screen.

</details>

<details>

<summary>Only part of the header sticks</summary>

**Sticky Rows** sets which rows stick. A row that doesn't stick scrolls away with the page.

</details>

<details>

<summary>The sticky colors or logo don't change</summary>

They're set on each row and element, in the **Sticky Header** section of its settings, and an empty one changes nothing. The sticky logo is on the **Logo** element's **Content** tab.

</details>

<details>

<summary>It stops sticking while a panel is open</summary>

An **Off-Canvas Top Menu** with **Reveal Mode** set to **Push** unsticks the header while it's open.

</details>

{% content-ref url="../general/header/sticky-header.md" %}
[sticky-header.md](../general/header/sticky-header.md)
{% endcontent-ref %}

{% hint style="info" %}
**An element in a page layout doesn't stick?** An element whose **Position** is **Sticky** moves only inside what holds it, and an **Overflow** other than **Default** or **Visible** on a container around it keeps it from sticking. See [Element Settings](../builder/element-settings.md).
{% endhint %}

***

### The transparent header doesn't work

<details>

<summary>The header is never transparent</summary>

1. Check that **Transparent Header** is on for the header that shows on the page.
2. Check its **Display Conditions**. With no conditions at all, it's transparent nowhere.
3. Check **Enable On** for the device you're testing on.
4. Check the page's own **Transparent Header** in the Kalium sidebar's **Header** panel. **Off** keeps it from being transparent.

The header is never transparent on a password-protected post or page, or while maintenance mode is on.

</details>

<details>

<summary>The header is transparent on every page</summary>

Its **Display Conditions** start on **General Page** **Is** **Entire Site**. Narrow them, for example to **Front Page**.

</details>

<details>

<summary>The links are invisible</summary>

A transparent header starts with white text and links, which disappear over a light page. Set the row's colors in its **Transparent Header** section, or keep the header transparent only on pages with a dark top.

</details>

<details>

<summary>The content is hidden behind the header</summary>

Set **Spacing** in the header's **Transparent Header** settings. It's per device, so set it for each device you need. The page's own **Spacing** in the Kalium sidebar replaces it on that page.

</details>

{% content-ref url="../general/header/transparent-header.md" %}
[transparent-header.md](../general/header/transparent-header.md)
{% endcontent-ref %}

***

### A submenu is cut off

**Check first:**

1. **Flip at the Edge**, in the Menu element's **Submenu** section, is on by default. With it on, a dropdown that would open past the edge of the window opens toward the side with room. Turn it back on if it's off.
2. **Alignment**, in the same section, sets where the dropdown sits under its item: **Start**, **Center** or **End**. A menu at the right edge of the header fits better with **End**.
3. **Overflow** on the row, column or Group around the Menu, in its **Advanced** tab's **Layout** section. Anything other than **Default** or **Visible** can clip a dropdown that opens outside it. Set it back to **Default**.

{% content-ref url="../general/header/header-layout/menu.md" %}
[menu.md](../general/header/header-layout/menu.md)
{% endcontent-ref %}

***

### After updating from Kalium 4

The update rebuilds your Kalium 4 header as the **Global Header**. Most problems afterwards are one of these:

* **A header shows on the wrong pages.** The transparent header's **Day of Month**, **Month** and **Year** rules were dropped. Check its conditions and those of each custom header.
* **A page's own header styling** became a custom header shown on that page, named after the page or **Page Header (4.x)**. Edit or delete it in the **Header** list.
* **Off-canvas widgets** are in the **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)** widget areas.
* **The breadcrumb bar is gone.** Add the **Breadcrumb** element to the header. See [Breadcrumbs](../other/breadcrumbs.md).
* **Your own CSS stopped matching.** Kalium 4's header markup is gone, so CSS written against it may no longer apply.

{% content-ref url="../getting-started/migrating-from-kalium-4-to-5/what-changes.md" %}
[what-changes.md](../getting-started/migrating-from-kalium-4-to-5/what-changes.md)
{% endcontent-ref %}

***

### My header settings stopped working entirely

A **Header template part** is very likely replacing the header on those pages. Where one applies, the headers in the Customizer no longer govern that page.

Check **Kalium** -> **Template Parts** for an active Header part whose conditions match.

{% content-ref url="settings-not-applying.md" %}
[settings-not-applying.md](settings-not-applying.md)
{% endcontent-ref %}
