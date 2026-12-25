---
description: >-
  Add a font at Kalium -> Typography from one of six sources, then pick it in
  the Customizer, a style token or a builder element.
---

# Fonts

You add the fonts your site uses in **Kalium** -> **Typography**. Adding a font puts it in every **Font Family** list. It changes no text until you pick it somewhere.

### Font sources

| Font Source | What it is |
| --- | --- |
| **Google Fonts** | Google's free font catalog. Fonts load from Google, or from your own server when **Pull Google Fonts** is on (see [Font Loading](font-loading.md)). |
| **Premium Fonts** | Fonts Laborator includes with Kalium. Their files download to your server. Installing one needs an active [license](../../getting-started/license/README.md): without it, the list shows a lock beside the font's name. |
| **System Fonts** | Fonts already on the visitor's device. Nothing downloads. |
| **Adobe Fonts** | Fonts from your Adobe Fonts web projects. See [Adding Adobe Fonts](how-to-add-a-font/adding-adobe-fonts.md). |
| **Self-Hosted Fonts** | Font files you upload to your own site. See [Adding Self-Hosted Fonts](how-to-add-a-font/adding-self-hosted-fonts.md). |
| **External Fonts** | A font service's stylesheet, added by its URL. See [Adding External Fonts](how-to-add-a-font/adding-external-fonts.md). |

### Add a Google, Premium or System font

{% stepper %}
{% step %}
#### Choose the font source

1. Go to **Kalium** -> **Typography**.
2. Click **Add Font**, next to the page title.
3. Under **Font Source**, choose **Google Fonts**, **Premium Fonts** or **System Fonts**.
4. Click **Continue**. The **Edit Font** screen opens.

<figure><img src="../../.gitbook/assets/how-to-add-a-font-source.png" alt="Add New Font with Google Fonts selected in the Font Source list and its description under Selected Font Source"><figcaption><p>Kalium -> Typography -> Add Font</p></figcaption></figure>
{% endstep %}

{% step %}
#### Pick the font and its variants

1. Under **Select Font**, find the font. Type in **Search fonts...**, or, for Google and Premium fonts, narrow the list with the **Category** filter.
2. Click the font. Its variants appear under **Select Variants**, on the right.
3. Tick each variant you need, for example Regular and Bold.

<figure><img src="../../.gitbook/assets/how-to-add-a-font-google.png" alt="Edit Font for a Google font: the font search (1), Inter selected (2) and the Regular (3) and Italic (4) variants ticked"><figcaption><p>Edit Font: Google Fonts</p></figcaption></figure>

Each variant is a separate download for your visitors, so tick only the ones you use. A System font's variants are fixed.
{% endstep %}

{% step %}
#### Save the font

Click **Save Changes**. The page reloads with the notice "Font updated." A Premium font, or a Google font while **Pull Google Fonts** is on, downloads its files to your server as you save.
{% endstep %}
{% endstepper %}

### Use the font

Pick the font wherever a **Font Family** list appears, under **Theme Fonts**:

* A setting in **Appearance** -> **Customize** -> **Styling** -> **Typography**, such as **Headings Font**. See [Typography](../../styling/typography.md).
* A font family token in **Styling** -> **Style Tokens**, such as **Primary**, the body font.
* Any builder element's **Typography**.
* Elementor's font picker. See [Elementor](../../other/page-builders/elementor.md).

The font then loads on every page that uses it.

The rest of the font's edit screen is optional. **Apply Font** and **Custom Selectors** apply the font from the font itself (see [Apply Font and Custom Selectors](custom-selectors.md)), and **Advanced Options** sets how it loads (see [Font Loading](font-loading.md)). **Change Source**, beside the font's source under the title, moves the font to another source once you click **Save Changes**.

### The font list

**Kalium** -> **Typography** lists every font you added, with its **Name**, **Font Preview**, **Source** and **Status**.

<figure><img src="../../.gitbook/assets/fonts-list.png" alt="Kalium -> Typography listing three fonts with the Name, Font Preview, Source and Status columns and the Add Font button"><figcaption><p>Kalium -> Typography</p></figcaption></figure>

Hover a font's name for its actions:

* **Edit**
* **Activate** or **Deactivate**: turns the font on or off without deleting it. Only active fonts load, and only active fonts appear in the **Font Family** lists.
* **Reinstall**: downloads the font's files again. Shown for Premium fonts, and for Google fonts while **Pull Google Fonts** is on.
* **Delete**

**Bulk actions** has **Activate**, **Deactivate**, **Reinstall** and **Delete** for the fonts you tick.

Fonts aren't part of the Customizer's options export. To move them to another site, or to turn every font off at once, see [Font Loading](font-loading.md).
