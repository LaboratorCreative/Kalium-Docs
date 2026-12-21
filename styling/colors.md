---
description: >-
  Set the colors of links, text, headings, the site background and overlays,
  and see how the color tokens reach Elementor and the block editor.
---

# Colors

The **Colors** section sets the colors of links, text, headings, the site background and overlays. This page covers its settings, the palette they start on, and how the same colors reach Elementor and the block editor.

***

### The palette is the color tokens

The site's palette is the **Colors** set of Style Tokens, **Color 1** to **Color 8** and any colors you add, in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** -> **Colors**. The palettes you can pick from, and the ones you save, are there too.

Every setting in the **Colors** section starts on one of those tokens. Change **Color 1** in Style Tokens and the links, the text selection and everything else on **Color 1** change with it.

{% content-ref url="style-tokens/README.md" %}
[README.md](style-tokens/README.md)
{% endcontent-ref %}

{% content-ref url="style-tokens/settings-that-follow-a-token.md" %}
[settings-that-follow-a-token.md](style-tokens/settings-that-follow-a-token.md)
{% endcontent-ref %}

***

### Set a color

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Colors**.
2. Click the swatch of the setting, for example **Links** -> **Hover**.
3. Click a token swatch in the picker's first row to follow that color, or pick any other color.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/colors-picker-token-swatches.png" alt="The Colors section with the Links Hover swatch marked 2 and its color picker open, the row of Colors token swatches marked 3"><figcaption><p>Styling -> Colors</p></figcaption></figure>

The color settings have a reset button that returns them to their default. Click **Preview Style Guide** in the section's title bar to see the colors in use on one page. See [Style Guide](style-guide.md).

***

### Global Colors

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Links** | Every link in the theme, **Normal** and **Hover** | **Color 1**, and **Color 2** on hover |
| **Text** | Body text (**Normal**) and secondary text (**Muted**) | **Color 3**, and a shade of the Normal text color |
| **Text Selection** | Selected text, **Text** and **Background** | The **Site Background** color, on a **Color 1** background |
| **Borders** | The default border color used across the theme | **Color 5** |

***

### Headings

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Headings (H1 - H6)** | Every heading level | **Color 4** |
| **Heading 1 (H1)** to **Heading 6 (H6)** | One heading level | **Headings (H1 - H6)** |

Leave a level on its default and it follows **Headings (H1 - H6)**.

***

### Other Colors

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Site Background** | The page background | **Color 7** |
| **Overlay** | The backdrop behind popups, lightboxes and off-canvas panels | **Color 4** at 20% opacity |

**Site Background** has three tabs, and the tab you pick is the background type:

* **Color**: a color, or a token swatch.
* **Gradient**: a gradient.
* **Image**: an image with its **Resolution**, **Position**, **Size** (**Auto**, **Cover** or **Contain**), **Repeat** and **Attachment** (**Scroll** or **Fixed**).

Settings that follow **Site Background**, such as **Text Selection** -> **Text**, take its color.

Footer colors are set on each footer's **Style** tab. See [Footer Styling](../general/footer/styling.md).

***

### Elementor and the block editor

The color tokens are also the palette of Elementor and the block editor. Change a token in the Customizer, and both editors show the new color, with no sync step.

{% tabs %}
{% tab title="Elementor" %}
When you pick a color in an Elementor widget, the **Global Colors** list includes:

* **Theme Color 1** to **Theme Color 8**, and every color you added, named after its token, for example **Theme Custom Color 1**.
* The heading colors you changed in **Styling** -> **Colors**, such as **Theme Headings (H1 - H6)** and **Theme Heading 1 (H1)**. A heading color left on its default isn't listed.

<figure><img src="../.gitbook/assets/Elementor Base Palette.jpg" alt="" width="295"><figcaption><p>Kalium's colors in Elementor's Global Colors</p></figcaption></figure>

A widget that uses one of these global colors follows the token, so a later change to the token reaches the widget too. See [Elementor](../other/page-builders/elementor.md).
{% endtab %}

{% tab title="Block editor" %}
The color palette of blocks lists the same colors, named **Theme Color 1** and on. See [Block Editor](../other/page-builders/block-editor.md).
{% endtab %}
{% endtabs %}

***

### CSS variables

Every color token has a CSS variable you can use in **Additional CSS** or a child theme:

```css
var(--k-color-1)
var(--k-color-2)
/* ... */
var(--k-color-8)
```

A color you add gets a variable that starts with `--k-color-`, for example `--k-color-custom-1`. Find it, with a **Copy var()** button, on the token's **Settings** tab in Style Tokens.

To use a color with its own opacity, mix it with `transparent`:

```css
background: color-mix(in srgb, var(--k-color-1), transparent 50%);
```
