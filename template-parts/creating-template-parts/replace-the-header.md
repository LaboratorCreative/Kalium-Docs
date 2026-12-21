---
description: >-
  Build a header in the block editor, Elementor or WPBakery and use it on the
  pages you choose, in place of the headers from the Customizer.
---

# Replace the Header

A **Header** template part is a header you build like a page, in the block editor, Elementor or WPBakery, and show on the pages its Display Conditions match. This page covers building one, its **Header Settings**, and how it relates to the Customizer's headers and a page's own Header setting.

Where a Header template part matches, it **replaces** the Customizer's header: the **Global Header** and every header you added in **Appearance** -> **Customize** -> **Header**. The two never show at once.

{% hint style="info" %}
To build a header with Kalium's own elements, such as the logo, menu, search and cart, add a custom header in the Customizer instead. It can show on the pages you choose too. See [Custom Headers](../../general/header/custom-headers.md).
{% endhint %}

***

### Build a header

{% stepper %}
{% step %}
#### Create the header

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Headers** tab.
3. Click **Add New**. **Header** is already selected in the dialog.
4. Click **Create Header**.
{% endstep %}

{% step %}
#### Name and build it

1. Enter a title that says where it's used, for example *Pricing Page Header*.
2. Build the header in the editor: a logo image, a menu, a button, a row of contact details.

<figure><img src="../../.gitbook/assets/header-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Set conditions and settings

1. Click the Kalium icon at the top right of the editor. The **Header Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition** and set where the header shows.
3. Set the **Header Settings** you need. See [Header Settings](#header-settings).
{% endstep %}

{% step %}
#### Publish

Click **Publish**.
{% endstep %}
{% endstepper %}

Visit a page your conditions match to see the new header.

A header with no display conditions shows nowhere. Some common conditions:

* **One page**: **Singular Content** -> **Is** -> **Single Page**, then choose the page.
* **The front page only**: **General Page** -> **Is** -> **Front Page**.
* **Every product**: **WooCommerce** -> **Is** -> **Product Page**.
* **Everywhere except the front page**: **General Page** -> **Is** -> **Entire Site**, and a second condition **General Page** -> **Is Not** -> **Front Page**, joined with **AND**.

<figure><img src="../../.gitbook/assets/header-2.jpg" alt=""><figcaption></figcaption></figure>

{% content-ref url="../settings/display-conditions.md" %}
[display-conditions.md](../settings/display-conditions.md)
{% endcontent-ref %}

***

### Header Settings

The **Header Settings** panel shows while **Wrap with Container** is on in **Container Settings**, which it is for a new header. Turn the container off and the panel goes with it.

<figure><img src="../../.gitbook/assets/header-3.jpg" alt=""><figcaption></figcaption></figure>

#### Sticky Header

The header stays at the top of the screen while visitors scroll. Turning it on shows:

* **Sticky Effect**: the animation as the header sticks: **None**, **Fade**, **Slide**, **Slide and Fade** or **Slide and Fade Up**.
* **Auto Hide**: the header shows only when the visitor scrolls back up.
* **Progress with Scroll**: ties the animation to how far the page has scrolled, so the header appears gradually.
* **Animation Duration**: how long the animation takes, in seconds.

#### Over the Content

The header sits over the top of the page content instead of above it, for a page that opens with a full-width image. Turning it on shows:

* **Content Spacing**: the room left at the top of the content so the header doesn't cover it, in **PX**, **REM**, **EM**, **VW** or **VH**.

These settings apply to this header only.

{% content-ref url="../settings/container-settings.md" %}
[container-settings.md](../settings/container-settings.md)
{% endcontent-ref %}

***

### A page's Header setting

The **Header** setting in a page's Kalium sidebar (**Inherit**, **Show** or **Hide**) acts on the Customizer's headers only. **A Header template part that matches the page still shows when the page is set to Hide.** To keep the template part off that page, change its display conditions.

See [Hide or show the header on one page](../../general/header/custom-headers.md#hide-or-show-the-header-on-one-page), [In-Page Options](../../general/header/in-page-options.md) and [Kalium Sidebar](../../other/kalium-sidebar.md).

A **Page** template part can hide it: a matching Page part with **Show Header** off shows no header, a Header template part included. See [Replace a Page](replace-a-page.md).

***

### Things to know

<details>

<summary>Your Customizer header stops applying on those pages</summary>

If you change the logo in **Appearance** -> **Customize** -> **Header** and one page doesn't change, a Header template part is very likely matching it.

</details>

<details>

<summary>The wrong header shows</summary>

When more than one Header template part matches a page, only the first one shows. Narrow the conditions so each one matches its own pages.

</details>

<details>

<summary>The header is missing</summary>

The conditions match no page, or there are none. Check that the part is published, not **Disabled**.

</details>

To stop a header without deleting it, point at it in the Template Parts list and click **Disable**. The Customizer's header comes back on its pages. **Enable** turns it on again.
