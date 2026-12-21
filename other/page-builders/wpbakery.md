---
description: >-
  WPBakery Page Builder is bundled with Kalium, which adds 26 elements to it.
  This page lists them and covers the Map's API key.
---

# WPBakery

WPBakery Page Builder is bundled with Kalium and licensed through your theme license, so there's nothing extra to buy and no separate key to enter. This page covers installing it, the 26 elements Kalium adds, the **Blog Posts** element, the **Map** element's API key, and template parts built with WPBakery.

To install it, go to **Kalium** -> **Plugins** and install **WPB Page Builder**.

{% hint style="info" %}
**You don't need to activate WPBakery yourself.** Kalium licenses it and hides WPBakery's own license prompts and notices. If you activate WPBakery with a license of your own, you get WPBakery's own updates and notices instead.
{% endhint %}

***

### Kalium's elements

Kalium adds **26 elements** to WPBakery. In the **Add Element** window, they're on the **Laborator** tab. The portfolio elements are also on a **Portfolio** tab, and **Products Carousel** on a **WooCommerce** tab.

<figure><img src="../../.gitbook/assets/wpbakery-elements.jpg" alt=""><figcaption></figcaption></figure>

**Content**

| Element | What it does |
| --- | --- |
| **Heading** | A styled heading |
| **Button** | A button |
| **Alert Box** | A colored message box |
| **Divider** | A horizontal separator |
| **Auto Type** | Text that types itself out, cycling through phrases |
| **Scroll Box** | A scrollable area within the page |

**Listings**

| Element | What it does |
| --- | --- |
| **Portfolio** | A grid of portfolio items |
| **Masonry Portfolio** | A masonry grid of portfolio items |
| **Portfolio Item** | One item within a **Masonry Portfolio** |
| **Like + Share** | The like and share buttons of a portfolio item |
| **Blog Posts** | A grid of posts |
| **Products Carousel** | A sliding row of WooCommerce products |
| **Dribbble Gallery** | Shots from a Dribbble account |

**People and services**

| Element | What it does |
| --- | --- |
| **Team Members** / **Team Member** | A team grid, and one person within it |
| **Placeholder** | An empty slot inside a **Team Members** grid |
| **Clients** / **Client Logo** | A logo strip, and one logo within it |
| **Service Box** / **Service Content** | A service box, and its content |
| **Pricing Table** | A pricing plan column |

**Site pieces**

| Element | What it does |
| --- | --- |
| **Content Section** | Places a template part of type **Section** |
| **Contact Form** | A contact form |
| **Map** / **Map Location** | A Google map, and a pin within it |
| **Social Networks** | Your **Global Social Icons** |

{% hint style="info" %}
Several elements go only inside a container. **Team Member** and **Placeholder** belong in **Team Members**, **Portfolio Item** in **Masonry Portfolio**, **Client Logo** in **Clients**, **Service Content** in **Service Box**, and **Map Location** in **Map**. Add the container first, then the items inside it.
{% endhint %}

Some elements depend on another feature:

* **Portfolio**, **Masonry Portfolio**, **Portfolio Item** and **Like + Share** need **Portfolio Extension** on, in **Kalium** -> **Settings** -> **Portfolio**.
* **Products Carousel** needs WooCommerce.
* **Content Section** needs **Template Parts Extension** on, in **Kalium** -> **Settings** -> **Template Parts**.

**Social Networks** shows the **Global Social Icons** only. To show another group in a WPBakery page, put the `[kalium_social_icons]` shortcode with its `group` attribute in a **Text Block**. See [Social Icons](../social-icons.md).

{% hint style="warning" %}
WPBakery has no **Breadcrumb** element from Kalium. A page saved with the old one keeps its shortcode, but nothing renders it. To show a breadcrumb trail, use the builder's **Breadcrumb** element. See [Breadcrumbs](../breadcrumbs.md).
{% endhint %}

***

### Blog Posts

**Blog Posts** shows a grid of posts. Its settings:

* **Blog Query**: which posts show, and how many (3 by default).
* **Columns**: 1 to 6, 3 by default.
* **Gap**: the space between the cards, in pixels. Leave it empty to keep the grid's own spacing.
* **Card Template**: the design of each post. **Same as Blog Archive** uses the blog archive's card. The built-in Post Card templates and your own follow. The default is **Lisbon**.
* **Masonry**: lays the cards out as a masonry grid.
* **More Link**: a button after the posts.

{% content-ref url="../../post-types/blog/post-card.md" %}
[post-card.md](../../post-types/blog/post-card.md)
{% endcontent-ref %}

***

### Google Maps needs an API key

The **Map** element needs a Google Maps API key before it shows a map. Without one, Google shows a gray box with a warning.

1. Go to **Kalium** -> **Settings** -> **Integrations**.
2. Enter your key in **Google Maps API Key**.
3. Save the settings.

The same key is used by ACF's Google Map fields.

{% content-ref url="../integrations.md" %}
[integrations.md](../integrations.md)
{% endcontent-ref %}

***

### Building template parts with WPBakery

Template parts of type **Section**, **Header**, **Footer**, **Page** and **Popup** can be built with WPBakery.

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/creating-a-section-with-wpbakery.md" %}
[creating-a-section-with-wpbakery.md](../../template-parts/creating-template-parts/creating-a-section/creating-a-section-with-wpbakery.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>The portfolio elements are missing</summary>

**Portfolio Extension** is off in **Kalium** -> **Settings** -> **Portfolio**.

</details>

<details>

<summary>Content Section is missing</summary>

**Template Parts Extension** is off in **Kalium** -> **Settings** -> **Template Parts**.

</details>

<details>

<summary>WPBakery is asking for a purchase code</summary>

You can ignore it. The theme licenses WPBakery for you.

</details>

<details>

<summary>My page shows shortcodes as plain text, like <code>[vc_row]</code></summary>

WPBakery is deactivated. Install or activate it from **Kalium** -> **Plugins** and the page renders again. Your content is safe.

</details>

<details>

<summary>The map is a gray box</summary>

Add a Google Maps API key in **Kalium** -> **Settings** -> **Integrations**.

</details>
