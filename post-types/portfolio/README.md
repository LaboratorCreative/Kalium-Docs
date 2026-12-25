---
description: Show your projects in a filterable grid, each on a page in one of seven layouts.
---

# Portfolio

Kalium lists your projects in a grid visitors can filter, and gives each project a page in one of seven layouts. You style the listings and the project pages in the Customizer, under **Appearance** -> **Customize** -> **Portfolio**, and each project keeps its own settings in the editor.

<figure><img src="../../.gitbook/assets/portfolio-customizer-section.png" alt="The Customizer open on Content -> Portfolio, with the portfolio listing in the preview"><figcaption><p>Appearance -> Customize -> Content -> Portfolio</p></figcaption></figure>

### Turn on the portfolio

The portfolio is off on a fresh install.

1. Go to **Kalium** -> **Settings**.
2. Click the **Portfolio** tab.
3. Turn on **Portfolio Extension**.

The change saves on its own. A **Portfolio** menu appears in the WordPress sidebar, and a **Portfolio** section in the Customizer.

<figure><img src="../../.gitbook/assets/portfolio-settings-extension.png" alt="Kalium -> Settings with steps marked: 1 the Settings menu, 2 the Portfolio tab, 3 the Portfolio Extension toggle turned on"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

A project's settings are Advanced Custom Fields fields, so the portfolio also needs the **ACF Pro** plugin. Install it from **Kalium** -> **Plugins** (see [Bundled Plugins](../../getting-started/installation/bundled-plugins.md)).

{% hint style="warning" %}
Turn the portfolio on before you import projects with **Tools** -> **Import** -> **WordPress**. The importer skips portfolio items while the extension is off.
{% endhint %}

### Build it in this order

1. [Creating a Portfolio Item](creating-a-portfolio-item/README.md): add your first project, pick its layout from the seven [Item Types](creating-a-portfolio-item/item-types.md) and fill its [Project Gallery](creating-a-portfolio-item/project-gallery.md).
2. [Creating a Portfolio Page](creating-a-portfolio-page.md): decide where the list of projects lives, at its own address or on a page you build.
3. [Portfolio Page](portfolio-page.md): set the cards, the grid, the filters and the pagination of your listings.
4. [Project Page](project-page.md): set the links between projects, the share links and the gallery captions.
5. [Portfolio Post Types](portfolio-post-types.md): give the same layouts to Case Studies, Services or any other post type, under its own name.

### Shared with the rest of your site

* A project's container width, header, footer and custom CSS are in the **Kalium** sidebar of the editor, as on posts and pages. See [Kalium Sidebar](../../other/kalium-sidebar.md).
* The like button on projects is Kalium's [Post Likes](../post-features/post-likes.md), which other post types can use too.
* The portfolio has filters of its own, set on [Portfolio Page](portfolio-page.md). The [Taxonomy Filter](../post-features/taxonomy-filter.md) element adds the same kind of filter to the builder layouts of other post types.
* [Features for Any Post Type](../post-features/README.md) lists what the blog, the portfolio and custom post types share.

If a project's address returns a 404 error, go to **Settings** -> **Permalinks** and click **Save Changes** once.
