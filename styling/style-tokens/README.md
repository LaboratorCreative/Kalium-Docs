---
description: >-
  Keep your site's colors, fonts, spacing, corners, shadows and timing in one
  place as Style Tokens, and change them once for every setting that follows
  them.
---

# Style Tokens

Style Tokens hold the design values the rest of your settings follow. This page covers the token groups, editing, adding and resetting tokens, palettes, and how Kalium 4's Theme Colors became tokens.

***

### What a token is

A token is a named design value, such as **Color 1** or the **M** spacing step, with a CSS variable of its own. A setting can follow a token instead of holding its own value. Change the token, and every setting that follows it changes too, along with the theme's own styles built on it.

For example, the theme's spacing between elements is built on the **Spacing** tokens. Set **M** from 20px to 24px, and every gap and padding built on **M** grows with it.

To open the tokens, go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. The **Style Tokens** quick link on the Kalium dashboard opens the same place.

The section lists five groups. Each one shows a preview of what it holds, such as swatches for colors and type samples for typography, and how many tokens it has.

<figure><img src="../../.gitbook/assets/style-tokens-groups.png" alt="The Style Tokens section with its intro and the Colors, Typography, Spacing, Shape and Effects links with their previews"><figcaption><p>Styling -> Style Tokens</p></figcaption></figure>

***

### The token groups

Each group holds one or more sets. A set is a list of tokens of one kind, for example the **Radius** set in **Shape**. The tokens below are what Kalium ships. You can change any of them and add your own.

