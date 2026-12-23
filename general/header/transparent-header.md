---
description: >-
  Lay the header over the top of the page: where it shows, the space above the
  content, its colors and logo, and the choice for a single page.
---

# Transparent Header

A transparent header lies over the top of the page instead of sitting above it, so a hero image or slider shows behind it. This page covers turning it on, choosing where it shows, its colors and logo, and the choice for a single page.

***

### Turn on the transparent header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a header you added.
3. In the **General** tab, turn on **Transparent Header**.
4. Click **Transparent Header** to open its settings.
5. Optional: set **Spacing** to push the content below the header.
6. Check the **Display Conditions**.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/transparent-header-settings.png" alt="The Transparent Header subsection of the Global Header, showing Spacing, Display Conditions with the rule General Page, Is, Entire Site, and Enable On"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Transparent Header</p></figcaption></figure>

The **Display Conditions** start on **General Page** **Is** **Entire Site**. Turning on **Transparent Header** makes the header transparent on every page until you narrow the conditions.

Each header has its own **Transparent Header**, which starts off. Turning it on for the **Global Header** doesn't turn it on for the headers you add. A header you copy with **Start from** or **Duplicate** takes the transparent settings of the header it copies.

***

### Transparent Header settings

#### Transparent Behavior

**Spacing**\
Space above the content, which the header covers, from 0 to 600 pixels, per device. Without it, the top of the content sits under the header. The preview follows it as you change it.

**Display Conditions**\
The pages the header is transparent on. See [Choose where it shows](#choose-where-it-shows).

#### Responsive

**Enable On**\
The devices the header is transparent on: **Desktop**, **Tablet** and **Mobile**. All three are on by default. On a device you leave out, the header sits above the content as usual.

***

### Choose where it shows

The rules are the ones a template part uses, with the same groups and values. To make the header transparent on the home page only:

1. Open the header's **Transparent Header** settings.
2. In **Display Conditions**, change the rule's value from **Entire Site** to **Front Page**.
3. Click **Publish**.

To add more pages, click **Add Condition**, pick **OR**, and choose what to check, for example **Singular Content** -> **Single Page** and the page itself. A rule with **Is Not** leaves pages out.

{% content-ref url="../../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

{% hint style="warning" %}
With no conditions at all, the transparent header shows nowhere. The section then says *No display conditions set. Add at least one condition to show the transparent header.* A page set to **On** in the Kalium sidebar is still transparent (see [Turn it on or off for one page](#turn-it-on-or-off-for-one-page)).
{% endhint %}

The header is never transparent on a password-protected post or page, or while maintenance mode is on.

***

### Transparent colors and logo

Turning on **Transparent Header** adds a **Transparent Header** section to each row and element of that header. The section sets how the row or element looks while the header is transparent.

1. Open the header's **Header Layout** in the dock under the preview.
2. Open a row's settings (the cog on its title bar) or an element's settings (click its name).
3. Open the **Style** tab.
4. Open **Transparent Header**.
5. Set the colors you need.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/transparent-header-row-style.png" alt="The Main row's Style tab with the Transparent Header section open, showing Background, Text, Links, Menu Links and Border"><figcaption><p>A header row's Style tab, Transparent Header section</p></figcaption></figure>

| Row or element | Transparent Header options |
| --- | --- |
| Rows | **Background**, **Text**, **Links**, **Menu Links**, **Border** |
| Logo | **Logo Image** and **Logo Width** in the **Content** tab, **Title Color** and **Tagline Color** in the **Style** tab |
| Menu | **Link**, plus **Background** and **Text** when its **Display** is **Buttons** |
| Language Switcher | **Link** |
| Menu Trigger | **Color** |
| Search | **Icon Color**, **Field Background**, **Field Text**, **Field Border** |
| Social Icons | **Color**, **Label Color**, **Shape Color**, each **Normal** and **Hover** |
| Button | **Background**, **Text** |
| My Account, Cart, Wishlist, Compare | **Icon Color**, **Label Color** |
| Breadcrumb | **Link Color**, **Current Page Color**, **Separator Color** |

Rows start with a clear background and white text, links and menu links. An element's link and icon colors start white too, and while you leave them so, they follow the row. Change the row's colors once and every element follows, then change an element only where it should differ.

Buttons, search fields and social icon backgrounds keep their normal look until you set their transparent colors. Submenus keep their own colors, since they open over the page.

While the header is transparent, its own **Background**, **Border** and **Box Shadow**, from the **Style** tab, step aside (see [Styling](styling.md)). The menu panels and the mobile menu don't change.

The elements are covered in [Elements](header-layout/elements.md).

#### A logo for the transparent header

1. Open the **Logo** element's settings (click its name).
2. In the **Content** tab, open **Transparent Header**.
3. Click **Select Logo** under **Logo Image**, and pick an image, for example a white version of your logo.
4. Optional: set **Logo Width**, in pixels, per device.
5. Click **Publish**.

The **Transparent Header** section shows while the Logo's **Image** is **Site Logo** or **Custom**. On a device the header isn't transparent on, only the normal logo is loaded.

***

### Transparent and sticky together

Once a transparent header sticks, its transparent look steps aside. It shows its normal look with its **Sticky Header** changes, and the Logo shows its normal image again unless it has a sticky **Logo Image**. See [Sticky Header](sticky-header.md).

***

### Turn it on or off for one page

A post, page or portfolio item can decide for itself in the block editor's **Kalium** sidebar, in its **Header** panel:

* **Transparent Header**: **Inherit** follows the header's switch and Display Conditions. **On** makes the header transparent on that page, even when the header's **Transparent Header** is off or its conditions don't match. **Off** keeps it from being transparent.
* **Spacing**, shown for **On**, replaces the header's **Spacing** on that page, in pixels. Left empty, the header's own applies. `0` removes it.

**On** still follows the header's **Enable On** devices. See [In-Page Options](in-page-options.md).
