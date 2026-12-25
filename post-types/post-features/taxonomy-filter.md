---
description: >-
  Add a Taxonomy Filter to an archive so visitors narrow the posts by category,
  tag or another taxonomy without loading a page.
---

# Taxonomy Filter

The **Taxonomy Filter** lists the terms of a taxonomy, such as your categories, as links beside the posts. A click narrows the posts to that term in place.

<figure><img src="../../.gitbook/assets/taxonomy-filter-archive.png" alt="A blog category archive with a Taxonomy Filter of categories above the posts, Magazine active and post counts shown"><figcaption><p>Taxonomy Filter on a blog archive</p></figcaption></figure>

It's an element of the archive layouts: the blog's [Archive Page](../blog/archive-page.md), and a custom post type's when the post type has a taxonomy with archive pages. The blog filters by **Categories** or **Tags**, a custom post type by its own taxonomies. The **Filter**, **Side Title** and **Full Width** archive templates come with one. To filter a list of posts on a page, use the [Taxonomy Filter Block](../../other/page-builders/taxonomy-filter-block.md).

### Add a Taxonomy Filter

1. Go to **Appearance** -> **Customize** -> **Blog** -> **Archive Page**.
2. In the dock, click the **+** at the top of the column that holds the **Posts Loop**.
3. Click **Taxonomy Filter**, in the **Archive** group. It's added at the end of the column, and its settings open.
4. Choose its **Taxonomy**.
5. Drag the filter above the **Posts Loop**.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/taxonomy-filter-settings.png" alt="The Taxonomy Filter's Content tab in the dock, with Taxonomy set to Categories, Direction, Show All, Show All Text, Label and Child Terms"><figcaption><p>Taxonomy Filter, Content tab</p></figcaption></figure>

In the Customizer preview a click on a filter link loads the page. On your site, the posts change in place.

A filter goes in any column or group of the layout, and a layout can hold several, such as one for categories and one for tags.

### Options

In the **Content** section:

* **Taxonomy**: the taxonomy whose terms the filter lists.
* **Direction**: **Horizontal** or **Vertical**.
* **Show All**: adds an **All** link first, which clears the filter. On by default. Off, clicking the current term again clears it.
* **Show All Text**: empty, it reads *All*.
* **Label**: text before the terms.
* **Child Terms** (shown for a taxonomy with levels, such as **Categories**): a term with children opens their list, with a link back to the level above. On by default. Off, only the top-level terms are listed.
* **Post Count**: the number of posts beside each term. Off by default. A parent's count includes its children's posts, and the counts don't change as other filters narrow the posts.
* **Count Style** (shown while **Post Count** is on): **Inline** or **Raised**.

In the **Behavior** section:

* **Other Filters** (shown when the post type has more than one taxonomy to filter by): **Keep** (the default) keeps the term picked in the layout's other filters, so the posts match both. **Reset** clears the other filters on a click. Each filter has its own setting.
* **Link Format**: what the address bar shows as the filter narrows the posts. **Absolute Link** (the default) is the address of the filtered page, **Hash** keeps the page's address and adds the terms after a `#`, and **None** leaves it unchanged.

### Styles

On the **Style** tab, in the **Links** section:

* **Display**: **Plain**, **Animated** (the default) or **Buttons**.
* **Link**: the color for **Normal**, **Hover** and **Active**.
* **Text** (per device): the links' typography.
* **Gap** (per device): the space between terms.
* **Alignment** (per device): **Start** (the default), **Center** or **End**.

In the **Items** section, for each term's box:

* **Padding** and **Radius** (per device).
* **Normal**, **Hover** and **Active** tabs, each with a **Border**, and with **Background** and **Text** colors when **Display** is **Buttons**.

{% hint style="warning" %}
Screenshot needed: a blog archive on the site with a horizontal Taxonomy Filter of categories, captured three times with Display on Plain, Animated and Buttons, one term active in each. Show: the three filters stacked, each labelled with its Display, cropped to the filter and the top of the first row of posts. Caption: "Display: Plain, Animated and Buttons".
{% endhint %}

### How filtering works

* A click rearranges the posts without loading a page. The **Archive Title**, **Archive Description**, breadcrumb and pagination follow the term picked.
* Every combination of terms has an address of its own, so a filtered archive can be shared and bookmarked, and the browser's Back and Forward step through the terms picked.
* **Load More** and **Infinite Scroll** keep to the terms picked.
* Terms without posts are left out, and the filter prints nothing on author and date archives.
* The **All** link needs a page that lists every post. A blog with no posts page (a static front page with **Posts page** left empty in **Settings** -> **Reading**) and a custom post type with no archive of its own have none, so there the filter shows no **All** link and **Child Terms** doesn't open lists.

### For developers

The element prints through `kalium_taxonomy_filter()`, a pluggable function you can call from a template or override in a child theme. Its arguments match the element's options, such as `taxonomy`, `count` and `other_filters`.

The `kalium_taxonomy_filter_terms_args` filter changes the query for the filter's terms, such as their order or number:

```php
add_filter( 'kalium_taxonomy_filter_terms_args', function ( $terms_args, $args ) {
	$terms_args['orderby'] = 'count';
	$terms_args['order']   = 'DESC';

	return $terms_args;
}, 10, 2 );
```
