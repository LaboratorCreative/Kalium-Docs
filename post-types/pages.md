---
description: >-
  Lay out your pages with Page Layout: pick one of four templates, add a title
  or a hero above the content, and change the width, header or footer of one
  page.
---

# Pages

**Page Layout** decides what surrounds the content of every page: nothing, a title, or a hero band with a breadcrumb. You build it once in **Appearance** -> **Customize** -> **Pages**, and each page's own content goes inside it.

<figure><img src="../.gitbook/assets/pages-overview.png" alt="Customize -> Pages open, with the Page Layout card in the sidebar, the dock at the bottom and a page in the preview"><figcaption><p>Appearance -> Customize -> Pages</p></figcaption></figure>

The layout opens in the dock at the bottom of the screen. Click **Show Page in Preview** (the eye icon in the section's title bar) to see your latest page. If the dock is new to you, read [The Builder](../builder/README.md) first.

### Which pages use it

Every page, the front page included when it's a static page, except:

* The posts page you set in **Settings** -> **Reading**. It uses the blog's [Archive Page](blog/archive-page.md).
* The WooCommerce Shop page, which uses the Product Catalog, and the Cart, Checkout and My Account pages while their **Layout Builder** switch is on. See [WooCommerce](woocommerce/README.md).
* A page with another page template, such as **Portfolio Page** or one a plugin adds. It keeps that template.

### Templates

Click **Templates** in the dock and pick one. A template replaces the whole layout. See [Building a Layout](../builder/building-a-layout.md).

<figure><img src="../.gitbook/assets/pages-templates.png" alt="The dock's Templates tab for Pages, with the Templates tab marked 1 and the Standard tile marked 2, next to Title, Hero and Hero Image"><figcaption><p>Pages -> Templates</p></figcaption></figure>

| Template | What it holds |
| --- | --- |
| **Standard** | The page's content alone. The default. |
| **Title** | The page title as Heading 1, then the content. |
| **Hero** | A band in the Border color, with the **Breadcrumb** and the title centered in it, then the content. |
| **Hero Image** | The featured image edge to edge at 21:9, then the **Breadcrumb** and the title centered, then the content. A page without a featured image shows no image. |

In every template the content sits in a **Full Width** group. The content's blocks keep the site's width, while full-width blocks, and the full-width rows of a page built with Elementor or WPBakery, run the width of the window.

### Elements

Page Layout offers the elements of a blog post's layout: the Core elements, such as **Heading**, **Text**, **Image**, **Breadcrumb** and **Widget Area**, and the post elements, such as **Post Title**, **Post Image**, **Post Content**, **Post Comments** and **Comment Form**. Their options are on [Single Page](blog/single-page.md) and [Post Card](blog/post-card.md). Two work differently on a page:

* **Widget Area** left on **Default** shows nothing, since pages have no widget area of their own. Pick one in its settings.
* **Post Image**'s **Post Format Icon** shows nothing, since pages have no post formats.

### A different layout for some pages

Add a view to give the front page (**General Page** -> **Front Page**), or a set of pages (**Singular Content** -> **Single Page**), a layout of their own. Every other page keeps **Default Page**. See [Views](../builder/views.md).

### Settings for one page

Each page has a **Kalium** sidebar in the block editor, opened with the Kalium icon in the editor's top bar. It changes that page alone:

<figure><img src="../.gitbook/assets/pages-kalium-sidebar.png" alt="The Kalium sidebar on a page, with Custom Container Width on in the Layout panel, and the Header and Footer panels"><figcaption><p>Kalium sidebar -> Layout</p></figcaption></figure>

* **Layout**: **Custom Container Width** and **Custom Block Spacing**. The page's width replaces the site's. Rows and groups on **Default** container width follow it, and a row set to its own width keeps it.
* **Header**: **Inherit**, **Show** or **Hide**, a transparent or sticky header, and a logo for this page. **Show** shows the global header on this page even when it's switched off for the site.
* **Footer**: **Inherit**, **Show** or **Hide**. **Show** works the same way for the global footer.
* **Custom CSS**: CSS for this page alone.

Every setting of these panels is on [Kalium Sidebar](../other/kalium-sidebar.md), and the header's on [Header Settings for One Page](../general/header/in-page-options.md).
