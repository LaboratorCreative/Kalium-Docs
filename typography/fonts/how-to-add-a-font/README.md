---
description: Add a Google, Premium or System font at Kalium -> Typography, then pick it in the Customizer.
---

# How to Add a Font

This page adds a Google, Premium or System font and then uses it on your site. Adobe, Self-Hosted and External fonts have their own pages.

{% hint style="info" %}
For the other sources, see [Adding Adobe Fonts](adding-adobe-fonts.md), [Adding Self-Hosted Fonts](adding-self-hosted-fonts.md) and [Adding External Fonts](adding-external-fonts.md).
{% endhint %}

***

### Add the font

1. Go to **Kalium** -> **Typography**.
2. Click **Add Font**, next to the page title.
3. Under **Font Source**, choose **Google Fonts**, **Premium Fonts** or **System Fonts**.
4. Click **Continue**. The **Edit Font** screen opens.
5. Under **Select Font**, find the font. Type in **Search fonts...**, or, for Google and Premium fonts, narrow the list with the **Category** filter.
6. Click the font. Its variants appear under **Select Variants**, on the right.
7. Tick each variant you need, for example Regular and Bold.
8. Click **Save Changes**.

{% hint style="warning" %}
Screenshot needed: Add New Font, the Font Source list with Google Fonts selected and its description under Selected Font Source.
{% endhint %}

{% hint style="warning" %}
Screenshot needed: Edit Font for a Google font, with Select Font on the left and Select Variants on the right, two variants ticked.
{% endhint %}

The page reloads with the notice "Font updated." A Premium font, or a Google font while **Pull Google Fonts** is on, downloads its files to your server when you save.

{% hint style="info" %}
**Select only the variants you use.** Each variant is a separate download for your visitors. Most sites need Regular and Bold.
{% endhint %}

For a System font, the variants are fixed and can't be unticked.

***

### Use the font on your site

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Open a setting, for example **Base Font** or **Headings Font**.
3. In **Font Family**, choose your font under **Theme Fonts**.
4. Click **Publish**.

The font loads on every page that setting styles. You can also pick it in any builder element's **Typography**.

{% content-ref url="../../../styling/typography.md" %}
[typography.md](../../../styling/typography.md)
{% endcontent-ref %}

***

### Apply Font

**Apply Font**, below the font picker on the edit screen, applies the font straight from here. It's optional, and every box starts unticked.

* **Sitewide**: the default font for the page.
* **Headings**: H1 to H6.
* **Paragraphs**: paragraphs and plain text.

Tick a box, then choose the variant it uses from the list in that box. Click **Save Changes**.

A Sitewide or Headings font gives way to **Base Font** or **Headings Font** in the Customizer once you change that setting. See [How fonts and Customizer settings meet](../custom-selectors.md#how-fonts-and-customizer-settings-meet).

{% hint style="warning" %}
Screenshot needed: Apply Font on a font's edit screen, with its "Optional" subtitle and the Sitewide, Headings and Paragraphs boxes unticked.
{% endhint %}

***

### Other settings on the edit screen

* **Custom Selectors** applies the font to parts of the page you name, with sizes per device. See [Custom Selectors](../custom-selectors.md).
* **Advanced Options**, at the bottom, holds **Conditional Loading**, **Font preload**, **Import font** and **Font status**. See [Advanced Settings](../advanced-settings.md).
* **Change Source**, beside the font's source under the title, switches the font to another source. Nothing changes until you click **Save Changes**.
