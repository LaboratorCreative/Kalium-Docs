---
description: >-
  Every style token Kalium ships with its value, the settings that take or
  start on a token, and the tokens' CSS variables.
---

# Token Reference

The tokens below are what Kalium ships. You can change any of them and add your own in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. See [Style Tokens](README.md).

### Colors

| Token | Value | Dark value | Variable |
| --- | --- | --- | --- |
| **Color 1** | `#1A73E8` | `#62A1F8` | `--k-color-1` |
| **Color 2** | `#1964C6` | `#8CBBFA` | `--k-color-2` |
| **Color 3** | `#333333` | `#C6CBD1` | `--k-color-3` |
| **Color 4** | `#222222` | `#F0F2F4` | `--k-color-4` |
| **Color 5** | `#F3F5F7` | `#262A2F` | `--k-color-5` |
| **Color 6** | `#F3F5F6` | `#1B1E21` | `--k-color-6` |
| **Color 7** | `#FFFFFF` | `#141618` | `--k-color-7` |
| **Color 8** | `#EEEEEE` | `#2A2E33` | `--k-color-8` |

The dark values count while [Dark Mode](../dark-mode.md) is on. When you change a token's value, Kalium suggests a new dark one to match.

The **Gradients** set holds **Gradient 1** to **Gradient 12**, WordPress's twelve default gradients, as `--k-gradient-1` to `--k-gradient-12`.

The palettes under **Kalium** in the **Palette** chooser: **Default**, **Construction**, **Wedding**, **Landing**, **Restaurant**, **Photography**, **Bookstore**, **Personal Blog**, **Automotive**, **Architecture** and **Fitness**.

### Typography

| Set | Tokens |
| --- | --- |
| **Font Families** | **Primary** (the system font stack), **Secondary** (Georgia, Times, serif), **Monospace** |
| **Font Sizes** | **Base** 1.125rem, **XS** 14px, **S** 16px, **M** 20px, **L** 23px, **XL** 27px, **2XL** 30px, **3XL** 35px, **4XL** 40px |
| **Font Weights** | **Base** 400, **Medium** 500, **Semibold** 600, **Bold** 700 |
| **Line Heights** | **Base** 1.5, **Tight** 1.2, **Relaxed** 1.8 |
| **Letter Spacing** | **Tight** -0.02em, **Normal** 0em, **Wide** 0.08em |

A **Font Families** token takes any font in the list, the fonts you added in **Kalium** -> **Typography** included, and Kalium loads it. **Primary** is the font of your body text. See [Typography](../typography.md).

### Spacing

| Set | Tokens |
| --- | --- |
| **Spacing** | **None** 0, **2XS** 5px, **XS** 10px, **S** 15px, **M** 20px, **L** 30px, **XL** 40px, **2XL** 60px |

The values are stored in rem (**M** is 1.25rem), so the pixels are at the browser's default 16px root size. **XS**, **M**, **L** and **XL** are the theme's own spacing steps: its gaps and paddings are built on them.

### Shape

| Set | Tokens |
| --- | --- |
| **Radius** | **Base** 3px, **None** 0px, **M** 6px, **L** 12px, **Full** 999px, **Circle** 50% |
| **Border Width** | **Base** 1px, **None** 0px, **Medium** 2px, **Thick** 4px |

**Base** in each set is the theme's default: the corner radius buttons and inputs start on, and the border width inputs start on.

### Effects

| Set | Tokens |
| --- | --- |
| **Shadows** | **S**, **M** and **L**, from a faint shadow to a deep one |
| **Durations** | **Base** 300ms, **Fast** 180ms, **Slow** 450ms |
| **Easing** | **Standard** (ease-in-out), **Enter** (ease-out), **Exit** (ease-in) |

The **Durations** are the theme's three transition speeds, for hover effects, menu panels opening and the like.

### Settings that take a token

| Where | Settings |
| --- | --- |
| **Styling** | **Padding**, **Border Radius** and **Box Shadow** in **Buttons** and **Forms**, **Border Width** in **Forms**, **Custom Block Spacing** in **Layout**, **Width** and **Radius** in **Site Frame** |
| **Styling** -> **Typography** | Each row of **Font Family**, **Weight**, **Font Size**, **Line Height** and **Letter Spacing**, except **Base Font**'s **Font Size** |
| Elsewhere in the Customizer | Sizes, spacing, corners, shadows and delays in **Sidebars**, **Scroll to Top**, **Page Transitions** (its **Easing** too), **Image Placeholder**, the header's menu panels and mega menus, WooCommerce's **Mini Cart**, **Product Badges** and **Size Guide**, and Portfolio |
| Builder elements | **Margin**, **Padding**, **Border Radius**, **Box Shadow** and the Hover **Duration**, plus many elements' own gaps, paddings, radii, shadows and sizes. See [Element Settings](../../builder/element-settings.md) |
| Color settings | Every color picker, through its first row of swatches |

