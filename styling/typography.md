---
description: >-
  Set the font, size, weight and spacing of body text, headings, buttons,
  forms, quotes and code, per device, in the Customizer.
---

# Typography

This page covers the fourteen settings in **Appearance** -> **Customize** -> **Styling** -> **Typography**: what each one styles, the fields it offers, how devices and Style Tokens work in them, and which fonts you can pick. It ends with where each 4.x **Font Sizes** setting went.

Fonts themselves are added in **Kalium** -> **Typography**. This section is where you assign them.

<figure><img src="../.gitbook/assets/typography-sections.png" alt="The Typography section with the Global, Headings, Buttons & Forms and Quotes & Code groups"><figcaption><p>Styling -> Typography</p></figcaption></figure>

***

### Change a setting

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Click the setting's field, for example **H2**. A panel opens with the **Font**, **Size** and **Text** tabs.
3. Pick the device in the setting's label: **Desktop**, **Tablet** or **Mobile**.
4. Change the values you want.
5. Click outside the panel to close it.
6. Click **Publish**.

The preview updates as you type, before you publish.

<figure><img src="../.gitbook/assets/typography-h2-size-tab.png" alt="The H2 field, marked 2, open on its Size tab, with the device icon in its label marked 3 and the Use a token button beside Font Size pointed out by a note"><figcaption><p>Styling -> Typography -> H2</p></figcaption></figure>

***

### The settings

The section groups its settings under four headings.

| Group | Setting | Styles |
| --- | --- | --- |
| **Global** | **Base Font** | The body text of the whole site |
| | **Headings Font** | All headings, H1 to H6 |
| **Headings** | **H1** to **H6** | One heading level each |
| **Buttons & Forms** | **Buttons** | The theme's buttons and the Button block |
| | **Inputs** | The text inside form fields |
| | **Labels** | Form field labels |
| **Quotes & Code** | **Quote** | Quotes, including the Quote block |
| | **Pullquote** | The Pullquote block |
| | **Pre & Code** | Preformatted text and code |

Each setting offers only the fields its text can use:

| Setting | Font Family | Weight | Style | Font Size | Line Height | Letter Spacing | Transform |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Base Font** | Yes | Yes | | Yes | Yes | Yes | |
| **Headings Font** | Yes | Yes | Yes | | Yes | Yes | Yes |
| **H1** to **H6** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Buttons** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Inputs** | Yes | Yes | | Yes | Yes | | |
| **Labels** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Quote** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Pullquote** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Pre & Code** | Yes | Yes | | Yes | Yes | Yes | |

#### Base Font

The font of your body text. When its **Font Size** is empty, the field shows the theme's size, 18px, in gray.

#### Headings Font

Sets every heading at once. Use it for the font, weight and case your headings share. Each level's own setting, **H1** to **H6**, wins over it where both set the same value.

#### H1 to H6

One setting per heading level, each with its own size per device. They also style text given the `h1` to `h6` classes.

#### Buttons

The text of the theme's buttons, form buttons and the Button block. Small and large buttons keep their own font sizes, so the **Font Size** here reaches standard buttons only.

#### Inputs and Labels

**Inputs** styles the text you type in fields, selects and text areas. **Labels** styles the label above or beside a field.

#### Quote, Pullquote and Pre & Code

**Quote** styles quotes, but not the quote inside a Pullquote block, which **Pullquote** styles. **Pre & Code** styles preformatted text, inline code and keyboard text. Code inside a preformatted block keeps the block's size.

***

### The fields

The panel has up to three tabs:

* **Font**: **Font Family**, **Weight** and **Style** (**Normal** or **Italic**).
* **Size**: **Font Size**, **Line Height** and **Letter Spacing**.
* **Text**: **Transform** (**Uppercase**, **Capitalize** or **Lowercase**).

A tab with no fields for the setting is hidden.

* **Units.** **Font Size** takes PX, REM or EM. **Line Height** takes a plain number (the usual choice, such as 1.5), PX or EM. **Letter Spacing** takes EM or PX, and can be negative. Switching the unit converts the value.
* **Exact values.** A value you type is kept as typed, such as 22.8px. The slider moves in whole steps.
* **Weight.** The list offers only the weights the chosen family has. A weight the new family lacks stays selected and reads "(unavailable)". You can also type a custom weight from 1 to 1000, such as 350 for a variable font.
* **Inherit.** An empty field, or the globe icon on **Style** and **Transform**, leaves the value to the surrounding text.
* **Reset.** A field you've changed shows a dot. Hover it to reset it to the default.

When the panel is closed, the field shows a preview of the font and the values that are set. Click a part of it to open the panel on that tab.

***

### Per device

Every setting has its own values for **Desktop**, **Tablet** and **Mobile**. Pick the device in the setting's label.

