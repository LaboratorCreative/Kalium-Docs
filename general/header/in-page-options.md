---
description: >-
  Hide the header, make it transparent or sticky, or change its logo on a
  single post or page, from the Header panel of the Kalium sidebar.
---

# Header Settings for One Page

A post, page or portfolio item can change the header for itself: hide it, make it transparent or sticky, or swap its logo. The settings are in the **Header** panel of the block editor's **Kalium** sidebar, and they win over the header's own on that page.

### Change the header for one page

1. Open the post or page in the block editor.
2. Click the **Kalium** icon in the editor's toolbar. If it isn't there, open the sidebar from the editor's ⋮ menu.
3. Open the **Header** panel.
4. Change the settings you need.
5. Save the post or page.

<figure><img src="../../.gitbook/assets/in-page-options-header-panel.png" alt="The block editor's Kalium sidebar with the Header panel open, showing Header, Transparent Header, Sticky Header, Custom Logo and Sticky Logo; the Kalium icon in the toolbar is marked 1 and the Header panel 2"><figcaption><p>Kalium sidebar, Header panel</p></figcaption></figure>

Each setting starts on **Inherit** or empty, which leaves the header as you set it in the Customizer. The sidebar's other panels are on [Kalium Sidebar](../../other/kalium-sidebar.md).

### The Header panel

| Setting | What it does on this page |
| --- | --- |
| **Header** | **Inherit** follows the site. **Hide** removes the header, with its mobile menu and menu panels, and hides the panel's other settings. **Show** shows the **Global Header** even while it's switched off. A custom header that matches the page still takes its place. |
| **Transparent Header** | **Inherit** follows the header's switch and its **Display Conditions**. **On** lays the header over the content even when the switch is off or the conditions don't match. **Off** keeps it from being transparent. |
| **Spacing** | Shown when **Transparent Header** is **On**. The space above the content, in pixels, in place of the header's own **Spacing**. Empty, the header's own applies, and `0` removes it. |
| **Sticky Header** | **Inherit** follows the header's switch. **On** makes the header stick even when its switch is off. **Off** keeps it from sticking. |
| **Custom Logo** | Click **Select Logo** to give the page its own logo. It replaces the image of the header's **Logo** element. |
| **Dark Mode Logo** | Shown once you pick a **Custom Logo**, while [Dark Mode](../../styling/dark-mode.md#use-another-logo-in-dark-mode) is on. The logo's version for dark mode. |
| **Logo Width** | Shown once you pick a **Custom Logo**. The logo's width in pixels, per device. |
| **Sticky Logo** | The logo shown once the header sticks, in place of the Logo element's sticky **Logo Image**. Hidden while **Sticky Header** is **Off**. |
| **Dark Mode Sticky Logo** | Shown once you pick a **Sticky Logo**, while Dark Mode is on. Its version for dark mode. |
| **Sticky Logo Width** | Shown once you pick a **Sticky Logo**. Its width in pixels, one value for every device. |

**On** for **Transparent Header** or **Sticky Header** still follows the header's **Enable On** devices. On a device left out there, the header isn't transparent, or doesn't stick, whatever the page says.

{% hint style="warning" %}
Screenshot needed: edit a page in the block editor, open the Kalium sidebar's Header panel, set Transparent Header to On and pick a Custom Logo. Show: the Header panel with Spacing under Transparent Header and Logo Width under the picked logo; crop out the editor's content. Caption: "Header panel with a page logo set".
{% endhint %}

### How the page's logo works

* The page's **Custom Logo** replaces the **Logo** element's image, **Site Logo** or **Custom**. A Logo whose **Image** is **None** stays without one.
* While the header is transparent, the Logo element's transparent **Logo Image** and **Logo Width** win over the page's.
* Only the header's logo changes. A **Logo** in the footer keeps its own image.

### Where these settings apply

The panel shows on posts, pages and portfolio items.

* On the page set as your posts page or your Shop page, only **Header** applies, since that page shows an archive. The Shop page's **Header** choice also applies on product category and tag archives.
* Products are edited in WooCommerce's classic editor, which has no **Kalium** sidebar. A product keeps the header settings it already has, but you can't change them there.
* A **Header** template part that matches the page replaces the header whatever the panel says.

The panel doesn't change the header's colors or layout. To give some pages, or every product, a header of their own, add a custom header and set its **Display Conditions**, for example **WooCommerce**, **Is**, **Product Page**. See [Custom Headers](custom-headers.md).

If a page shows the wrong header or none, see [Header and Menu Problems](../../troubleshooting/header-and-menus.md).
