---
description: >-
  Show visitors where they are with the Breadcrumb element: where to place it,
  its settings, and how Breadcrumb NavXT fits in.
---

# Breadcrumbs

A breadcrumb is the trail of links from the home page to the page a visitor is on. Kalium builds the trail itself, and you place it with the **Breadcrumb** builder element. The Customizer has no site-wide breadcrumb switch: a breadcrumb shows where a layout holds the element.

{% hint style="warning" %}
Screenshot needed: a child page or a product on the site whose layout holds a Breadcrumb element above the title. Show: the trail with Home, at least one parent and the current page, and the title below it. Crop out the header and the rest of the page. Caption: "A breadcrumb trail".
{% endhint %}

### Add a breadcrumb

You can add the **Breadcrumb** element to any page layout (pages, the blog, custom post types, the search page and the store), to a header or footer, and to the menu panels.

1. Go to **Appearance** -> **Customize**.
2. Open the section that holds the layout, for example **Pages**, or **Header** -> **Global Header**.
3. In the dock, click the **+** in the column where the breadcrumb goes.
4. Click **Breadcrumb**.
5. Change its settings.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/breadcrumbs-content-tab.png" alt="The Breadcrumb element's settings open on the Content tab, with Home, Home Label, Current Page and Separator, above the selected Breadcrumb element in the Product Catalog builder"><figcaption><p>Breadcrumb element -> Content tab</p></figcaption></figure>

Some built-in templates already hold one: the **Hero** and **Hero Image** templates of **Pages**, the **Hero** template of an archive layout, the **Documentation** template of a single post layout, and the **Product Catalog** and **Product Page** templates. [Building a Layout](../builder/building-a-layout.md) shows how to add an element or start from a template.

### Breadcrumb settings

#### Content

* **Home**: starts the trail with the home page. On by default.
* **Home Label**: the home link's text. Empty, it reads **Home**. It shows while **Home** is on.
* **Current Page**: ends the trail with the current page, as plain text. On by default.
* **Separator**: the text between the links, `/` by default. Clear it to show no separator.

#### Style

The **Trail** section:

* **Link Color**: **Normal** and **Hover**. They start on your site's link colors.
* **Current Page Color**: starts on your text color. It shows while **Current Page** is on.
* **Separator Color**: starts on a muted text color. It shows while there's a **Separator**.
* **Gap** (per device): the space between a link and the separator, `0.5em` when empty.
* **Apply Link Style**: gives the links your site's [link style](../styling/link-styles.md). Off by default, so the links have no underline.

The **Background** section sets a color, gradient or image behind the trail. With a background set, the element gets some padding of its own, unless you set its **Padding**.

In a header row, the **Style** tab adds **Sticky Header** and **Transparent Header** sections while that header's sticky or transparent header is on. Each has its own **Link Color**, **Current Page Color** and **Separator Color**. In the transparent header they start on white.

#### Alignment

To center the trail or set it to the right, use **Text Align** (per device) in the **Text** section of the **Advanced** tab.

The **Advanced** tab also holds the settings most elements share, such as **Margin**, **Padding** and **Show When**, covered in [Element Settings](../builder/element-settings.md). **Visible On** is in the **Content** tab's **Responsive** section.

### What the trail holds

Kalium builds the trail from the page being viewed:

* **Home**, unless you turn it off.
* On a post, the archive its post type is listed on, such as the blog page or the shop, then its category and the category's parents. When a post has several categories, Kalium uses the primary category set in Yoast SEO or Rank Math, or else the deepest one.
* On a child page, its parent pages.
* On a category, tag or other term archive, the post type's archive and the term's parents.
* The current page, unless you turn it off.
* On page 2 and later of an archive, the page number.

On the front page, the trail is the home page alone.

The store uses the same trail. A product, product category or product tag always includes the shop page. A product's trail goes through its category, and shows its brand only when it has no category.

#### Structured data

Each page that shows a breadcrumb also gets `BreadcrumbList` structured data for search engines, once per page. It always lists the whole trail, even when **Home** or **Current Page** is off.

### Breadcrumb NavXT

You don't need a plugin for breadcrumbs. If [Breadcrumb NavXT](https://wordpress.org/plugins/breadcrumb-navxt/) is active, it builds the trail's links instead, and the **Breadcrumb** element still shows them with its own markup and style.

With Breadcrumb NavXT active:

* The plugin decides which links the trail holds.
* **Home Label** doesn't apply. The home link takes the plugin's title for it.
* The separator is the element's **Separator**. The plugin supplies the link titles alone, without its own separator or the text its templates add around them.
* **Home** and **Current Page** still work.

### For developers

* `kalium_breadcrumb( $args )` prints the trail from any template. Its arguments are `home_label`, `show_home`, `show_current`, `separator`, `class`, `structured_data` and `echo`. It's pluggable, so a child theme's own `kalium_breadcrumb()` replaces the trail of every **Breadcrumb** element too.
* The `kalium_breadcrumb_items` filter edits the finished trail, whoever built it.
* The `kalium_breadcrumb_providers` filter adds or removes the sources tried before Kalium builds the trail itself. Breadcrumb NavXT is registered as `navxt`.