* **Desktop** values apply on every screen, unless you set a value for a smaller device.
* **Tablet** values apply on screens up to 992px wide.
* **Mobile** values apply on screens up to 768px wide.

So set the desktop value first, then change only what needs to differ on smaller screens. A tablet value also reaches phones unless you set a mobile one.

***

### Style Tokens

**Font Family**, **Weight**, **Font Size**, **Line Height** and **Letter Spacing** can follow a Style Token instead of a typed value. **Base Font**'s **Font Size** is the one exception.

1. Click **Use a token**, the hexagon button beside the field's label.
2. Pick a token from the list, for example **3XL**.
3. Click **Publish**.

The setting now follows the token. Change the token in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**, under **Typography**, and every setting that uses it changes with it. Click the button again (**Use a value**) to type a value instead.

Most settings start on tokens:

| Setting | Starts on |
| --- | --- |
| **Base Font** | **Font Family**: **Primary**. **Weight**: **Base**. **Line Height**: **Base**. **Letter Spacing**: **Normal** |
| **Headings Font** | **Weight**: **Medium**. **Line Height**: **Tight** |
| **Buttons**, **Inputs** | **Weight**: **Base**. **Font Size**: 1em. **Line Height**: **Base** |
| **Pre & Code** | **Font Family**: **Monospace** |
| **Labels**, **Quote**, **Pullquote** | Nothing. They take the surrounding text's values |

The headings start on these sizes:

| Heading | Desktop | Tablet | Mobile |
| --- | --- | --- | --- |
| **H1** | **4XL** (40px) | 36.5px | 28px |
| **H2** | **3XL** (35px) | 32.4px | 24px |
| **H3** | **2XL** (30px) | 28.8px | 22px |
| **H4** | **XL** (27px) | 25.6px | 20px |
| **H5** | **L** (23px) | 22.8px | 19px |
| **H6** | **M** (20px) | 20px | 18.7px |

The pixel values in brackets are the tokens' starting values. Change a token and the headings that use it follow.

{% content-ref url="style-tokens/README.md" %}
[README.md](style-tokens/README.md)
{% endcontent-ref %}

{% content-ref url="style-tokens/settings-that-follow-a-token.md" %}
[settings-that-follow-a-token.md](style-tokens/settings-that-follow-a-token.md)
{% endcontent-ref %}

***

### Which fonts you can pick

**Font Family** lists **Inherit** first, then three groups, alphabetical within each:

* **Theme Fonts**: the fonts you've added in **Kalium** -> **Typography** and that are active.
* **WP Fonts**: fonts from **Appearance** -> **Fonts** (the WordPress Font Library) and from a theme's `theme.json`.
* **System Fonts**: fonts already on your visitors' devices, which load nothing.

To use a new font here:

1. Go to **Kalium** -> **Typography**.
2. Add the font and save it.
3. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
4. Pick the font in a setting's **Font Family**, under **Theme Fonts**.
5. Click **Publish**.

You don't need to tick **Apply Font** on the font for this. A Theme Font picked here loads on its own on every page that uses it.

{% content-ref url="../typography/fonts/how-to-add-a-font/" %}
[how-to-add-a-font](../typography/fonts/how-to-add-a-font/)
{% endcontent-ref %}

A font picked here also shows in the block editor and the classic editor, so your content looks the same while you write it.

{% hint style="info" %}
Theme Fonts load only while the **Typography Extension** is on, in **Kalium** -> **Settings** -> **Typography**. Turn it off and text set to a Theme Font shows in a fallback font instead.
{% endhint %}

#### Fonts applied in Kalium -> Typography

A font can also be applied from **Kalium** -> **Typography**, with **Apply Font** set to **Sitewide** or **Headings**. Where a setting here sets the same thing, the setting wins:

* **Base Font** wins over a **Sitewide** font, once it holds a value.
* **Headings Font** wins over a **Headings** font, once it holds a value.

While **Headings Font** and **H1** to **H6** are at their defaults, they print nothing, so a **Headings** font shows its own weight and style.

{% hint style="warning" %}
The first change you make to **Headings Font** saves all its values, the default weight and line height included, over the font's. If a font on **Headings** sets the weight you want, set **Weight** and **Line Height** in **Headings Font** too when you change it.
{% endhint %}

{% content-ref url="../typography/fonts/custom-selectors.md" %}
[custom-selectors.md](../typography/fonts/custom-selectors.md)
{% endcontent-ref %}

***

### Text elsewhere on the site

This section covers the site's base text. Other text is styled where it's laid out:

