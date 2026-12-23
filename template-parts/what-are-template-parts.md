---
description: Reusable pieces of content and code you build once and show where and when you choose.
---

# What are Template Parts?

Template parts are pieces of content or code you build once and show on the pages you choose. This page covers what they're for, the six types, how they add to or replace part of a page, and the switch that turns them on.

You build a template part like a page, with the block editor, Elementor or WPBakery. Its Display Conditions decide where and when it shows: on one page, on every product, for logged-in visitors only, or during a date range.

Some things you can do with them:

* Show a banner during a holiday sale.
* Use a simpler footer on the checkout and thank-you pages.
* Show a different header to logged-in visitors.
* Add a call to action below a product's details.
* Give your products a [size guide](../post-types/woocommerce/general-settings/size-guide.md).
* Replace the default 404 page with something more useful.
* Open a newsletter popup when a visitor is about to leave.
* Add your own PHP, CSS or JavaScript without editing a theme file.

***

### The six types

| Type | What it does |
| --- | --- |
| **Section** | Content placed at a theme location, or anywhere with a shortcode. |
| **Header** | Replaces the site header wherever its conditions match. |
| **Footer** | Replaces the site footer wherever its conditions match. |
| **Page** | Replaces the whole page wherever its conditions match. |
| **Popup** | Opens over the page on load, scroll, click, exit intent and more. |
| **Snippet** | Runs your own PHP, JavaScript or CSS on the site. |

The first five are about content. **Snippet** is about code: it's where Kalium puts the advice to "add this to your functions.php file".

{% content-ref url="creating-template-parts/code-snippets/" %}
[code-snippets](creating-template-parts/code-snippets/)
{% endcontent-ref %}

***

### Add or replace

**Sections and Popups add to a page. Headers, Footers and Pages replace part of it.**

* A **Section** prints its content at a location you choose, such as after the header, and leaves the rest of the page as it is.
* A **Popup** opens over the page and leaves the page as it is.
* A **Header** takes the place of the headers in **Appearance** -> **Customize** -> **Header**: the **Global Header** and every header you added there.
* A **Footer** does the same for the footers in **Appearance** -> **Customize** -> **Footer**.
* A **Page** takes the place of the whole page's content.

If your Customizer header settings stop applying on some pages, a Header template part is very likely matching them. [Custom Headers](../general/header/custom-headers.md) covers the order Kalium uses to pick a page's header.

***

### Sections in builder layouts

A section can also go inside a layout you build in the Customizer, such as Page Layout, the blog's pages or a store page. Add the builder's **Section** element where it should show and choose the section. On the store's pages, this is how a section gets into the layout.

{% content-ref url="creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### Turn Template Parts on or off

Template Parts are on when you install Kalium. To turn them off or back on:

1. Go to **Kalium** -> **Settings**.
2. Click **Template Parts** in the left column.
3. Turn **Template Parts Extension** off or on. It saves at once.

<figure><img src="../.gitbook/assets/what-are-template-parts-extension.png" alt="Kalium -> Settings with the Template Parts tab (1) and the Template Parts Extension switch (2) marked"><figcaption><p>Kalium -> Settings -> Template Parts</p></figcaption></figure>

Turned off, the **Kalium** -> **Template Parts** menu is removed, no template part shows and no snippet runs.

{% hint style="success" %}
Nothing is deleted: your template parts come back when you turn it on again.
{% endhint %}

{% content-ref url="../getting-started/theme-settings/template-parts.md" %}
[template-parts.md](../getting-started/theme-settings/template-parts.md)
{% endcontent-ref %}
