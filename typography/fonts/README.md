---
description: Add fonts at Kalium -> Typography from six sources, then use them in the Customizer, the builder and your own selectors.
---

# Fonts

**Kalium** -> **Typography** is where you add the fonts your site uses. This page covers the six font sources, the font list, and the places a font you add can be used.

***

### Adding a font and using it

Adding a font makes it available. It doesn't change any text on its own. You then pick it where you want it:

* **In the Customizer.** **Appearance** -> **Customize** -> **Styling** -> **Typography** sets the site's text: **Base Font**, **Headings Font**, **H1** to **H6**, **Buttons**, **Inputs**, **Labels**, **Quote**, **Pullquote** and **Pre & Code**.
* **In the builder.** Every element's **Typography** setting has a **Font Family** list.
* **In Style Tokens.** A font family token in **Styling** -> **Style Tokens** can name one of your fonts.
* **On the font itself.** **Apply Font** and **Custom Selectors**, on the font's own edit screen, apply it to parts of the page you choose.

The **Font Family** lists group fonts as **Theme Fonts** (the active fonts you add here), **WP Fonts** (fonts from **Appearance** -> **Fonts** and the theme's `theme.json`) and **System Fonts**. Elementor's font picker lists your fonts under **Theme Fonts** too.

A font picked in the Customizer, in a token or in a builder element loads on every page that uses it. You don't need to tick anything under **Apply Font** for that.

{% content-ref url="../../styling/typography.md" %}
[typography.md](../../styling/typography.md)
{% endcontent-ref %}

***

### Font sources

When you add a font, you first choose its **Font Source**:

| Font Source | What it is |
| --- | --- |
| **Google Fonts** | Google's free font catalog. Fonts load from Google, or from your own server when **Pull Google Fonts** is on in **Kalium** -> **Settings** -> **Typography**. |
| **Premium Fonts** | Fonts Laborator includes with Kalium. Their files download to your server, and installing one needs an active license. |
| **Adobe Fonts** | Fonts from your Adobe Fonts web projects. Needs your **Adobe Fonts API Token**. |
| **Self-Hosted Fonts** | Font files you upload to your own site. |
| **External Fonts** | A font service's stylesheet, added by its URL. |
| **System Fonts** | Fonts already on the visitor's device. Nothing downloads. |

How to add each one:

<table data-column-title-hidden data-view="cards"><thead><tr><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Google Fonts, Premium Fonts and System Fonts</strong></td><td><a href="how-to-add-a-font/README.md">README.md</a></td></tr><tr><td><strong>Adobe Fonts</strong></td><td><a href="how-to-add-a-font/adding-adobe-fonts.md">adding-adobe-fonts.md</a></td></tr><tr><td><strong>Self-Hosted Fonts</strong></td><td><a href="how-to-add-a-font/adding-self-hosted-fonts.md">adding-self-hosted-fonts.md</a></td></tr><tr><td><strong>External Fonts</strong></td><td><a href="how-to-add-a-font/adding-external-fonts.md">adding-external-fonts.md</a></td></tr></tbody></table>

{% hint style="info" %}
A Premium font can be installed only while your license is active. Without one, the font list shows a lock beside the font's name. See [License Activation](../../getting-started/installation/license-activation.md).
{% endhint %}

***

### The font list

**Kalium** -> **Typography** lists every font you've added, with its **Name**, **Font Preview**, **Source** and **Status**. Hover a font's name for its actions:

* **Edit** opens the font's edit screen.
* **Activate** or **Deactivate** turns the font on or off without deleting it.
* **Reinstall** downloads the font's files again. It shows for Premium fonts, and for Google fonts while **Pull Google Fonts** is on.
* **Delete** removes the font.

The same four actions are in the **Bulk actions** menu, for the fonts you tick.

Only active fonts load, and only active fonts appear in the **Font Family** lists.

<figure><img src="../../.gitbook/assets/fonts-list.png" alt="Kalium -> Typography listing three fonts with the Name, Font Preview, Source and Status columns and the Add Font button"><figcaption><p>Kalium -> Typography</p></figcaption></figure>

***

### Turning fonts off

**Kalium** -> **Settings** -> **Typography** -> **Typography Extension** turns the whole feature on or off. While it's off, no font you've added loads anywhere, and **Kalium** -> **Typography** shows a notice that fonts are disabled.

The same screen holds the loading settings every font follows, and **Import Fonts** and **Export Fonts** for moving your fonts to another site. Fonts aren't part of the Customizer's export, so move them from there.

{% content-ref url="../typography-settings.md" %}
[typography-settings.md](../typography-settings.md)
{% endcontent-ref %}
