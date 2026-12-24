---
description: >-
  Make a setting follow a style token instead of a typed value, see what
  changes when you edit the token, and switch a setting back to its own value.
---

# Settings That Follow a Token

Many settings can take a style token in place of a typed value, and then change whenever the token changes. This page covers picking a token, what happens when you edit it, switching a setting back to its own value, and the settings that start on a token.

***

### Which settings take a token

* **Sizes, spacing, corners, borders, shadows and durations** in the Customizer, for example a padding, a gap, a **Border Radius**, a **Border Width**, a **Box Shadow** or a panel's Animation **Delay**. You find them in **Styling** (Buttons, Forms, Layout, Site Frame), in **Sidebars**, **Scroll to Top**, **Page Transitions** and **Image Placeholder**, in the header and its menu panels, in WooCommerce's Mini Cart, Product Badges and Size Guide, and in Portfolio. These have a **Use a token** button beside their label.
* **Easing** in **Page Transitions**, which takes an **Easing** token in place of its list.
* **Typography settings**, in **Styling** -> **Typography**: each row of **Font Family**, **Weight**, **Font Size**, **Line Height** and **Letter Spacing** has its own **Use a token** button. **Base Font**'s **Font Size** is the exception.
* **Builder elements**: **Margin**, **Padding**, **Border Radius**, **Box Shadow** and the Hover **Duration**, plus many elements' own gaps, paddings, radii, shadows and sizes. See [Element Settings](../../builder/element-settings.md).
* **Colors**: every color picker shows the **Colors** tokens as its first row of swatches (see [Colors follow a token too](#colors-follow-a-token-too)).

A setting only offers tokens of its own kind: a padding lists the **Spacing** tokens, a corner the **Radius** tokens, a shadow the **Shadows** tokens. See [Style Tokens](README.md) for every token.

***

### Make a setting follow a token

1. Open the setting's section, for example **Appearance** -> **Customize** -> **Styling** -> **Buttons**.
2. Click **Use a token**, the hexagon button beside the setting's label. The field changes to a token field that reads **Choose**. On a setting with four sides, such as padding, each side shows a dash until you pick a token.
3. Click the field.
4. Pick a token from the list, for example **M**.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/settings-that-follow-a-token-padding.png" alt="Buttons -> Padding in token mode: the hexagon button pressed, marked 2, the token field marked 3, and the token list open with names, values and previews, the M token marked 4, and the Edit Spacing tokens link"><figcaption><p>Styling -> Buttons -> Padding, following a token</p></figcaption></figure>

The list shows each token's name, its value and a small preview. The link at its foot, for example **Edit Spacing tokens**, opens the group in **Style Tokens** so you can change a token's value.

* **Padding, margin and corners** take a token per side. With the sides linked, picking a token for one side sets all four.
* **A shadow** takes one token for the whole shadow.
* **Per device:** a setting with **Desktop**, **Tablet** and **Mobile** icons keeps a token or a value for each device. A device can follow a token while another holds a typed value.

#### Colors follow a token too

Color settings have no **Use a token** button. Their picker's first row of swatches is the **Colors** tokens instead, by name.

1. Click the setting's color swatch.
2. Click one of the token swatches in the first row, for example **Color 1**.
3. Click **Publish**.

The setting now follows that color. Changing only its opacity keeps it on the token. Picking any other color, with the picker or a typed value, sets a color of its own.

***

### When you change the token

Edit a token in **Style Tokens** and every setting that follows it changes with it, in the preview at once and on the site once you click **Publish**. A token field that's open in another section shows the new name and value right away.

Delete a token you added and the settings that followed it stop using it. Their field shows the token's id in place of its name. Pick another token, or switch them to a value.

***

### Switch a setting back to its own value

1. Click **Use a value**, the hexagon button beside the label, which is pressed while the setting follows a token.
2. Enter the value in the field.
3. Click **Publish**.

Switching converts nothing. The field starts empty, in both directions, so a 20px padding doesn't become the nearest token, and a token doesn't become its pixel value. While the field is empty, the setting keeps the theme's default.

**Clear a token** without leaving token mode: hover over the field and click **Clear** (the ×), or select the field and press Backspace or Delete. On linked sides, clearing one side clears all four.

***

### Settings that start on a token

Some settings start on the token the theme itself uses. Their field opens in token mode with the token picked, a reset returns to it, and editing the token moves them.

| Setting | Token |
| --- | --- |
| **Styling** -> **Buttons** -> **Border Radius** | Radius **Base**, each corner |
| **Styling** -> **Forms** -> **Border Width** (Input & Textarea) | Border Width **Base** |
| **Sidebars** -> **Inner Spacing** and **Widgets Vertical Spacing** | Spacing **L** |
| **Sidebars** -> **Border Radius** | Radius **Base**, each corner |
| **Scroll to Top** -> **Spacing** | Spacing **M** |
| **Scroll to Top** -> **Border Radius** | Radius **Circle** |
| **Image Placeholder** -> **Padding** | Spacing **M** |
| **Fullscreen Menu** -> **Padding** | Spacing **L** |
| **Off-Canvas Side Menu** -> **Padding** | Spacing **M** |
| **Off-Canvas Top Menu** -> **Padding** | Spacing **XL**, above and below |
| **Fullscreen Menu** -> Animation **Delay** | Durations **Fast** |
| **Off-Canvas Side Menu** -> Animation **Delay** | Durations **Slow** |

When you switch one of these to a value, the empty field shows the token's value as a hint, for example 20 for Spacing **M**. On **Border Radius** and a panel's **Padding**, a side you leave empty beside one you set keeps the token.

**Typography.** In **Styling** -> **Typography**, **Base Font** starts on Font Families **Primary**, Font Weights **Base**, Line Heights **Base** and Letter Spacing **Normal**. **Headings Font** starts on **Medium** and **Tight**, **Buttons** and **Inputs** on **Base** weight and line height, and **Pre & Code** on **Monospace**. **H1** to **H6** start on Font Sizes **4XL** down to **M** on desktop. See [Typography](../typography.md).

**Colors.** The settings in **Styling** -> **Colors** start on the **Colors** tokens, for example links on **Color 1** and headings on **Color 4**. See [Colors](../colors.md).

**Builder.** The Hover **Duration** starts on Durations **Base**. A header, footer, panel, card or page layout you pick from a built-in template opens its gaps, margins, paddings and radii on the Spacing or Radius token of the same size. A value off the scale, such as 24px, stays typed.

{% hint style="info" %}
Layouts that the Kalium 4 upgrade built hold typed pixel values, not tokens, so editing a token doesn't move them. Pick the token in the field to make a setting follow it. See [What Changes in Kalium 5](../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
{% endhint %}

Related pages:

* [Buttons](../buttons.md), [Forms](../forms.md) and [Sidebar Styles](../../general/sidebars/sidebar-styles.md)
* [Menu Panels](../../general/header/menu-panels.md) and [Mobile Menu](../../general/header/mobile-menu.md)
* [Scroll to Top](../../other/scroll-to-top.md), [Page Transitions](../../other/page-transitions.md) and [Image Placeholder](../../other/image-placeholder.md)