{% tabs %}
{% tab title="Colors" %}
The **Colors** group opens with the **Palette** chooser (see [Palettes](#palettes)), then two sets:

* **Colors**: **Color 1** to **Color 8**, the site's palette.
* **Gradients**: **Gradient 1** to **Gradient 12**, WordPress's twelve default gradients.

| Token | Value | Variable |
| --- | --- | --- |
| **Color 1** | `#1A73E8` | `--k-color-1` |
| **Color 2** | `#1964C6` | `--k-color-2` |
| **Color 3** | `#333333` | `--k-color-3` |
| **Color 4** | `#222222` | `--k-color-4` |
| **Color 5** | `#F3F5F7` | `--k-color-5` |
| **Color 6** | `#F3F5F6` | `--k-color-6` |
| **Color 7** | `#FFFFFF` | `--k-color-7` |
| **Color 8** | `#EEEEEE` | `--k-color-8` |

The **Colors** settings in **Styling** start on these tokens, for example links on **Color 1** and text on **Color 3**. See [Colors](../colors.md).
{% endtab %}

{% tab title="Typography" %}
| Set | Tokens |
| --- | --- |
| **Font Families** | **Primary** (the system font stack), **Secondary** (Georgia, Times, serif), **Monospace** |
| **Font Sizes** | **Base** (1.125rem), **XS** 14px, **S** 16px, **M** 20px, **L** 23px, **XL** 27px, **2XL** 30px, **3XL** 35px, **4XL** 40px |
| **Font Weights** | **Base** 400, **Medium** 500, **Semibold** 600, **Bold** 700 |
| **Line Heights** | **Base** 1.5, **Tight** 1.2, **Relaxed** 1.8 |
| **Letter Spacing** | **Tight** -0.02em, **Normal** 0em, **Wide** 0.08em |

A **Font Families** token takes any font in the list, including the fonts you added in **Kalium** -> **Typography** (under **Theme Fonts**). Kalium loads the font for you. See [Fonts](../../typography/fonts/README.md).

The settings in **Styling** -> **Typography** start on these tokens. For example, **Base Font** uses **Primary**, and **H1** to **H6** start from **4XL** down to **M** on desktop. See [Typography](../typography.md).
{% endtab %}

{% tab title="Spacing" %}
| Set | Tokens |
| --- | --- |
| **Spacing** | **None** 0, **2XS** 5px, **XS** 10px, **S** 15px, **M** 20px, **L** 30px, **XL** 40px, **2XL** 60px |

The spacing values are stored in rem (for example **M** is 1.25rem), so the pixels above are at the browser's default 16px root size. **XS**, **M**, **L** and **XL** are the theme's own spacing steps: change one and the theme's gaps and paddings built on it change too.
{% endtab %}

{% tab title="Shape" %}
| Set | Tokens |
| --- | --- |
| **Radius** | **Base** 3px, **None** 0px, **M** 6px, **L** 12px, **Full** 999px, **Circle** 50% |
| **Border Width** | **Base** 1px, **None** 0px, **Medium** 2px, **Thick** 4px |

**Base** in each set is the theme's own default: the corner radius that buttons and inputs start on, and the border width that inputs start on.
{% endtab %}

{% tab title="Effects" %}
| Set | Tokens |
| --- | --- |
| **Shadows** | **S**, **M** and **L**, from a faint shadow to a deep one |
| **Durations** | **Base** 300ms, **Fast** 180ms, **Slow** 450ms |
| **Easing** | **Standard** (ease-in-out), **Enter** (ease-out), **Exit** (ease-in) |

The **Durations** are the theme's three transition speeds, and **Standard** is the curve its transitions run on. Change them to make the site's transitions, such as hover effects and the menu panels opening, faster or slower.
{% endtab %}
{% endtabs %}

***

### Edit a token

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**.
2. Click a group, for example **Spacing**.
3. Click the preview at the right of the token's row. Its editor opens on the **Value** tab.
4. Set the new value with the picker, for example a size on the slider.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/style-tokens-spacing-m-editor.png" alt="The Spacing set with the M token's preview marked 3 and its editor open on the Value tab, beside the Custom Value and Settings tabs"><figcaption><p>Style Tokens -> Spacing</p></figcaption></figure>

The preview updates as you change the value, and so does every setting that follows the token. A token you changed is marked in the list.

The editor has three tabs:

* **Value**: a picker for the token's kind, such as a color picker, a gradient picker, a font list, a slider with units, a weight list, a shadow editor or a curve list.
* **Custom Value**: any CSS value, such as `clamp()`, `calc()` or `var()`, or `cubic-bezier()` for an **Easing** curve, for a value the picker can't make.
* **Settings**: the token's **Name** and its **Variable**. Click the token's name in the row to open this tab directly.

**Reset a token.** A token Kalium ships shows a **Reset** button beside its name once you change it. Click it to go back to the shipped value, then click **Publish**.

#### Add a token

1. Open the set, for example **Colors**.
2. Click the add button below the list, for example **Add Color**.
3. In the editor that opens, set the value.
4. Optional: on **Settings**, change the **Name** and the **Variable**.
5. Click **Publish**.

A new token is named after the set and numbered, for example **Custom Color 1**. Its variable starts with the set's prefix, `--k-color-` for a color, and you can change the rest on **Settings**. Each token in a set needs its own variable.

To delete a token you added, click its name, then click **Delete** on **Settings**, and click **Publish**. The tokens Kalium ships can't be deleted, only reset. A setting that followed a deleted token stops using it, so pick another token for it first.

#### Use a token in your own CSS

Every token has a CSS variable, shown on **Settings** with a **Copy var()** button. Use it in **Additional CSS** or your child theme:

```css
.my-box {
	padding: var(--k-space-s);
	border-radius: var(--k-radius-full);
	color: var(--k-color-1);
}
```

Some tokens use the theme's own variable name, for example **M** in **Spacing** is `--k-content-spacing-2`. Copy the variable from **Settings** to be sure.

***

### Palettes

A palette is a full set of colors for the **Colors** list. The **Palette** chooser at the top of the **Colors** group names the palette the list matches, or **Custom** when it matches none.

#### Choose a palette

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** -> **Colors**.
2. Click the **Palette** chooser.
3. Click a palette.
4. Click **Publish**.

<figure><img src="../../.gitbook/assets/style-tokens-palette-chooser.png" alt="The Palette chooser open in Style Tokens -> Colors, marked 2, showing Your Palettes and the Kalium group, with the Default palette marked 3"><figcaption><p>Style Tokens -> Colors -> Palette</p></figcaption></figure>

The chooser lists the palettes Kalium ships under **Kalium**: **Default**, **Construction**, **Wedding**, **Landing**, **Restaurant**, **Photography**, **Bookstore**, **Personal Blog**, **Automotive**, **Architecture** and **Fitness**.

{% hint style="warning" %}
Choosing a palette replaces the whole **Colors** list. Colors you added that the palette doesn't hold are removed, and settings that used them stop using them.
{% endhint %}

#### Your Palettes

Save the current **Colors** list as a palette of your own, to come back to it later.

1. Change the colors until the chooser reads **Custom**.
2. Click **Save as palette** (the bookmark button beside the chooser).
3. Enter a **Name**, or keep the suggested one, such as "My Palette 1".
4. Click **Save**.
5. Click **Publish**.

Your saved palettes are listed first in the chooser, under **Your Palettes**. A saved palette keeps every color in the list, the ones you added included.

* **Rename a palette:** while it's the current palette, click **Rename palette** (the bookmark button), enter the **Name** and click **Rename**. You can also click the pencil beside it in the chooser.
* **Delete a palette:** click the bin beside it in the chooser.

Then click **Publish**. Saved palettes are stored on the site, and the Customizer's options export carries them with the tokens. See [Manage Options in Customizer](../../troubleshooting/manage-options-in-customizer.md).

***

### Where else the color tokens show

* **Color pickers:** every color picker in the Customizer and the builder shows the **Colors** tokens as its first row of swatches. See [Settings That Follow a Token](settings-that-follow-a-token.md).
* **The block editor:** the color palette lists the **Colors** tokens, as **Theme Color 1** and on.
* **Elementor:** the Global Colors list includes the **Colors** tokens. See [Colors](../colors.md#elementor-and-the-block-editor).
* **The Style Guide** shows the palette and the colors in use. The **Preview Style Guide** button in the Style Tokens title bar loads it into the preview. See [Style Guide](../style-guide.md).

***

### Override the colors from a child theme

A child theme can set the shipped colors and gradients in its `theme.json`. An entry whose `slug` matches a shipped token, `color-1` to `color-8` or `gradient-1` to `gradient-12`, replaces that token's value:

```json
{
	"version": 3,
	"settings": {
		"color": {
			"palette": [
				{ "slug": "color-1", "color": "#C15627", "name": "Brand" }
			],
			"gradients": [
				{ "slug": "gradient-1", "gradient": "linear-gradient(135deg, #C15627 0%, #91401D 100%)", "name": "Brand" }
			]
		}
	}
}
```

The new value becomes the token's default in the Customizer, so **Reset** returns to it. A value you set in the Customizer still wins. Entries with other slugs don't add tokens.

***

### Theme Colors from Kalium 4

The Kalium 4 **Theme Colors** palette is now the **Colors** set. When your site is upgraded from Kalium 4, the database upgrade carries the colors over:

* **Color 1** to **Color 8** keep your values, and keep their variables, `--k-color-1` to `--k-color-8`.
* Colors you added in Kalium 4 become added tokens named **Color 9** and on, with their variables, `--k-color-9` and on, so your custom CSS keeps working.
* Every setting that used a theme color now follows its token.
* Your saved palettes are under **Your Palettes**, named **Palette 1** and on.

Theme Colors' **Export/Import** is gone. Use **Your Palettes**, or the Customizer's options export, which carries the tokens. If you saved colors or palettes in Kalium 5 before the upgrade ran, those are kept.

See [What Changes in Kalium 5](../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
