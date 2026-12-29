---
description: >-
  Lay the header over the top of the page so a hero image shows behind it:
  where it's transparent, its colors and logo, and the space below it.
---

# Transparent Header

A transparent header lies over the top of the page, so a hero image or a slider shows behind it. Each header has its own **Transparent Header** switch, off until you turn it on.

{% hint style="warning" %}
Screenshot needed: turn on Transparent Header and open a page that starts with a dark full width hero image, on a desktop. Show: the top of the page with the white logo and menu over the image; crop below the hero. Caption: "A transparent header over a hero image".
{% endhint %}

### Turn on the transparent header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a custom header.
3. In the **General** tab, turn on **Transparent Header**.
4. Click **Transparent Header** to open its settings.
5. In **Display Conditions**, choose the pages it's transparent on.
6. Optional: set **Spacing** to push the content down from under the header.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/transparent-header-settings.png" alt="The Transparent Header subsection of the Global Header, showing Spacing, Display Conditions with the rule General Page, Is, Entire Site, and Enable On"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Transparent Header</p></figcaption></figure>

{% hint style="info" %}
**Display Conditions** start on **General Page** **Is** **Entire Site**: the header is transparent on every page until you narrow them.
{% endhint %}

### Transparent Header settings

| Setting | What it does |
| --- | --- |
| **Spacing** | Space above the content, which the header covers: 0 to 600 pixels, per device. Without it, the top of the content sits under the header. |
| **Display Conditions** | The pages the header is transparent on. |
| **Enable On** | The devices the header is transparent on: **Desktop**, **Tablet** and **Mobile**, all on by default. On a device you leave out, the header sits above the content as usual. |

### Choose where it's transparent

To make the header transparent on the home page only:

1. Open the header's **Transparent Header** settings.
2. In **Display Conditions**, change the rule's value from **Entire Site** to **Front Page**.
3. Click **Publish**.

To add pages, click **Add Condition**, pick **OR**, and choose what to check, for example **Singular Content** -> **Single Page** and the page itself. A rule with **Is Not** leaves pages out. [Display Conditions](../../builder/display-conditions.md) covers building rules in full.

With no conditions at all, the header is transparent nowhere, and the section says *No display conditions set. Add at least one condition to show the transparent header.*

The header is never transparent on a password-protected post or page, or while maintenance mode is on.

### Transparent colors

Turning on **Transparent Header** adds a **Transparent Header** section to each row and element of that header, for its look while the header is transparent.

1. Open the header's **Header Layout** in the dock.
2. Click a row's cog, or an element's name.
3. Open the **Style** tab, then **Transparent Header**.
4. Set the colors you need.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/transparent-header-row-style.png" alt="The Main row's Style tab with the Transparent Header section open, showing Background, Text, Links, Menu Links and Border"><figcaption><p>A header row's Style tab, Transparent Header section</p></figcaption></figure>

A row's section has **Background**, **Text**, **Links**, **Menu Links** and **Border**. The elements' sections hold the same options as their sticky ones, listed on [Sticky Header](sticky-header.md#options-per-element).

Rows start with a clear background and white text, links and menu links. An element's link and icon colors start white too, and follow the row while you leave them so. For a header over a light image, change the row's colors once and every element follows.

Buttons, search fields and social icon backgrounds keep their normal look until you set their transparent colors. Submenus keep their own colors, since they open over the page. The menu panels and the mobile menu don't change either.

While the header is transparent, the **Background**, **Border** and **Box Shadow** from its **Style** tab step aside. See [Styling](styling.md).

### A logo for the transparent header

1. Click the **Logo** element's name in the dock.
2. In the **Content** tab, open **Transparent Header**.
3. Click **Select Logo** under **Logo Image** and pick an image, for example a white version of your logo.
4. Optional: set **Logo Width**, in pixels, per device.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: with Transparent Header on, open the Global Header's Logo element in the dock, Content tab, and open its Transparent Header section. Show: Logo Image with a white logo picked and Logo Width; crop out the preview. Caption: "Logo element, Transparent Header section".
{% endhint %}

The section shows while the Logo's **Image** is **Site Logo** or **Custom**. On a device the header isn't transparent on, only the normal logo loads. With [Dark Mode](../../styling/dark-mode.md#use-another-logo-in-dark-mode) on, you can pick the image's version for dark mode under **Dark Mode Logo**.

### Transparent and sticky together

Once a transparent header sticks, it shows its normal look with its **Sticky Header** changes, and the Logo shows its normal image again unless it has a sticky **Logo Image**. See [Sticky Header](sticky-header.md).

### Turn it on or off for one page

A post, page or portfolio item has its own **Transparent Header** setting in the **Header** panel of the block editor's **Kalium** sidebar: **Inherit**, **On** or **Off**, with a **Spacing** of its own. **On** makes the header transparent on that page even when the header's switch is off or its conditions don't match. See [Header Settings for One Page](in-page-options.md).

Next, what the header becomes on phones: [Mobile Menu](mobile-menu.md).
