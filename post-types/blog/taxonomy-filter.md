---
description: >-
  Add a Taxonomy Filter to an archive layout so visitors can narrow the posts
  by category or tag without loading a page.
---

# Taxonomy Filter

The **Taxonomy Filter** lists the terms of a taxonomy, such as your categories, as links above the posts. A click narrows the posts to that term in place. This page covers adding one, where it can go, its options and styles, and how it works with Load More.

<figure><img src="../../.gitbook/assets/taxonomy-filter-archive.png" alt="A blog category archive with a Taxonomy Filter of categories above the posts, Magazine active and post counts shown"><figcaption><p>Taxonomy Filter on a blog archive</p></figcaption></figure>

***

### Add a Taxonomy Filter

1. Go to **Appearance** -> **Customize** -> **Blog** -> **Archive Page**.
2. In the dock, click the **+** at the top of the column that holds the **Posts Loop**.
3. Click **Taxonomy Filter**, in the **Archive** group. It's added at the end of the column, and its settings open.
4. Choose its **Taxonomy**.
5. Drag the filter above the **Posts Loop**.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/taxonomy-filter-settings.png" alt="The Taxonomy Filter's Content tab in the dock, with Taxonomy set to Categories, Direction, Show All, Show All Text, Label and Child Terms"><figcaption><p>Taxonomy Filter, Content tab</p></figcaption></figure>

{% hint style="info" %}
In the Customizer preview, a click on a filter link loads the page. On your site, the posts change in place.
{% endhint %}

***

### Where it can go

* **In archive layouts.** The blog's **Archive Page**, and a custom post type's **Archive Page** when the post type has a taxonomy to filter by. Single layouts, cards, the **Search Page**, the header and the footer don't offer it.
* **In a column or group.** Any row's column, or a group, beside or above the posts. It can't go inside the **Posts Loop**.
* **More than once.** A layout can hold several, for example one for categories and one for tags. See [Several filters](#several-filters).

#### Taxonomies it can filter by

* **The blog:** **Categories** and **Tags**. **Categories** by default.
* **A custom post type:** its own taxonomies that have archive pages. See [Custom Post Types](../custom-post-types/README.md).

#### Where it shows

A filter shows only on the pages it can narrow:

* **On the blog**, the posts page and the category and tag archives.
* **On a custom post type**, its archive and the archives of its taxonomies' terms.

It prints nothing on author and date archives, and nothing when none of the taxonomy's terms has posts. Terms without posts are left out.

If your site has no posts page, for example a static front page with **Posts page** left empty in **Settings** -> **Reading**, the blog has no page for "all posts". The filter then shows no **All** link, and **Child Terms** doesn't open lists.

***

### How filtering works

* **In place.** A click rearranges the posts without loading a page. The **Archive Title**, **Archive Description**, breadcrumb and pagination follow the term picked.
* **At once.** The posts already on the page that have the term show right away, and the term's own page then adds the rest. With an **Offset** or a **Random** order in the Posts Loop's **Query**, the posts wait for the term's page instead.
* **Linkable.** Every combination of terms is a page with its own address, so a filtered archive can be shared and bookmarked. **Back** and **Forward** in the browser step through the terms picked.
* **With Load More.** **Load More** and **Infinite Scroll** keep to the terms picked: the next posts are added at the end, and a sticky post never shows twice. See [Pagination](archive-page.md#pagination).

***

### Options

#### Content section

* **Taxonomy**: the taxonomy whose terms the filter lists.
* **Direction**: **Horizontal** or **Vertical**.
* **Show All**: adds an **All** link first, which clears the filter. On by default. With it off, clicking the current term again clears it, or with **Child Terms** goes one level up.
* **Show All Text**: the text of that link. Empty, it reads *All*.
* **Label**: text before the terms.
* **Child Terms**: a term with children opens their list, with a link back to the level above. On by default, and shown only for a taxonomy with levels, such as **Categories**. With it off, only the top-level terms are listed.
* **Post Count**: shows the number of posts beside each term. Off by default.
* **Count Style**, while **Post Count** is on: **Inline** or **Raised**.

A term's count is its own number of posts. A parent's count includes its children's posts, and **All** shows every post. The counts don't change as other filters narrow the posts.

#### Behavior section

* **Other Filters**: **Keep** (the default) or **Reset**. It shows when the post type has more than one taxonomy to filter by. See [Several filters](#several-filters).
* **Link Format**: how the address bar changes as the filter narrows the posts in place.
  * **Absolute Link**, the default: the address of the filtered page.
  * **Hash**: the page's address stays, with the terms picked added after a `#`.
  * **None**: the address doesn't change.

***

### Several filters

With a Taxonomy Filter for categories and another for tags, **Other Filters** decides how they combine:

* **Keep**: a click on this filter keeps the term picked in the other filter, so the posts match both.
* **Reset**: a click on this filter clears the other filter.

Each filter has its own **Other Filters**, so a tag filter can keep the category picked while the category filter resets the tag.

***

### Styles

The Taxonomy Filter is styled the way the header's **Menu** is.

On the **Style** tab, in the **Links** section:

* **Display**: **Plain**, **Animated** (the default) or **Buttons**.
* **Link**: the color in the **Normal**, **Hover** and **Active** states.
* **Text** (per device): the links' typography.
* **Gap** (per device): the space between terms.
* **Alignment** (per device): **Start** (the default), **Center** or **End**.

In the **Items** section, for each term's box:

* **Padding** (per device) and **Radius** (per device).
* **Normal**, **Hover** and **Active** tabs, each with a **Border**. With **Display** set to **Buttons**, each also has **Background** and **Text** colors.

The settings every element shares, such as **Margin**, **Visible On** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

***

### For developers

The element prints through `kalium_taxonomy_filter()`, a pluggable function you can call from a template or override in a child theme. Its arguments match the element's options, for example `taxonomy`, `count` and `other_filters`.

The `kalium_taxonomy_filter_terms_args` filter changes the query for the filter's terms, for example their order or number:

```php
add_filter( 'kalium_taxonomy_filter_terms_args', function ( $terms_args, $args ) {
	$terms_args['orderby'] = 'count';
	$terms_args['order']   = 'DESC';

	return $terms_args;
}, 10, 2 );
```
