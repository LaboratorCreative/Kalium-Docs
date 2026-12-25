---
description: >-
  The widgets Kalium adds to Elementor, its lightbox on Elementor's image
  widgets, and how your Kalium fonts and colors show in Elementor.
---

# Elementor

Elementor is a visual page builder: you drag widgets onto the page and see the result as you work. Kalium adds three widgets to it, its lightbox, and your fonts and colors. To install Elementor, go to **Plugins** -> **Add New Plugin** and search for it.

### Kalium's widgets

Open the widget panel in Elementor and look for the **Kalium** category, or search for the widget's name.

<figure><img src="../../.gitbook/assets/elementor-elements.jpg" alt=""><figcaption></figcaption></figure>

| Widget | What it shows | Offered |
| --- | --- | --- |
| **Portfolio Items** | A grid of portfolio items, with the layout, column and filter choices of a portfolio page | While **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio** |
| **Blog Posts** | A grid of posts. Pick which posts show, the columns, and a **Card Template**: **Same as Blog Archive**, a built-in template, or one of your own under **User Templates**. See [Post Card](../../post-types/blog/post-card.md) | Always |
| **Content Section** | A Section template part. Choose it in **Display Section**, and turn on **Check Display Conditions** to show it only where its Display Conditions match | While **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts** |

The category takes the theme's name, so a white-labeled site shows the name set in **White Label**.

For the wishlist and the compare table, put `[kalium_wishlist]` or `[kalium_compare]` in Elementor's **Shortcode** widget. See [Shortcodes](../shortcodes.md).

### Kalium's lightbox on image widgets

Elementor's **Image**, **Basic Gallery** and **Gallery** widgets get one more choice in their lightbox setting: **Kalium Default**. Pick it and the widget's images open in Kalium's own [Lightbox](../lightbox.md), with the look you set in **Appearance** -> **Customize** -> **General** -> **Lightbox**. On a white-labeled site the choice carries the name set in **White Label**.

{% hint style="warning" %}
Screenshot needed: in Elementor, select an Image widget whose Link is set to Media File and open its lightbox dropdown. Show: the widget's Content tab with the dropdown open and the Kalium Default choice. Caption: "Kalium Default in an Image widget's lightbox setting".
{% endhint %}

### Your fonts and colors

Every active font in **Kalium** -> **Typography** shows in Elementor's font picker, in a **Theme Fonts** group at the top of the list, while **Typography Extension** is on in **Kalium** -> **Settings** -> **Typography**. See [Fonts](../../typography/fonts/README.md).

Your colors are in Elementor's **Global Colors**:

* **Theme Color 1** to **Theme Color 8**, and any color you added, from **Styling** -> **Style Tokens** -> **Colors**.
* The heading colors you changed in **Styling** -> **Colors**, such as **Theme Headings (H1 - H6)**.

Pick a global color in place of a hex value, and every widget that uses it changes when you change the token. See [Style Tokens](../../styling/style-tokens/README.md).

### Template parts and Elementor Pro's Theme Builder

Template parts of type **Section**, **Header**, **Footer**, **Popup** and **Page** open in Elementor's editor like a normal page. A **Snippet** holds code, so Elementor isn't offered for it. See [Creating a Section](../../template-parts/creating-template-parts/creating-a-section/README.md).

An archive, such as the portfolio's, isn't a page a builder can open. To build one with Elementor, use a template part of type **Page**. See [Replace a Page](../../template-parts/creating-template-parts/replace-a-page.md).

With Elementor Pro, a header, footer or archive can come from its Theme Builder or from Kalium. Pick one for each part of the page: where a Theme Builder template shows, it replaces that part, and the Customizer's settings for it no longer apply. Where no Theme Builder header or footer matches, Kalium shows its own.

WPBakery, the builder that comes with Kalium, is next:

{% content-ref url="wpbakery.md" %}
[wpbakery.md](wpbakery.md)
{% endcontent-ref %}
