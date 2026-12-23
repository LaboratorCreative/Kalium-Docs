---
description: >-
  Lay out the archive, post card and single pages of a post type that a plugin
  or your own code registers, with views and widget areas of its own.
---

# Custom Post Types

When a plugin such as ACF, CPT UI or JetEngine, or your own code, registers a post type, Kalium gives it a section of its own in the Customizer. This page covers laying out its archive, its post card and its single pages, and its views and widget areas.

Which post types Kalium lists, and the switches each one gets, are covered in [Custom Post Types](../../getting-started/theme-settings/custom-post-types.md) under Theme Settings.

<figure><img src="../../.gitbook/assets/custom-post-types-content-group.png" alt="The Customizer's Content group listing Pages, Blog, Books, Portfolio, Case Studies and Search Page"><figcaption><p>Appearance -> Customize -> Content</p></figcaption></figure>

***

### Lay out a new post type

{% stepper %}
{% step %}
### Register the post type

1. Register the post type in your plugin or code.
2. To give it an archive page, turn on its archive in the plugin, or attach a taxonomy to it.
{% endstep %}

{% step %}
### Check the Kalium settings

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Check that **Custom Post Types Extension** and the post type's **Manage** switch, for example **Manage Projects**, are on. Both are on by default.
{% endstep %}

{% step %}
### Lay out the archive

1. Go to **Appearance** -> **Customize**.
2. In the **Content** group, click the post type's section. It carries the post type's name, for example **Books**.
3. Click **Archive Page**.
4. Click **Templates** and pick a template, such as **Grid**, **Standard** or **Sidebar**.
5. Change the layout in the builder.
{% endstep %}

{% step %}
### Design the post card

1. Under **Books Loop**, click **Post Card**.
2. Pick a card template and change its elements.
{% endstep %}

{% step %}
### Lay out the single page

1. Go back to the post type's section and click **Single Page**.
2. Pick a template and change the layout.
3. Click **Publish**.
{% endstep %}
{% endstepper %}

The builder itself is covered in [How the Builder Works](../../builder/README.md), and the card in [Post Card](../blog/post-card.md).

A post type gets its layouts as soon as it qualifies, so its pages already use the default templates before you open its section. **Show Page in Preview**, the eye icon in a section's title bar, shows the page it lays out: for **Archive Page**, the post type's archive, or the archive of its first term that has posts, and for **Single Page**, its latest post.

***

### What each post type gets

The post type's section sits in the **Content** group, after **Pages** and **Blog**. It holds:

| Page | What it lays out | Templates | Starts from |
| --- | --- | --- | --- |
| **Archive Page** | The post type's archive and the archives of its taxonomies, in **Archive Layout** | **Standard**, **Sidebar**, **Grid**, **Filter**, **Masonry**, **Hero**, **Split Header**, **Side Title**, **Full Width** | **Grid** |
| **Post Card** | Each post on the archive, inside **Archive Page** | **Oslo**, **Lisbon**, **Porto**, **Athens**, **Dublin**, **Amsterdam**, **Warsaw**, **Budapest**, **Milan**, **Barcelona**, **Florence**, **Venice**, **Monaco**, **Munich**, **Zagreb**, **Riga** | **Lisbon** |
| **Single Page** | Each post, in **Single Layout** | **Standard**, **Boxed**, **Wide**, **Full Width** and **No Image**, each also with a sidebar: **Sidebar**, **Boxed + Sidebar** and so on. Then **Split Header**, **Hero**, **Details Sidebar**, **Showcase** and **Documentation** | **Standard** |

**Archive Page** shows only for a post type that has an archive or a public taxonomy. A post type with neither has a single page alone, and its section opens straight into **Single Layout**.

The templates are the blog's, so [Archive Page](../blog/archive-page.md#templates), [Post Card](../blog/post-card.md#the-templates) and [Single Page](../blog/single-page.md#templates) describe them. **Filter**, **Side Title** and **Full Width** show their **Taxonomy Filter** only for a post type with a taxonomy to filter by. **Related Posts** on a single page show each post in the card of **Default Archive**.

#### The elements