### Settings that start on a token

These open in token mode with the token picked, and a reset returns to it.

| Setting | Token |
| --- | --- |
| **Styling** -> **Buttons** -> **Border Radius** | Radius **Base**, each corner |
| **Styling** -> **Forms** -> **Border Width** | Border Width **Base** |
| **Sidebars** -> **Inner Spacing** and **Widgets Vertical Spacing** | Spacing **L** |
| **Sidebars** -> **Border Radius** | Radius **Base**, each corner |
| **Scroll to Top** -> **Spacing** | Spacing **M** |
| **Scroll to Top** -> **Border Radius** | Radius **Circle** |
| **Image Placeholder** -> **Padding** | Spacing **M** |
| **Fullscreen Menu** -> **Padding** | Spacing **L** |
| **Off-Canvas Side Menu** -> **Padding** | Spacing **M** |
| **Off-Canvas Top Menu** -> **Padding** | Spacing **XL**, above and below |
| A mega menu's **Padding** | Spacing **XL** |
| **Fullscreen Menu** -> Animation **Delay** | Durations **Fast** |
| **Off-Canvas Side Menu** -> Animation **Delay** | Durations **Slow** |
| A builder element's Hover **Duration** | Durations **Base** |

When you switch one of these to a value, the empty field shows the token's value as a hint, for example 20 for Spacing **M**. On **Border Radius** and a panel's **Padding**, a side you leave empty beside one you set keeps the token.

The typography settings and their starting tokens are listed in [Typography](../typography.md), the color settings in [Colors](../colors.md).

A header, footer, panel, card or page layout picked from a built-in template opens its gaps, margins, paddings and radii on the Spacing or Radius token of the same size. A value off the scale, such as 24px, stays typed.

### CSS variables

Every token has a CSS variable for **Additional CSS** or a child theme. It's shown on the token's **Settings** tab with a **Copy var()** button.

```css
.my-box {
	padding: var(--k-space-s);
	border-radius: var(--k-radius-full);
	color: var(--k-color-1);
}
```

A variable is the set's prefix followed by the token's id:

| Set | Prefix |
| --- | --- |
| **Colors**, **Gradients** | `--k-color-`, `--k-gradient-` |
| **Font Families**, **Font Sizes**, **Font Weights** | `--k-font-`, `--k-font-size-`, `--k-font-weight-` |
| **Line Heights**, **Letter Spacing** | `--k-line-height-`, `--k-letter-spacing-` |
| **Spacing** | `--k-space-` |
| **Radius**, **Border Width** | `--k-radius-`, `--k-border-width-` |
| **Shadows**, **Durations**, **Easing** | `--k-shadow-`, `--k-duration-`, `--k-ease-` |

These tokens use the theme's own variable instead:

| Token | Variable |
| --- | --- |
| Font Families **Primary**, **Monospace** | `--k-font-sans-serif`, `--k-font-monospace` |
| Font Sizes, Font Weights and Line Heights **Base** | `--k-body-font-size`, `--k-body-font-weight`, `--k-body-line-height` |
| Spacing **XS**, **M**, **L**, **XL** | `--k-content-spacing-1` to `--k-content-spacing-4` |
| Radius **Base**, Border Width **Base** | `--k-border-radius`, `--k-border-width` |
| Durations **Fast**, **Base**, **Slow** | `--k-transition-duration-1` to `--k-transition-duration-3` |

To use a color with an opacity of its own, mix it with `transparent`:

```css
background: color-mix(in srgb, var(--k-color-1), transparent 50%);
```

### For developers

#### Override the shipped colors from a child theme

An entry in the child theme's `theme.json` whose `slug` matches a shipped token, `color-1` to `color-8` or `gradient-1` to `gradient-12`, replaces that token's value:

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

The new value becomes the token's default in the Customizer, so **Reset** returns to it. A value set in the Customizer still wins. Entries with other slugs don't add tokens.

#### Register tokens and palettes in PHP

`kalium()->style_tokens` has `register()` for a token in an existing set, `register_type()` for a set of your own and `register_palette()` for a palette. Call them on `after_setup_theme`:

```php
add_action( 'after_setup_theme', function () {
	kalium()->style_tokens->register( 'colors', 'brand', [
		'name'  => 'Brand',
		'value' => '#C15627',
		'dark'  => '#E58F6B',
	] );
} );
```

The token's variable is its id behind the set's prefix, here `--k-color-brand`. `dark` is a color's value in [Dark Mode](../dark-mode.md), or `same` for one value in both modes. Leave it out and Kalium suggests one. The `kalium_theme_colors_palettes` filter changes the list of built-in palettes, each a `title` and its `colors` by token id.

Once a token of the **Spacing** or **Durations** set is edited or registered, the whole set prints as plain values, and `--k-content-spacing-base` and `--k-transition-speed-factor` no longer drive it.
