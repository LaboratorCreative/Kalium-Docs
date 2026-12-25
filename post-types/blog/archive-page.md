---
description: >-
  Lay out the pages that list your posts: pick a template, then set the Posts
  Loop's columns, which posts it lists, pagination and the empty message.
---

# Archive Page

The Archive Page is the layout of every page that lists your posts. You build it in **Appearance** -> **Customize** -> **Blog** -> **Archive Page**, and nothing goes live until you click **Publish**, so try things.

<figure><img src="../../.gitbook/assets/archive-page-overview.png" alt="The Customizer at Blog -> Archive Page, with the Archive Layout card in the sidebar and the builder docked under the preview"><figcaption><p>Appearance -> Customize -> Blog -> Archive Page</p></figcaption></figure>

The section holds **Archive Layout**, which opens in the dock under the preview, and under the **Posts Loop** heading the link to the [Post Card](post-card.md), the design of each post in the list. Click **Show Page in Preview** (the eye icon in the section's title bar) to see the blog's archive. If the dock is new to you, read [The Builder](../../builder/README.md) first.

Custom post type archives and the search page are built from the same templates and elements. [Custom Post Types](../custom-post-types/README.md) and [Search Page](../search-page.md) list what differs there.

### Which pages it lays out

* The posts page you set in **Settings** -> **Reading**, or the front page when it shows your latest posts.
* Category, tag, author and date archives.
* Any other archive of posts, such as a post format's or a plugin taxonomy's.
* The archives of a custom post type that Kalium doesn't manage.

To give some of these a layout of their own, for example one category, add a view. A view has its own layout and its own Post Card. See [Views](../../builder/views.md).

### Templates

Click **Templates** in the dock and pick one. A template replaces the whole layout and leaves the Post Card alone. See [Building a Layout](../../builder/building-a-layout.md).

<figure><img src="../../.gitbook/assets/archive-page-templates.png" alt="The Templates tab of Blog -> Archive Page, with the Templates tab marked 1 and the Standard tile marked 2 among the nine tiles"><figcaption><p>Blog -> Archive Page -> Templates</p></figcaption></figure>

| Template | Layout |
| --- | --- |
| **Standard** | The posts in one column. The blog's default. |
| **Sidebar** | The posts in one column, three quarters of the row wide, with a **Widget Area** on the right. On mobile, the widgets go below the posts. |
| **Grid** | The posts in three columns on desktop, two on tablet and one on mobile. |
| **Filter** | A **Taxonomy Filter** as pill buttons above the posts, in the same three columns. **Pagination** is **Load More**. |
| **Masonry** | The title and description centered, and the posts in the same three columns with **Masonry Layout** on. **Pagination** is **Load More**. |
| **Hero** | The **Breadcrumb**, title and description centered on a filled band across the page. The posts in the same three columns. |
| **Split Header** | The title on the left and the description on the right, above a line. The posts in two columns, one on mobile. |
| **Side Title** | The title, the description and a vertical **Taxonomy Filter** with post counts in a column on the left, a third of the row wide, which stays in view on desktop while the page scrolls. The posts in one column beside it, below it on tablet and mobile. |
| **Full Width** | The page at full width: the title with a **Taxonomy Filter** on its right, then the posts in four columns on desktop, two on tablet and one on mobile. **Pagination** is **Load More**. No description. |

* The **Widget Area** in **Sidebar** is left on **Default**, which on the blog is the **Blog Archive** widget area. Add widgets to it in **Appearance** -> **Widgets**. To put the sidebar on the left, drag its column before the posts' column.
* The **Taxonomy Filter** in **Filter**, **Side Title** and **Full Width** lists your categories. Change its **Taxonomy** to list tags. See [Taxonomy Filter](../post-features/taxonomy-filter.md).

### Elements

An archive layout offers the Core elements, such as **Heading**, **Text**, **Group** and **Widget Area** (see [Elements](../../builder/elements.md)), and four of its own: **Archive Title**, **Archive Description**, **Posts Loop** and [Taxonomy Filter](../post-features/taxonomy-filter.md). The title, the description and the Posts Loop each go in a layout once. The settings every element shares, such as **Margin** and **Visible On**, are on [Element Settings](../../builder/element-settings.md).

#### Archive Title

The title of the page being shown:

* On the posts page, the page's own title. When the front page shows your latest posts, *Blog*.
* On a category, tag, author or date archive, a label and a name, such as *Category / News*. A subcategory shows its parent categories too.
* On a custom post type's archive, the post type's name. On one of its terms, the term's name.

Options: **Tag** (**Heading 1** to **Heading 6** or **Paragraph**, **Heading 1** by default) and, on the **Style** tab, **Color**.

#### Archive Description

On the posts page, the content of that page, including content built with Elementor or WPBakery. On other archives, the description WordPress has for it, such as a category's. It prints nothing when there's no description. Its one option is **Color** (**Style** tab).

#### Posts Loop

The posts of the page, each in the Post Card.

* **Columns** (per device): 1 to 6. A new Posts Loop has 3 on desktop, 2 on tablet and 1 on mobile.
* **Gap** (per device): the space between the cards, 24px when empty.
* **Masonry Layout**: cards of different heights fit together without gaps between rows. It needs more than one column.
* **Layout Mode** (shown while **Masonry Layout** is on): **Masonry** (the default) or **Fit Rows**, which keeps the cards in rows.

The Posts Loop always holds three parts, which you can't remove or reorder: **Query**, **Pagination** and **No Posts**. Click one in the dock to open its settings.

<figure><img src="../../.gitbook/assets/archive-page-posts-loop.png" alt="The Posts Loop in the dock, showing its Query, Pagination and No Posts parts"><figcaption><p>Posts Loop</p></figcaption></figure>

#### Query

How many posts each page lists, and in what order. It applies to every page the layout lays out.

* **Posts Per Page**: empty follows **Settings** -> **Reading**. Enter **-1** to show every post on one page.
* **Offset**: the number of posts skipped from the start of the list.
* **Ignore Sticky Posts** (the blog only): WordPress shows sticky posts first on the posts page. Turn this on to list them in their own place.
* **Order By**: **Default**, **Date**, **Last Modified**, **Title**, **Menu Order**, **Comment Count**, **Author** or **Random**. **Default** keeps WordPress's own order.
* **Order** (hidden for **Default** and **Random**): **Descending** (the default) or **Ascending**.

#### Pagination

Shows when the posts take more than one page. To show none, click **Hide** in its settings.

* **Type**: **Numbers** (the default) or **Load More**, a button that adds the next posts below the ones already shown.
* **Display Type** (for **Numbers**): **Numbers**, **Numbers + Previous/Next** (the default) or **Previous/Next**.
* **Alignment**: **Left**, **Center** (the default), **Right** or **Space Between**, which makes a **Load More** button full width.
* **Infinite Scroll** (for **Load More**): the next posts load as the page scrolls, without a click.
* **Loading Effect** (for **Load More**): **Spinner** (the default) or **Pulsate**.

On the **Style** tab, **Numbers** has **Color** and **Background**, each with **Normal**, **Hover** and **Active**, and a **Gap**. **Load More Button** has **Color** and **Background**, each with **Normal** and **Hover**.

#### No Posts

The message shown when the page has no posts, such as a category with nothing in it yet. To show nothing, click **Hide** in its settings.

* **Message**: empty, it reads *There are no posts to show*.
* **Tag**: **Heading 2** to **Heading 6** or **Paragraph**, **Heading 3** by default.
* **Color** (**Style** tab).

Next, design how each post looks in the list:

{% content-ref url="post-card.md" %}
[post-card.md](post-card.md)
{% endcontent-ref %}
