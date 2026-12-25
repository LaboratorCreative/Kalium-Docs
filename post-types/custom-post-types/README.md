---
description: >-
  Lay out the archive, post card and single pages of a post type that a plugin
  or your own code registers, the same way you lay out the blog.
---

# Custom Post Types

When a plugin such as ACF or CPT UI, or your own code, registers a post type, Kalium gives it a section of its own in the Customizer, next to **Pages** and **Blog**. Its archive, post card and single page are built there with the blog's templates and elements.

<figure><img src="../../.gitbook/assets/custom-post-types-content-group.png" alt="The Customizer's Content group listing Pages, Blog, Books, Portfolio, Case Studies and Search Page"><figcaption><p>Appearance -> Customize -> Content</p></figcaption></figure>

### Lay out a post type

The post type needs nothing from you first: it's laid out with the default templates as soon as it's registered. To give it an archive page, turn on its archive in the plugin that registers it, or attach a taxonomy to it.

1. Go to **Appearance** -> **Customize**.
2. In the **Content** group, click the section with the post type's name, for example **Books**.
3. Click **Archive Page**, then **Templates** in the dock, and pick a template.
4. Under **Books Loop**, click **Post Card** and pick a card template.
5. Go back to the post type's section and click **Single Page**. Pick a template there too.
6. Click **Publish**.

**Show Page in Preview** (the eye icon in a section's title bar) shows the page you're laying out: the post type's archive, or its latest post.

If the post type has no section, check its switches in [Custom Post Types Settings](settings.md).

### What works as on the blog, and what differs

The three pages are the blog's, so their templates, elements and options are described there: [Archive Page](../blog/archive-page.md), [Post Card](../blog/post-card.md) and [Single Page](../blog/single-page.md). Views work the same way too: see [Views](../../builder/views.md). A custom post type differs in these ways:

* It starts from other templates: **Grid** for the archive, **Lisbon** for the card and **Standard** for the single page.
* **Archive Page** shows only for a post type that has an archive or a public taxonomy. Without either, the section opens straight into **Single Layout**.
* The archive layout also covers the archive of each term in the post type's taxonomies. A taxonomy two post types share uses the layout of the one registered first.
* The **Taxonomy Filter**, and the filter in the **Filter**, **Side Title** and **Full Width** templates, show only when the post type has a taxonomy to filter by.
* The Query has no **Ignore Sticky Posts**, since WordPress puts sticky posts first only on the blog.
* A **Widget Area** left on **Default** shows nothing until you turn on **Archive Widget Area** or **Single Widget Area** for the post type in [Custom Post Types Settings](settings.md). The new areas, such as **Books Archive** and **Single Book**, then take widgets in **Appearance** -> **Widgets**.
* **Related Posts** starts on the **Porto** card, as on the blog. **Same as Archive** shows this post type's own card. The saved templates in its **Card Template** list are the blog card's.

Likes, a featured video or slider, and the taxonomy filter are covered in [Features for Any Post Type](../post-features/README.md). In the block editor, a post of a custom post type gets the **Layout** panel of the [Kalium Sidebar](../../other/kalium-sidebar.md) when its post type supports custom fields and the REST API.

### Things to know

* Layouts follow the post type's name. If the plugin renames the post type, Kalium treats it as a new one and its layouts start again from the default templates.
* A template of the post type's own wins. If your child theme has `single-{post-type}.php`, `archive-{post-type}.php` or `taxonomy-{taxonomy}.php`, or the plugin prints the post type's pages through its own template, that template shows in place of the layout.
* Switch a post type off in the settings and its pages use the blog's layouts. Its own layouts stay stored and come back when you switch it on again.

Which post types are listed, and every switch a post type has:

{% content-ref url="settings.md" %}
[settings.md](settings.md)
{% endcontent-ref %}
