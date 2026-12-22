---
description: >-
  Kalium works with the WordPress block editor, Elementor and WPBakery, and
  adds its own elements to each.
---

# Page Builders

You can build page content with the block editor, Elementor or WPBakery. This page compares the elements Kalium adds to each one, and covers installing a builder and finding a missing element.

You can use more than one builder on the same site. A page built with Elementor can sit beside one built with the block editor. Build each single page with one builder only.

***

### Which one to use

**The WordPress block editor** is part of WordPress. There's nothing to install. Start here if you're not sure.

**Elementor** is a visual editor with drag and drop and a live preview. Use it if you want detailed control over layout without code.

**WPBakery** is bundled with Kalium and licensed through it. Kalium adds the most elements to it.

{% hint style="info" %}
**If you installed a starter site**, keep using the builder it was built with. Moving a page to another builder means building that page again.
{% endhint %}

***

### What Kalium adds to each

| Element | Block editor | Elementor | WPBakery |
| --- | :---: | :---: | :---: |
| **Portfolio Items** | Yes | Yes | Yes (**Portfolio**) |
| **Blog Posts** | Yes | Yes | Yes |
| **Content Section** | Yes | Yes | Yes |
| **Social Icons** | Yes | | |
| 23 more elements | | | Yes |

All three builders get **Portfolio Items**, **Blog Posts** and **Content Section**. The block editor also gets a **Social Icons** block. WPBakery gets 26 elements in all.

{% content-ref url="block-editor.md" %}
[block-editor.md](block-editor.md)
{% endcontent-ref %}

{% content-ref url="elementor.md" %}
[elementor.md](elementor.md)
{% endcontent-ref %}

{% content-ref url="wpbakery.md" %}
[wpbakery.md](wpbakery.md)
{% endcontent-ref %}

***

### The shared elements

**Portfolio Items**\
A grid of portfolio items, with the layout and filter choices of a portfolio page. It's offered only while **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio**.

**Blog Posts**\
A grid of posts. You choose which posts, how many, the **Card Template** each post uses, and the columns. The block shows them as a carousel too: see [The Blog Posts block](block-editor.md#the-blog-posts-block).

**Content Section**\
Places a template part of type **Section** in the page. It's offered only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**.

**Social Icons** (block editor only)\
One of your social icons groups. See [Social Icons](../social-icons.md).

***

### Installing a builder

{% tabs %}
{% tab title="WPBakery" %}
Go to **Kalium** -> **Plugins** and install **WPB Page Builder**.
{% endtab %}

{% tab title="Elementor" %}
Go to **Plugins** -> **Add New Plugin**, search for Elementor and install it.
{% endtab %}

{% tab title="Block editor" %}
The block editor needs no install.
{% endtab %}
{% endtabs %}

{% content-ref url="../../getting-started/installation/installing-required-plugins.md" %}
[installing-required-plugins.md](../../getting-started/installation/installing-required-plugins.md)
{% endcontent-ref %}

***

### If a Kalium element is missing

<details>

<summary>Portfolio Items (or WPBakery's Portfolio) isn't there.</summary>

**Portfolio Extension** is off in **Kalium** -> **Settings** -> **Portfolio**.

</details>

<details>

<summary>Content Section isn't there.</summary>

**Template Parts Extension** is off in **Kalium** -> **Settings** -> **Template Parts**.

</details>

<details>

<summary>WPBakery's Products Carousel isn't there.</summary>

WooCommerce isn't active.

</details>

<details>

<summary>No Kalium elements at all.</summary>

Check that the builder plugin is active and up to date, then reload the editor.

</details>
