---
description: >-
  Lay out your pages in the builder with Page Layout, give some pages a layout
  of their own with views, and set a page's width, header and footer from the
  Kalium sidebar.
---

# Pages

**Pages** lays out every page of your site in the builder. This page covers Page Layout and its four templates, the elements it offers, page views, and the settings in each page's Kalium sidebar that change its layout.

***

### Open Page Layout

1. Go to **Appearance** -> **Customize** -> **Pages**.
2. Change **Page Layout** in the dock that opens at the bottom of the screen.
3. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see your latest page. The view every page uses until you add another is **Default Page**.

<figure><img src="../.gitbook/assets/pages-overview.png" alt="Customize -> Pages open, with the Page Layout card in the sidebar, the dock at the bottom and a page in the preview"><figcaption><p>Appearance -> Customize -> Pages</p></figcaption></figure>

How the dock, rows, columns and devices work is covered on [How the Builder Works](../builder/README.md).

#### Which pages use it

Page Layout lays out every page, the front page included when it's a static page, except:

* **The posts page** you set in **Settings** -> **Reading**. It uses the blog's [Archive Page](blog/archive-page.md).
* **The WooCommerce Shop page**, which uses the **Product Catalog**, and the **Cart**, **Checkout** and **My Account** pages while their **Layout Builder** switch is on. With the switch off, those pages use Page Layout. See [WooCommerce](woocommerce/README.md).
* **A page with another page template**, such as **Portfolio Page** or a template a plugin adds. It keeps that template.

***

### Templates

| Template | What it holds |
| --- | --- |
| **Standard** | The page's content alone. This is the default. |
| **Title** | The page title as Heading 1, then the content. |
| **Hero** | A band in the Border color, with the **Breadcrumb** and the title centered in it, then the content. |
| **Hero Image** | The featured image edge to edge at 21:9, then the **Breadcrumb** and the title centered, then the content. |

To apply a template:

1. Open **Pages**.
2. Click **Templates**.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

<figure><img src="../.gitbook/assets/pages-templates.png" alt="The dock's Templates tab for Pages, with the Templates tab marked 1 and the Standard tile marked 2, next to Title, Hero and Hero Image"><figcaption><p>Pages -> Templates</p></figcaption></figure>

In every template, the content sits in a **Full Width** group. The content's blocks keep the site's width, while full-width blocks, and the full-width rows of a page built with Elementor or WPBakery, run the full width of the window.

On **Hero Image**, a page without a featured image shows no image group. The breadcrumb, title and content still show.

***

### Elements

Page Layout offers the same elements as a blog post's layout: the Core elements, such as **Heading**, **Text**, **Image**, **Button**, **Breadcrumb** and **Widget Area**, and the post elements, such as **Post Title**, **Post Image**, **Post Content**, **Post Comments** and **Comment Form**. Each element and its options are on [Single Page](blog/single-page.md#elements).

A few work differently on a page:

* **Widget Area** left on **Default** shows nothing, since pages have no widget area of their own. Pick a widget area in its settings.
* **Post Image**'s **Post Format Icon** shows nothing, since pages have no post formats.
* **Post Comments** and **Comment Form** follow the page's **Discussion** setting.

{% content-ref url="../builder/elements.md" %}
[elements.md](../builder/elements.md)
{% endcontent-ref %}

#### Template Parts on pages

**Main Content Before** and **Main Content After** print around Page Layout. The **Single Page** locations, such as **Title Before** and **Content Before**, print around the layout's **Post Title** and **Post Content** elements. See [Placement](../template-parts/settings/placement.md).

***

### Page views

A page view is another layout for some of your pages, shown where its Display Conditions match. Use one to give the front page, or a group of pages, a layout of their own.

1. Open **Pages**.
2. Click **Duplicate** in the section's title bar, or **Add Page View** once you have two views.
3. Enter a **Title** and create the view.
4. Under **Display Conditions**, click **Add Condition**.
5. Choose the rule, for example **General Page** -> **Front Page**, or **Singular Content** -> **Single Page** and the pages to match.
6. Change the view's layout.
7. Click **Publish**.

The last view that is switched on and whose conditions match wins. Pages no view matches show **Default Page**. Adding, duplicating and reordering views save at once, without **Publish**.

{% content-ref url="../builder/views.md" %}
[views.md](../builder/views.md)
{% endcontent-ref %}

***

### Page settings in the Kalium sidebar

Each page has a **Kalium** sidebar in the block editor. To open it, click the Kalium icon in the editor's top bar, or choose it from the editor's options menu (⋮). These panels change how the page is laid out:

<figure><img src="../.gitbook/assets/pages-kalium-sidebar.png" alt="The Kalium sidebar on a page, with Custom Container Width on in the Layout panel, and the Header and Footer panels"><figcaption><p>Kalium sidebar -> Layout</p></figcaption></figure>

#### Layout

* **Custom Container Width**: sets a container width for this page alone.
* **Container Width**: **Full Width**, **L**, **M**, **S** or **Custom**. **L** is the default.
* **Max Container Width**: the width in pixels, from 600 to 2600. Shown for **Custom**.
* **Custom Block Spacing**: sets the space between blocks for this page alone.
* **Block Spacing**: **No Spacing**, **XX Small** to **XX Large**, or **Custom**. **Medium** is the default.
* **Custom Spacing**: per device. Shown for **Custom**.

The page's container width replaces the site's on that page. Rows and groups at **Default** Container Width, and the content's blocks, follow it. A row or group set to its own width, such as **Edge to Edge** or **M**, keeps that width.

#### Header

* **Header**: **Inherit**, **Show** or **Hide**. **Hide** removes the header from the page and hides the other settings.
* **Transparent Header**: **Inherit**, **On** or **Off**. **On** adds **Spacing**, the space above the content in pixels, in place of the header's own.
* **Sticky Header**: **Inherit**, **On** or **Off**.
* **Custom Logo** and **Logo Width**, and **Sticky Logo** and **Sticky Logo Width**: a logo for this page alone.

See [In Page Options](../general/header/in-page-options.md).

#### Footer

* **Footer**: **Inherit**, **Show** or **Hide**. **Show** shows the Global Footer on this page even while it's switched off. A custom footer whose conditions match still takes its place.

#### Custom CSS

* **Custom CSS**: CSS for this page alone, without style tags.

{% content-ref url="../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../other/kalium-sidebar.md)
{% endcontent-ref %}

{% hint style="info" %}
The Shop page's **Layout**, **Footer** and **Custom CSS** settings also apply to the shop's category and tag pages.
{% endhint %}
