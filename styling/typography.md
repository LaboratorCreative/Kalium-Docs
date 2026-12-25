---
description: >-
  Change the font, size, weight and spacing of body text, headings, buttons,
  forms, quotes and code, per device, in the Customizer.
---

# Typography

**Styling** -> **Typography** sets the font, size, weight and spacing of your body text, headings, buttons, form fields, quotes and code. Fonts are added in **Kalium** -> **Typography** and assigned here.

<figure><img src="../.gitbook/assets/typography-sections.png" alt="The Typography section with the Global, Headings, Buttons & Forms and Quotes & Code groups"><figcaption><p>Styling -> Typography</p></figcaption></figure>

### Put your headings in another font

1. Go to **Kalium** -> **Typography** and click **Add Font**. Choose the source, pick the font and its variants, then click **Save Changes**. [Fonts](../typography/fonts/README.md) has each step.
2. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
3. Click **Headings Font**.
4. In **Font Family**, pick your font under **Theme Fonts**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: Styling -> Typography with one font already added in Kalium -> Typography. Click Headings Font and open the Font Family list on the Font tab. Show: the Headings Font panel, the open list with the Theme Fonts group and the added font marked; crop out the settings below Headings. Caption: "Styling -> Typography -> Headings Font".
{% endhint %}

The preview shows the font at once, and the site loads it on every page with a heading. You don't need to tick anything on the font itself. The same steps work for **H1** to **H6**, **Buttons**, **Inputs**, **Labels**, **Quote** and **Pullquote**.

#### The body font is the Primary token

**Base Font**'s **Font Family** follows the **Primary** font token, so its field lists tokens, not fonts. To change your body font, do one of these:

* Set the font on the token, in **Styling** -> **Style Tokens** -> **Typography** -> **Font Families** -> **Primary**. Everything that follows **Primary** changes with it.
* Click **Use a value**, the hexagon beside **Font Family** in **Base Font**, then pick the font from the list.

**Pre & Code** works the same way with the **Monospace** token. See [Style Tokens](style-tokens/README.md).

{% hint style="warning" %}
Screenshot needed: Styling -> Typography, click Base Font and stay on the Font tab, untouched. Show: the Font Family row as a token field reading Primary, with the hexagon button beside its label marked; crop out the rest of the section. Caption: "Base Font follows the Primary font token".
{% endhint %}

### Change a setting

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Click the setting's field, for example **H2**. A panel opens with the **Font**, **Size** and **Text** tabs.
3. Pick the device in the setting's label: **Desktop**, **Tablet** or **Mobile**.
4. Change the values you want.
5. Click outside the panel to close it.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/typography-h2-size-tab.png" alt="The H2 field, marked 2, open on its Size tab, with the device icon in its label marked 3 and the Use a token button beside Font Size pointed out by a note"><figcaption><p>Styling -> Typography -> H2</p></figcaption></figure>

Set the desktop value first, then change only what differs on smaller screens: a device you leave empty takes the larger device's value. See [Responsive Settings](../other/responsive-settings.md).

### The settings

| Group | Setting | Styles |
| --- | --- | --- |
| **Global** | **Base Font** | The body text of the whole site |
| | **Headings Font** | All headings at once. A level's own setting wins where both set the same value |
| **Headings** | **H1** to **H6** | One heading level each |
| **Buttons & Forms** | **Buttons** | The theme's buttons, form buttons and the Button block. Small and large buttons keep their own font sizes |
| | **Inputs** | The text typed in fields, selects and text areas |
| | **Labels** | Form field labels |
| **Quotes & Code** | **Quote** | Quotes, including the Quote block |
| | **Pullquote** | The Pullquote block |
| | **Pre & Code** | Preformatted text, inline code and keyboard text |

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

### The fields

* **Font** tab: **Font Family**, **Weight** and **Style** (**Normal** or **Italic**).
* **Size** tab: **Font Size** in PX, REM or EM, **Line Height** as a plain number such as 1.5, PX or EM, and **Letter Spacing** in EM or PX, which can be negative.
* **Text** tab: **Transform** (**Uppercase**, **Capitalize** or **Lowercase**).

**Weight** lists the weights the chosen family has. You can also type one from 1 to 1000, such as 350 for a variable font. A weight the new family lacks stays selected and reads "(unavailable)".

An empty field, or the globe icon on **Style** and **Transform**, leaves the value to the surrounding text. A field you changed shows a dot: hover it to reset the field.

### Starting values

**Font Family**, **Weight**, **Font Size**, **Line Height** and **Letter Spacing** can each follow a typography token, through the **Use a token** button beside the field's label. **Base Font**'s **Font Size** is the one exception: it takes a typed value, and shows the theme's 18px in gray while empty. Most settings start on tokens:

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

The pixels in brackets are the tokens' shipped values. Change a size token and the headings on it follow.

### Which fonts you can pick

**Font Family** lists **Inherit** first, then three groups:

* **Theme Fonts**: the active fonts you added in **Kalium** -> **Typography**.
* **WP Fonts**: fonts from **Appearance** -> **Fonts** (the WordPress Font Library) and from a theme's `theme.json`.
* **System Fonts**: fonts already on your visitors' devices, which load nothing.

A font picked here also shows in the block editor and the classic editor, so your content looks the same while you write it.

A font can also apply itself from its own edit screen, with **Apply Font** or **Custom Selectors**. A setting here wins over it once the setting holds a value. See [Apply Font and Custom Selectors](../typography/fonts/custom-selectors.md).

### Text elsewhere on the site

This section sets the site's base text. Other text is styled where it's laid out:

* Headers, footers, menu panels, page and shop layouts and their cards: each row's or element's **Typography** in the builder, which has the same fields and font list. See [Element Settings](../builder/element-settings.md).
* Sidebar widgets: **Widgets Title** and **Widgets Content**, on a sidebar style's **Style** tab. See [Sidebar Styles](../general/sidebars/sidebar-styles.md).
* Portfolio: **Filters**, **Card Title** and **Card Subtitle** on **Portfolio Page** -> **Style**, and **Title**, **Subtitle** and **Arrows** in **Project Page** -> **Navigation**.

{% hint style="info" %}
Coming from Kalium 4? The **Font Sizes** screen is gone, and the upgrade moved your sizes. See [Where Font Sizes Went](../getting-started/migrating-from-kalium-4-to-5/font-sizes.md).
{% endhint %}

To add the fonts you'll pick here, continue with Fonts.

{% content-ref url="../typography/fonts/README.md" %}
[README.md](../typography/fonts/README.md)
{% endcontent-ref %}
