---
description: >-
  Set the colors of links, text, headings, the site background and the overlay
  behind popups.
---

# Colors

The **Colors** section sets the colors of links, text, headings, the site background and the overlay behind popups. Every setting starts on one of your color tokens, **Color 1** to **Color 8**, so changing a token or picking another palette in [Style Tokens](style-tokens/README.md) recolors everything on it.

### Set a color

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Colors**.
2. Click the swatch of the setting, for example **Links** -> **Hover**.
3. Click a token swatch in the picker's first row to follow that color, or pick any other color.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/colors-picker-token-swatches.png" alt="The Colors section with the Links Hover swatch marked 2 and its color picker open, the row of Colors token swatches marked 3"><figcaption><p>Styling -> Colors</p></figcaption></figure>

Each setting has a reset button that returns it to its default. To watch the colors in use while you change them, click **Preview Style Guide** in the section's title bar.

### Global Colors

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Links** | Every link in the theme, **Normal** and **Hover** | **Color 1**, and **Color 2** on hover |
| **Text** | Body text (**Normal**) and secondary text (**Muted**) | **Color 3**, and a shade of the Normal text color |
| **Text Selection** | Selected text, **Text** and **Background** | The **Site Background** color, on a **Color 1** background |
| **Borders** | The default border color used across the theme | **Color 5** |

Buttons and form fields take their starting colors from **Links** and **Site Background**, so set these first.

### Headings

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Headings (H1 - H6)** | Every heading level | **Color 4** |
| **Heading 1 (H1)** to **Heading 6 (H6)** | One heading level | **Headings (H1 - H6)** |

### Other Colors

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Site Background** | The page background | **Color 7** |
| **Overlay** | The backdrop behind popups, lightboxes and off-canvas panels | **Color 4** |

**Site Background** has three tabs, and the tab you pick is the background type:

* **Color**: a color, or a token swatch.
* **Gradient**: a gradient.
* **Image**: an image with its **Resolution**, **Position**, **Size** (**Auto**, **Cover** or **Contain**), **Repeat** and **Attachment** (**Scroll** or **Fixed**).

{% hint style="warning" %}
Screenshot needed: Styling -> Colors, click the Site Background swatch and open its Image tab with an image picked. Show: the Color, Gradient and Image tabs and the Resolution, Position, Size, Repeat and Attachment fields; crop out the settings above Other Colors. Caption: "Site Background, Image tab".
{% endhint %}

Header and footer colors are set on each header's and footer's own **Style** tab. See [Header Styling](../general/header/styling.md) and [Footer Styling](../general/footer/styling.md).

### The same colors in Elementor and the block editor

Elementor's **Global Colors** list and the block editor's color palette show your color tokens, named **Theme Color 1** and on, and a widget or block set to one follows the token. Elementor also lists the heading colors you changed here, such as **Theme Headings (H1 - H6)**.

<figure><img src="../.gitbook/assets/Elementor Base Palette.jpg" alt="" width="295"><figcaption><p>Kalium's colors in Elementor's Global Colors</p></figcaption></figure>

Each color token also has a CSS variable, `--k-color-1` and on, for your own CSS. See [Token Reference](style-tokens/token-reference.md).

To give visitors a dark version of your colors, turn on [Dark Mode](dark-mode.md). Keep **Site Background** on a color token then: a color, gradient or image of its own keeps the whole page light.

Next, set the fonts and sizes of your text in [Typography](typography.md).