* **Archive Layout** offers **Archive Title**, **Archive Description** and **Posts Loop**, with its **Query**, **Pagination** and **No Posts**. It also offers **Taxonomy Filter** when the post type has a taxonomy of its own to filter by.
* **Single Layout** offers the post elements, such as **Post Image**, **Post Title**, **Post Content**, **Post Navigation** and **Related Posts**.
* The **Post Card** offers the post elements a card can hold, such as **Post Image**, **Post Title**, **Post Excerpt** and **Read More**, with **Row**, **Column**, **Group**, **Text** and **Overlay**.
* **Archive Layout** and **Single Layout** offer the Core elements, such as **Group**, **Heading**, **Text** and **Widget Area**.
* While **Post Likes** is on for the post type, its **Single Layout** and **Post Card** also offer the **Like Button**. See [Post Likes](post-likes.md).
* While **Featured Video** or **Featured Slider** is on for the post type, the **Post Image** of its **Single Layout** and **Post Card** holds a **Featured Video** or **Featured Slider** part, shown by default. See [Featured Video](featured-video.md) and [Featured Slider](featured-slider.md).

Every element is listed in [Elements](../../builder/elements.md). The archive elements work as on the blog's [Archive Page](../blog/archive-page.md), and the filter is covered in [Taxonomy Filter](../blog/taxonomy-filter.md).

#### How many posts a page shows

The **Query** inside the **Posts Loop** sets **Posts Per Page**, **Offset**, **Order By** and **Order** for the archive. Leave **Posts Per Page** empty to follow **Settings** -> **Reading**, or enter -1 to show every post. **Ignore Sticky Posts** is the blog's alone, since WordPress puts sticky posts first only on the posts page.

***

### Which pages the layouts cover

* **Archive Page:** the post type's own archive, such as `/books/`, and the archive of each term in its taxonomies. A taxonomy that two post types share shows the archive of the post type registered first.
* **Single Page:** every post of the post type.

{% hint style="info" %}
**A template of its own wins.** If your child theme has `single-{post-type}.php`, `archive-{post-type}.php` or `taxonomy-{taxonomy}.php`, or the plugin that registers the post type prints its pages through a template of its own, that template is used instead of the layout.
{% endhint %}

***

### Give a post type a widget area

The **Sidebar** templates and **Documentation** hold a **Widget Area** element set to **Default**, which shows the post type's own widget area. That area exists only once you switch it on.

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, turn on **Archive Widget Area**, **Single Widget Area** or both.
3. Go to **Appearance** -> **Widgets**.
4. Add widgets to the new area, for example **Books Archive** or **Single Book**.
5. Go to **Appearance** -> **Customize** and open the post type's **Archive Page** or **Single Page**.
6. Pick a **Sidebar** template, or add a **Widget Area** element to a column.
7. Click **Publish**.

While the area is switched off, a **Widget Area** left on **Default** shows nothing. You can also pick any other widget area in the element's **Widget Area** setting.

***

### Views

Like the blog's pages, each page of a post type can have more than one view: **Default Archive** and **Add Archive View** on **Archive Page**, **Default Single Page** and **Add Single View** on **Single Page**. A view has its own layout, its own card on an archive, and Display Conditions that decide where it shows. For example, give one category of the post type an archive layout of its own.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### When a post type is switched off

Turn off a post type's **Manage** switch, or **Custom Post Types Extension** for all of them, and:

* The post type's section leaves the Customizer.
* Its archive and single pages use the blog's **Archive Page** and **Single Page**, including the blog's **Posts Per Page**.
* Its layouts, views and widget area settings stay stored, and come back when you switch it on again.

{% hint style="warning" %}
**Layouts follow the post type's name.** If the plugin renames the post type, or you move the posts to a post type with another name, Kalium treats it as a new post type. Its layouts start again from the default templates.
{% endhint %}

***

### Per-post settings

In the block editor, the Kalium sidebar gives a custom post type's posts the **Layout** panel, and only when the post type supports custom fields and is shown in the REST API. Most post type plugins offer both as options, and turning on **Featured Video** or **Featured Slider** adds custom fields. Those two add their own panels before **Layout**. The **Header**, **Footer** and **Custom CSS** panels are for posts, pages, products and portfolio items. See [Kalium Sidebar](../../other/kalium-sidebar.md).

***

### For developers

* **Leave a post type out:** add its name to the `kalium_ignored_custom_post_types` filter. It's then never listed or laid out. A `*` stands for any run of letters, digits, hyphens or underscores, as in `my_plugin_*`.
* **Change the list:** the `kalium_supported_post_types` filter receives the final list of post types Kalium lays out.
* **Register it yourself:** call `kalium()->post_type_manager->register( 'book', [ 'label' => 'Library' ] )` on `init` before priority 999. The post type then keeps your arguments and has no row in **Kalium** -> **Settings** -> **Custom Post Types**.
