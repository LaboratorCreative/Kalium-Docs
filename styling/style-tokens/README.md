---
description: >-
  Keep your site's colors, fonts, spacing, corners, shadows and timing in one
  place as Style Tokens, and change each one once for every setting that
  follows it.
---

# Style Tokens

A style token is a named design value, such as **Color 1** or the **M** spacing step. A setting can follow a token instead of holding a value of its own, so changing the token changes every setting on it, along with the theme's own styles built on it. Set **M** from 20px to 24px, and every gap and padding built on **M** grows with it.

Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**, or click the **Style Tokens** quick link on the Kalium dashboard. Click **Preview Style Guide** in the title bar before you start: the preview then shows your colors, type, buttons and forms on one page while you change them. See [Style Guide](../style-guide.md).

<figure><img src="../../.gitbook/assets/style-tokens-groups.png" alt="The Style Tokens section with its intro and the Colors, Typography, Spacing, Shape and Effects links with their previews"><figcaption><p>Styling -> Style Tokens</p></figcaption></figure>

The section has five groups: **Colors**, **Typography**, **Spacing**, **Shape** and **Effects**. Each holds one or more sets of tokens, such as **Radius** and **Border Width** in **Shape**. [Token Reference](token-reference.md) lists every token Kalium ships, with its value.

### Edit a token

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**.
2. Click a group, for example **Spacing**.
3. Click the preview at the right of the token's row. Its editor opens on the **Value** tab.
4. Set the new value with the picker, for example a size on the slider.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/style-tokens-spacing-m-editor.png" alt="The Spacing set with the M token's preview marked 3 and its editor open on the Value tab, beside the Custom Value and Settings tabs"><figcaption><p>Style Tokens -> Spacing</p></figcaption></figure>

The preview updates as you change the value, and so does every setting that follows the token. Nothing reaches the site until you publish, so try a few values.

The editor has three tabs:

* **Value**: a picker for the token's kind, such as a color picker, a font list, a slider with units or a shadow editor.
* **Custom Value**: any CSS value the picker can't make, such as `clamp()`, `calc()` or `var()`, or `cubic-bezier()` for an **Easing** curve.
* **Settings**: the token's **Name** and its **Variable**. Click the token's name in the row to open this tab directly.

While [Dark Mode](../dark-mode.md) is on, a color has a second value for dark mode, and its circle in the list is split to show both.

A token you changed is marked in the list. A token Kalium ships also gets a **Reset** button beside its name, which returns it to its shipped value.

### Make a setting follow a token

Sizes, spacing, corners, borders, shadows and durations, in the Customizer and on builder elements, have a **Use a token** button beside their label: a hexagon.

1. Open the setting's section, for example **Appearance** -> **Customize** -> **Styling** -> **Buttons**.
2. Click **Use a token** beside the setting's label. The field changes to a token field that reads **Choose**.
3. Click the field.
4. Pick a token from the list, for example **M**.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/settings-that-follow-a-token-padding.png" alt="Buttons -> Padding in token mode: the hexagon button pressed, marked 2, the token field marked 3, and the token list open with names, values and previews, the M token marked 4, and the Edit Spacing tokens link"><figcaption><p>Styling -> Buttons -> Padding, following a token</p></figcaption></figure>

A setting lists only the tokens of its own kind: a padding the **Spacing** tokens, a corner the **Radius** tokens, a shadow the **Shadows** tokens. The link at the foot of the list, for example **Edit Spacing tokens**, opens that set in **Style Tokens**.

* Padding, margin and corners take a token per side. With the sides linked, picking a token for one side sets all four.
* A shadow takes one token for the whole shadow.
* A setting with device icons keeps a token or a value for each device. See [Responsive Settings](../../other/responsive-settings.md).

Some settings already start on a token, such as the buttons' **Border Radius** on **Base**. [Token Reference](token-reference.md) lists them.

#### Colors

Color settings have no **Use a token** button. Their picker shows the **Colors** tokens as its first row of swatches instead. Click a color setting's swatch, then a token swatch, for example **Color 1**, and the setting follows that color. Changing only its opacity keeps it on the token. Any other color you pick or type is a color of the setting's own.

### Switch a setting back to its own value

1. Click **Use a value**, the same hexagon button, which is pressed while the setting follows a token.
2. Enter the value in the field.
3. Click **Publish**.

The field starts empty when you switch, in either direction: a 20px padding doesn't become the nearest token, and a token doesn't become its pixel value. An empty field keeps the theme's default.

To clear a token without leaving token mode, hover over the field and click **Clear** (the ×), or select the field and press Backspace or Delete. On linked sides, clearing one side clears all four.

### Add a token

1. Open the set, for example **Colors**.
2. Click the add button below the list, for example **Add Color**.
3. In the editor that opens, set the value.
4. Optional: on **Settings**, change the **Name** and the **Variable**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: Styling -> Style Tokens -> Colors, add a color with Add Color and open its editor on the Settings tab. Show: the Name and Variable fields, the Copy var() button and the Delete button; crop out the preview. Caption: "A token's Settings tab".
{% endhint %}

A new token is named after its set and numbered, for example **Custom Color 1**. Each token in a set needs its own variable.

To delete a token you added, click its name, click **Delete** on **Settings**, then click **Publish**. Give the settings that followed it another token first: after the delete, their field shows the token's id in place of a name and the setting stops using it. The tokens Kalium ships can only be reset.

### Palettes

A palette is a full set of colors for the **Colors** list. The **Palette** chooser at the top of the **Colors** group names the palette the list matches, or **Custom** when it matches none.

#### Choose a palette

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** -> **Colors**.
2. Click the **Palette** chooser.
3. Click a palette.
4. Click **Publish**.

<figure><img src="../../.gitbook/assets/style-tokens-palette-chooser.png" alt="The Palette chooser open in Style Tokens -> Colors, marked 2, showing Your Palettes and the Kalium group, with the Default palette marked 3"><figcaption><p>Style Tokens -> Colors -> Palette</p></figcaption></figure>

The chooser lists eleven palettes under **Kalium**, from **Default** to **Fitness**.

{% hint style="warning" %}
Choosing a palette replaces the whole **Colors** list. Colors you added that the palette doesn't hold are removed, and settings that used them stop using them.
{% endhint %}

#### Your Palettes

Save the current **Colors** list as a palette of your own to come back to it later.

1. Change the colors until the chooser reads **Custom**.
2. Click **Save as palette**, the bookmark button beside the chooser.
3. Enter a **Name**, or keep the suggested one.
4. Click **Save**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: Styling -> Style Tokens -> Colors, change one color so the chooser reads Custom, then click the bookmark button. Show: the Palette chooser, the bookmark button marked, and the popover with the Name field and Save; crop out the color list below. Caption: "Save as palette".
{% endhint %}

Saved palettes are listed first in the chooser, under **Your Palettes**, and keep every color in the list, the ones you added and the dark values you picked included. To rename one, click the pencil beside it in the chooser. To delete one, click the bin. Then click **Publish**.

The Customizer's options export carries your tokens and saved palettes to another site. See [Manage Options](../../getting-started/manage-options.md).

With the tokens in place, set what follows them, starting with [Colors](../colors.md).
