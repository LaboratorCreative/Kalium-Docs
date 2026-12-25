---
description: >-
  WPBakery comes with Kalium: how to install it, the 26 elements Kalium adds,
  and what it adds to WPBakery's own image and icon elements.
---

# WPBakery

WPBakery Page Builder comes with Kalium and is licensed through your theme license, so there's no separate key to enter. To install it, go to **Kalium** -> **Plugins** and install **WPB Page Builder**.

Kalium hides WPBakery's own license prompts and notices. If you activate WPBakery with a license of your own, you get its own updates and notices again.

### Kalium's elements

Kalium adds 26 elements. In the **Add Element** window they're on the **Laborator** tab. **Portfolio**, **Masonry Portfolio** and **Like + Share** are also on a **Portfolio** tab, and **Products Carousel** on a **WooCommerce** tab.

<figure><img src="../../.gitbook/assets/wpbakery-elements.jpg" alt=""><figcaption></figcaption></figure>

| Element | What it does |
| --- | --- |
| **Heading** | A styled heading |
| **Button** | A button |
| **Alert Box** | A colored message box |
| **Divider** | A horizontal separator |
| **Auto Type** | Text that types itself out, cycling through phrases |
| **Scroll Box** | A scrollable area within the page |
| **Portfolio** | A grid of portfolio items |
| **Masonry Portfolio**, **Portfolio Item** | A masonry grid of portfolio items, and one item within it |
| **Like + Share** | The like and share buttons of a portfolio item |
| **Blog Posts** | A grid of posts |
| **Products Carousel** | A sliding row of WooCommerce products |
| **Dribbble Gallery** | Shots from a Dribbble account |
| **Team Members**, **Team Member**, **Placeholder** | A team grid, one person within it, and an empty slot |
| **Clients**, **Client Logo** | A logo strip, and one logo within it |
| **Service Box**, **Service Content** | A service box, and its content |
| **Pricing Table** | A pricing plan column |
| **Content Section** | A Section template part |
| **Contact Form** | A contact form |
| **Map**, **Map Location** | A Google map, and a pin within it |
| **Social Networks** | Your **Global Social Icons** |

An element that belongs inside another, such as **Team Member** in **Team Members**, is offered only there: add the container first.

Some elements depend on a feature:

* The four portfolio elements need **Portfolio Extension** on, in **Kalium** -> **Settings** -> **Portfolio**.
* **Content Section** needs **Template Parts Extension** on, in **Kalium** -> **Settings** -> **Template Parts**.
* **Products Carousel** needs WooCommerce.
* **Map** needs a Google Maps API key, or Google shows a gray box. Enter it in **Kalium** -> **Settings** -> **Integrations**, under **Google Maps API Key**. See [Integrations](../integrations.md).

**Portfolio**, **Masonry Portfolio**, **Team Members** and **Clients** have a **Reveal Effect**, the animation their items appear with: **None**, **Fade In**, **Slide and Fade** (the default), **Fade In (one by one)** or **Slide and Fade (one by one)**.

What Kalium has no WPBakery element for goes in a **Text Block** as a shortcode: another social icons group with `[kalium_social_icons]`, the wishlist with `[kalium_wishlist]`, the compare table with `[kalium_compare]`. See [Shortcodes](../shortcodes.md). There's no breadcrumb element: breadcrumbs are an element of the theme's own builder. See [Breadcrumbs](../breadcrumbs.md).

### Blog Posts

* **Blog Query**: which posts show, and how many (3 by default).
* **Columns**: 1 to 6, 3 by default.
* **Gap**: the space between the cards in pixels. Empty, the grid keeps its own spacing.
* **Card Template**: **Same as Blog Archive**, the built-in post card templates and your own. **Lisbon** by default. See [Post Card](../../post-types/blog/post-card.md).
* **Masonry**: lays the cards out as a masonry grid.
* **More Link**: a button after the posts.

### What Kalium adds to WPBakery's own elements

* **Single Image**, **Image Gallery** and **Image Carousel** get the on-click choice **Open in theme default lightbox**, which opens their images in Kalium's [Lightbox](../lightbox.md). A grid item's image has the same choice in its link setting.
* **Single Image** gets **Retina image**. Turn it on and the image shows at half its size, so a 500x500 image shows at 250x250 and stays sharp on high-density screens.
* **Icon** gets the **Linea** icon library, beside WPBakery's own.

{% hint style="warning" %}
Screenshot needed: edit a Single Image element in WPBakery and open its on-click dropdown. Show: the element's settings with the dropdown open on Open in theme default lightbox, and the Retina image checkbox. Caption: "Single Image with Kalium's lightbox and Retina image".
{% endhint %}

### Template parts

Template parts of type **Section**, **Header**, **Footer**, **Page** and **Popup** can be built with WPBakery. See [Creating a Section](../../template-parts/creating-template-parts/creating-a-section/README.md).

A page that shows tags such as `[vc_row]` as plain text was built with WPBakery while the plugin is now off. Activate it from **Kalium** -> **Plugins** and the page renders again. For the tags Kalium adds on its own, see:

{% content-ref url="../shortcodes.md" %}
[shortcodes.md](../shortcodes.md)
{% endcontent-ref %}
