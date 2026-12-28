---
description: >-
  Kalium works with the WordPress block editor, Elementor and WPBakery, and
  adds its own elements to each.
---

# Page Builders

The content of a page is built with the WordPress block editor, Elementor or WPBakery, and Kalium adds its own elements to each. A site can mix them, one builder per page.

* [The WordPress Block Editor](block-editor.md) is part of WordPress, with nothing to install. Start here if you're not sure. Kalium adds thirteen blocks.
* [Elementor](elementor.md) is a visual editor with a live preview. Install it from **Plugins** -> **Add New Plugin**. Kalium adds three widgets.
* [WPBakery](wpbakery.md) comes with Kalium and is licensed through it. Install **WPB Page Builder** from **Kalium** -> **Plugins**. Kalium adds 26 elements.

If you imported a starter site, keep the builder it was built with. Moving a page to another builder means building it again.

### What each builder gets

| | Block editor | Elementor | WPBakery |
| --- | --- | --- | --- |
| A grid of posts | **Posts List** block | **Blog Posts** widget | **Blog Posts** element |
| A grid of portfolio items | **Portfolio Items** block | **Portfolio Items** widget | **Portfolio** element |
| A Section template part | **Content Section** block | **Content Section** widget | **Content Section** element |
| A social icons group | **Social Icons** block | `[kalium_social_icons]` | **Social Networks** element |
| A map with pins | **Map** block | None from Kalium | **Map** element, Google Maps only |
| The wishlist, the compare table | **Wishlist** block, `[kalium_compare]` | `[kalium_wishlist]`, `[kalium_compare]` | `[kalium_wishlist]`, `[kalium_compare]` |
| More | **Taxonomy Filter**, **Before/After**, **Carousel**, **Product Card** | Kalium's lightbox on image widgets | 22 more elements |

The portfolio elements are offered while **Portfolio Extension** is on, and the section elements while **Template Parts Extension** is on, both in **Kalium** -> **Settings**. The tags in the table are [Shortcodes](../shortcodes.md), which work in any builder's text element.

Settings that belong to one page, such as its header or container width, are in the block editor's [Kalium Sidebar](../kalium-sidebar.md).
