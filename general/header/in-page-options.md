---
description: >-
  Change the header for one post, page or portfolio item in the block editor's
  Kalium sidebar: show or hide it, make it transparent or sticky, and give the
  page its own logo.
---

# In-Page Options

A post, page or portfolio item can change the header for itself, in the **Header** panel of the block editor's **Kalium** sidebar. This page covers each setting in that panel and where it applies.

***

### Change the header for one page

1. Open the post or page in the block editor.
2. Click the **Kalium** icon in the editor's toolbar to open the Kalium sidebar. If the icon isn't there, open the sidebar from the editor's ⋮ menu.
3. Open the **Header** panel.
4. Change the settings you need.
5. Save the post or page.

<figure><img src="../../.gitbook/assets/in-page-options-header-panel.png" alt="The block editor's Kalium sidebar with the Header panel open, showing Header, Transparent Header, Sticky Header, Custom Logo and Sticky Logo; the Kalium icon in the toolbar is marked 1 and the Header panel 2"><figcaption><p>Kalium sidebar, Header panel</p></figcaption></figure>

The settings here win over the header's own for that page. Each one starts on **Inherit** or empty, which leaves the header as you set it in **Appearance** -> **Customize** -> **Header**.

{% content-ref url="../../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../../other/kalium-sidebar.md)
{% endcontent-ref %}

***

### The Header panel

**Header**\
**Inherit** follows the site. **Hide** removes the header from this page, and hides every other setting in the panel. **Show** shows the **Global Header** on this page even while it's switched off. A header you added whose Display Conditions match the page still takes its place.

**Transparent Header**\
**Inherit** follows the header's **Transparent Header** switch and Display Conditions. **On** lays the header over the content on this page, even when the header's switch is off or its conditions don't match. **Off** keeps the header from being transparent on this page. See [Transparent Header](transparent-header.md).

**Spacing**\
Shown when **Transparent Header** is **On**. The space above the content, in pixels, in place of the header's own **Spacing**. Left empty, the header's own applies. `0` removes it.

**Sticky Header**\
**Inherit** follows the header's **Sticky Header** switch. **On** makes the header stick on this page, even when its switch is off. **Off** keeps it from sticking. See [Sticky Header](sticky-header.md).

**Custom Logo**\
Click **Select Logo** to give this page its own logo. It replaces the image of the header's **Logo** element.

**Logo Width**\
Shown once you pick a **Custom Logo**. The logo's width in pixels, per device. A device left empty takes the next wider device's width.

**Sticky Logo**\
The logo shown once the header sticks, in place of the Logo element's sticky **Logo Image**. Hidden while **Sticky Header** is **Off**.

**Sticky Logo Width**\
Shown once you pick a **Sticky Logo**. Its width in pixels once the header sticks, one value for every device.

{% hint style="info" %}
**On** for **Transparent Header** or **Sticky Header** still follows the header's **Enable On** devices. A device left out there isn't transparent, or doesn't stick, whatever the page says.
{% endhint %}

***

### How the page's logo works

* The page's **Custom Logo** takes the place of the Logo element's image, whether that's **Site Logo** or **Custom**. A Logo element whose **Image** is **None** stays without one.
* While the header is transparent, the Logo element's transparent **Logo Image** and **Logo Width** still win over the page's.
* Only the header's logo changes. A Logo element in the footer keeps its own image.

The Logo element's own settings are covered in [Elements](header-layout/elements.md).

***

### Where these settings apply

**Transparent Header**, **Spacing**, **Sticky Header** and the logos apply where the post or page itself shows. The page you set as your posts page, or as your Shop page, shows an archive, so only **Header** applies there.

TODO(verify): products. The **Header** panel is registered for products, but WooCommerce edits products in the classic editor, which has no Kalium sidebar (conflict C4).

The panel doesn't set a page's header colors, a full width header or a sticky header look. To give some pages a header of their own, add a header and set its Display Conditions to those pages. See [Custom Headers](custom-headers.md).

***

### Coming from Kalium 4

**Parameters and Options** -> **Page Options** no longer has the **Header Options** and **Logo & Menu** tabs. Their settings moved to the Header panel, with your saved values:

| Kalium 4 setting | Header panel setting |
| --- | --- |
| **Header Position**: **Over the Content (Absolute)** | **Transparent Header**: **On** |
| **Header Position**: **Content Below (Static)** | **Transparent Header**: **Off** |
| **Header Spacing** | **Spacing** |
| **Sticky Header**: **Enable** or **Disable** | **Sticky Header**: **On** or **Off** |
| **Custom Logo** and **Custom Logo Width** | **Custom Logo** and **Logo Width** |
| **Custom Sticky Logo** | **Sticky Logo**. TODO(verify): whether a page's Kalium 4 sticky logo carries over (conflict C1). |

A Kalium 4 **Custom Logo Width** applied on desktop only, so the update stores it as the page's desktop width, with the site's width on tablet and mobile.

**Full-width Header**, **Header Styling** and **Sticky Header Style** have no setting in the panel. The update gives a page with its own Kalium 4 header styling a new header with that look, shown on that page through its Display Conditions. See [What Changes](../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