* **Header, footer and menu panels:** the Typography of the rows and elements in the builder.
* **Page, blog, shop and search layouts, and their cards:** the Typography of each element in the builder.
* **Sidebar widgets:** **Appearance** -> **Customize** -> **Sidebars**, on the sidebar style's **Style** tab, under **Typography**: **Widgets Title** and **Widgets Content**.
* **Portfolio:** **Portfolio Page**, on its **Style** tab: **Filters**, **Card Title** and **Card Subtitle**. **Project Page** -> **Navigation** has **Title**, **Subtitle** and **Arrows**.

Every builder element's **Typography** uses the same fields and font list as this section.

{% content-ref url="../builder/element-settings.md" %}
[element-settings.md](../builder/element-settings.md)
{% endcontent-ref %}

***

### Where 4.x Font Sizes went

Kalium 4 set sizes in **Kalium** -> **Typography** -> **Font Sizes**. That screen is gone in Kalium 5. Sizes are now set in this section and on the elements they style.

When you upgrade from Kalium 4, the v5 updater moves your saved Font Sizes for you. It writes each one only where the Kalium 5 setting is still empty, so it never overwrites a value you've set.

<details>

<summary>Where each 4.x Font Sizes group went</summary>

| 4.x Font Sizes group | Where it is in Kalium 5 |
| --- | --- |
| **Base Font** | **Styling** -> **Typography** -> **Base Font** (size and line height) |
| **Headings**, **H1** to **H6** | **Styling** -> **Typography** -> **H1** to **H6** |
| **Button**, **Standard** | **Styling** -> **Typography** -> **Buttons** |
| **Button**, **Extra Small**, **Small**, **Large**, **Extra Large** | No setting. Additional CSS |
| **Sidebars** | **Sidebars**, on the sidebar style's **Style** tab: **Widgets Title** and **Widgets Content** |
| **Header** | The header's elements: **Menu** on the main and bottom rows, **Sub Menu** on each Menu's submenu, **Logo** on the Logo's **Title Typography**, **Top Bar** on the top row, **Mini Cart** as Custom CSS on the Cart |
| **Header: Fullscreen**, **Header: Off-Canvas Top**, **Header: Off-Canvas Side**, **Header: Mobile Menu** | The menu panels' elements. Widget sizes become Custom CSS on their **Widget Area**. **Fullscreen Footer** has no equivalent |
| **Footer** | Custom CSS on the footer's **Widget Area** elements |
| **Page Title** | No setting. Additional CSS, unless the legacy page heading is turned on, which prints them itself. **Page Title** and **Page Description** also size the blog archive's heading |
| **Blog Page** | The **Post Card**'s elements |
| **Post Page**, **Title** and **Meta** | The single post layout's title and meta elements |
| **Post Page**, the other six | No setting. Additional CSS |
| **Shop Page**, card entries | The **Title**, **Price** and **Description** elements of the **Grid Product Card** and **List Product Card** |
| **Shop Page**, **Category Title** | The **Category Card**'s **Category Name** |
| **Product Page** | The **Product Page** layout's **Product Title**, **Product Price**, **Product Details**, **Product Reviews**, **Upsells** and **Related Products** |
| **Portfolio Page** | **Portfolio Page** -> **Style**: **Card Title**, **Card Subtitle** and **Filters**, for every portfolio post type |
| **Project Page**, **Navigation** | **Project Page** -> **Navigation**: **Title** and **Arrows** |
| **Project Page**, the other four | No setting. Additional CSS |
| **Search Results** | No setting. Additional CSS |

</details>

Sizes with no setting left go into **Appearance** -> **Customize** -> **Additional CSS**, in one block between these two lines:

```css
/* Kalium 4 Font Sizes */
/* End of Kalium 4 Font Sizes */
```

Edit or delete the rules inside it like any other CSS. The updater adds the block after your own CSS.

A few things work differently from 4.x:

* **Units.** Kalium 5 sizes take PX, REM or EM. The updater converts PT to PX and a % size to EM. A VW size has no equivalent and is dropped.
* **Your own CSS.** Sizes set here print after Additional CSS. If a rule of yours overrode a 4.x Font Sizes size, such as a rule on `h2`, set the size here instead.
* **Headings Font stays empty.** A font applied to **Headings** in **Kalium** -> **Typography** keeps styling your headings, as in 4.x.
* **Imports.** A 4.x font export string imports without its Font Sizes. A 4.x starter site keeps its Font Sizes, and the updater moves them here when it runs after the import.

To size one part of the page by its CSS class, add a custom selector to a font in **Kalium** -> **Typography**:

{% content-ref url="../typography/fonts/custom-selectors.md" %}
[custom-selectors.md](../typography/fonts/custom-selectors.md)
{% endcontent-ref %}

{% content-ref url="../getting-started/migrating-from-kalium-4-to-5/what-changes.md" %}
[what-changes.md](../getting-started/migrating-from-kalium-4-to-5/what-changes.md)
{% endcontent-ref %}
