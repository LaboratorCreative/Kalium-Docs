---
description: >-
  The three widgets Kalium adds to Elementor, and how your Kalium fonts and
  colors reach Elementor's pickers.
---

# Elementor

Elementor is a visual page builder: you drag widgets onto the page and see the result as you work. This page covers the widgets Kalium adds, how your Kalium fonts and colors show in Elementor, template parts built with Elementor, and Elementor Pro's Theme Builder.

To install Elementor, go to **Plugins** -> **Add New Plugin** and search for Elementor. It isn't listed in **Kalium** -> **Plugins**.

***

### Kalium's widgets

Open the widget panel in Elementor and look for the **Kalium** category, or search for the widget's name.

**Portfolio Items**\
A grid of portfolio items, with the layout, column and filter choices of a portfolio page. It's offered only while **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio**.

**Blog Posts**\
A grid of posts. Pick which posts show, the columns, and a **Card Template**: **Same as Blog Archive**, a built-in Post Card template, or one of your own under **User Templates**. See [Post Card](../../post-types/blog/post-card.md).

**Content Section**\
Places a template part of type **Section**. Choose it in **Display Section**, and turn on **Check Display Conditions** to show it only where its Display Conditions match. It's offered only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**.

<figure><img src="../../.gitbook/assets/elementor-elements.jpg" alt=""><figcaption></figcaption></figure>

The category takes the theme's name, so a white-labeled site shows the name set in **White Label**.

***

### Your Kalium fonts in Elementor

Every active font in **Kalium** -> **Typography** shows in Elementor's font picker, in a **Theme Fonts** group at the top of the list. Set a font up once and use it in both.

{% content-ref url="../../typography/fonts/" %}
[fonts](../../typography/fonts/)
{% endcontent-ref %}

***

### Your Kalium colors in Elementor

Your colors are in Elementor's **Global Colors** when you pick a color in a widget:

* **Theme Color 1** to **Theme Color 8**, and any color you added, from **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** -> **Colors**.
* The heading colors you changed in **Appearance** -> **Customize** -> **Styling** -> **Colors**, such as **Theme Headings (H1 - H6)**.

Pick a global color in place of a hex value. When you change the token later, every widget that uses it changes with it.

{% content-ref url="../../styling/style-tokens/README.md" %}
[Style Tokens](../../styling/style-tokens/README.md)
{% endcontent-ref %}

{% content-ref url="../../styling/colors.md" %}
[colors.md](../../styling/colors.md)
{% endcontent-ref %}

***

### Building template parts with Elementor

Template parts of type **Section**, **Header**, **Footer**, **Popup** and **Page** open in Elementor's editor, like a normal page.

A **Snippet** holds code, not layout, so Elementor isn't offered for it.

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/creating-a-section-with-elementor.md" %}
[creating-a-section-with-elementor.md](../../template-parts/creating-template-parts/creating-a-section/creating-a-section-with-elementor.md)
{% endcontent-ref %}

***

### Elementor Pro's Theme Builder

With Elementor Pro, you have two ways to replace a header, footer or archive: Elementor's Theme Builder, or Kalium's own header, footer and template parts. Pick one for each part of the page.

When no Theme Builder header or footer matches a page, Kalium shows its own header and footer there.

{% hint style="info" %}
**A Kalium setting stopped working after you built with the Theme Builder.** An Elementor template replaces that part of the page, so the Customizer no longer controls it.
{% endhint %}

***

### Common questions

<details>

<summary>A Kalium widget is missing from the panel</summary>

**Portfolio Items** needs **Portfolio Extension** on, and **Content Section** needs **Template Parts Extension** on. Both are in **Kalium** -> **Settings**.

</details>

<details>

<summary>My theme fonts aren't in Elementor's picker</summary>

Only fonts that are active in **Kalium** -> **Typography** are passed to Elementor, and only while **Typography Extension** is on in **Kalium** -> **Settings** -> **Typography**. Check both, then reload the editor.

</details>

<details>

<summary>The page looks different in the editor than on the site</summary>

This is usually caching. Clear your caching plugin and reload.

</details>

<details>

<summary>I can't edit a portfolio archive with Elementor</summary>

An archive isn't a normal page, so a builder can't open it. Use a template part of type **Page**.

</details>

{% content-ref url="../../template-parts/creating-template-parts/replace-a-page.md" %}
[replace-a-page.md](../../template-parts/creating-template-parts/replace-a-page.md)
{% endcontent-ref %}
