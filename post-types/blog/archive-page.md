---
description: >-
  Lay out the blog's posts page and archives in the builder: templates,
  elements, the Posts Loop's Query and columns, pagination and views.
---

# Archive Page

The Archive Page is the layout of the pages that list your posts. This page covers its templates, its elements, how the Posts Loop picks and arranges posts, pagination, and giving some archives a layout of their own.

<figure><img src="../../.gitbook/assets/archive-page-overview.png" alt="The Customizer at Blog -> Archive Page, with the Archive Layout card in the sidebar and the builder docked under the preview"><figcaption><p>Appearance -> Customize -> Blog -> Archive Page</p></figcaption></figure>

***

### Open the Archive Page

1. Go to **Appearance** -> **Customize** -> **Blog**.
2. Click **Archive Page**.

The section holds:

* **Archive Layout**, the builder for the page. It opens in the dock under the preview.
* **Posts Loop**, a heading with the **Post Card** link. The card is how each post looks in the list. See [Post Card](post-card.md).
* Once you add a view, the list of views. See [Archive views](#archive-views).

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the blog's archive. Changes reach your site when you click **Publish**. For the dock, rows and columns, see [How the Builder Works](../../builder/README.md).

#### Which pages it lays out

* The posts page you set in **Settings** -> **Reading**, or the front page when it shows your latest posts.
* Category, tag, author and date archives.
* Any other archive of posts, such as a post format's or a plugin taxonomy's.

A custom post type that Kalium doesn't manage also uses the Archive Page. See [Custom Post Types](../custom-post-types/README.md).

***

### Templates

The Archive Page starts from one of nine templates. Each holds the **Archive Title** and the **Posts Loop**, and all but **Full Width** hold the **Archive Description**.

| Template | Layout |
| --- | --- |
| **Standard** | The default. The posts in one column. |
| **Sidebar** | The posts in one column, three quarters of the row wide, and a **Widget Area** beside them on the right. On mobile, the widgets go below the posts. |
| **Grid** | The posts in three columns on desktop, two on tablet and one on mobile. |
| **Filter** | A **Taxonomy Filter** shown as pill buttons above the posts, in the same three columns. **Pagination** is **Load More**. |
| **Masonry** | The title and description centered. The posts in the same three columns, with **Masonry Layout** on. **Pagination** is **Load More**. |
| **Hero** | The **Breadcrumb**, title and description centered on a filled band across the page. The posts in the same three columns. |
| **Split Header** | The title on the left and the description on the right, above a line. The posts in two columns, one on mobile. |
| **Side Title** | The title, the description and a vertical **Taxonomy Filter** with post counts in a column on the left, a third of the row wide. On desktop it stays in view while the page scrolls. The posts in one column beside it, below it on tablet and mobile. |
| **Full Width** | The page at full width: the title with a **Taxonomy Filter** on its right, then the posts in four columns on desktop, two on tablet and one on mobile. **Pagination** is **Load More**. |

The **Widget Area** in **Sidebar** is left on **Default**, so it shows the **Blog Archive** widget area. The sidebar's side is its column's place in the row: to show it on the left, drag its column before the posts' column. See [Move an element](../../builder/README.md#move-an-element).

The **Taxonomy Filter** in **Filter**, **Side Title** and **Full Width** lists your categories. To list tags instead, change its **Taxonomy**. See [Taxonomy Filter](taxonomy-filter.md).

To apply a template:

1. Open **Blog** -> **Archive Page**.
2. Click **Templates**.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

A template replaces the whole layout. It doesn't change the Post Card. See [Templates](../../builder/README.md#templates).

<figure><img src="../../.gitbook/assets/archive-page-templates.png" alt="The Templates tab of Blog -> Archive Page, with the Templates tab marked 1 and the Standard tile marked 2 among the nine tiles"><figcaption><p>Blog -> Archive Page -> Templates</p></figcaption></figure>

***

### Elements

An archive layout offers the Core elements, such as **Heading**, **Text**, **Group** and **Widget Area**, and these **Archive** elements:

| Element | What it shows |
| --- | --- |
| **Archive Title** | The archive's title |
| **Archive Description** | The archive's description |
| **Taxonomy Filter** | Categories or tags as links that narrow the posts |
| **Posts Loop** | The posts, each in the Post Card. It holds the **Query**, **Pagination** and **No Posts** |

The Core elements are described on [Elements](../../builder/elements.md). The settings every element shares, such as **Margin**, **Visible On** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

#### Archive Title

The title of the page being shown:

* **On the posts page**, the page's own title. When the front page shows your latest posts, *Blog*.
* **On a category, tag, author or date archive**, a label and a name, for example *Category / News*. A subcategory shows its parent categories too.

Options:

* **Tag**: **Heading 1** to **Heading 6**, or **Paragraph**. **Heading 1** by default.
* **Color** (**Style** tab).

#### Archive Description

The description of the page being shown:

* **On the posts page**, the content of that page, including content built with Elementor or WPBakery.
* **On other archives**, the description WordPress has for it, such as a category's description.

It has one option, **Color** (**Style** tab). It prints nothing when there's no description.

#### Taxonomy Filter

Links to your categories or tags that narrow the posts without loading a page. A layout can hold more than one, for example one for categories and one for tags.

{% content-ref url="taxonomy-filter.md" %}
[taxonomy-filter.md](taxonomy-filter.md)
{% endcontent-ref %}

#### Posts Loop

The posts of the page, each in the [Post Card](post-card.md). A layout holds one Posts Loop.

In the **Layout** section:

* **Columns** (per device): 1 to 6. A new Posts Loop has 3 on desktop, 2 on tablet and 1 on mobile. **Standard**, **Sidebar** and **Side Title** set 1 on every device.
* **Gap** (per device): the space between the cards. Empty, the theme's grid gap applies.
* **Masonry Layout**: cards of different heights fit together without gaps between rows. It works only where **Columns** is more than 1.
* **Layout Mode**, while **Masonry Layout** is on: **Masonry** (the default) or **Fit Rows**, which keeps the cards in rows.

The Posts Loop always holds three parts, in this order. You can't remove them or add others:

* **Query**, which decides which posts are listed. It prints nothing and can't be hidden.
* **Pagination**, the links to the next pages. Click **Hide** in its settings to show no pagination.
* **No Posts**, the message shown when there are no posts. Click **Hide** in its settings to show nothing.

<figure><img src="../../.gitbook/assets/archive-page-posts-loop.png" alt="The Posts Loop in the dock, showing its Query, Pagination and No Posts parts"><figcaption><p>Posts Loop</p></figcaption></figure>

***

### Choose which posts are listed

The **Query** sets how many posts each page lists and in what order.

1. Open **Blog** -> **Archive Page**.
2. In the dock, open the **Posts Loop**.
3. Click **Query**.
4. Set the options below.
5. Click **Publish**.

In the **Posts** section:

* **Posts Per Page**: empty follows **Settings** -> **Reading**. Enter **-1** to show every post on one page.
* **Offset**: the number of posts skipped from the start of the list. The pages and the page count follow it.
* **Ignore Sticky Posts**: WordPress shows sticky posts first on the posts page. Turn this on to list them in their own place instead.

In the **Order** section:

* **Order By**: **Default**, **Date**, **Last Modified**, **Title**, **Menu Order**, **Comment Count**, **Author** or **Random**. **Default** keeps WordPress's own order.
* **Order**: **Descending** (the default) or **Ascending**. It shows for every choice but **Default** and **Random**.

The Query applies to every page the layout lays out: the posts page and each archive. If you hide the Posts Loop, the Query no longer applies, and WordPress lists the posts its own way.

***

### Pagination

Pagination shows only when the posts take more than one page. To set it, open the **Posts Loop** in the dock and click **Pagination**.

In the **Pagination** section, **Type** is **Numbers** (the default) or **Load More**.

Both types have **Alignment**: **Left**, **Center** (the default), **Right** or **Space Between**. With **Load More**, **Space Between** makes the button full width.

{% tabs %}
{% tab title="Numbers" %}
**Numbers** shows links to the pages:

* **Display Type**: **Numbers**, **Numbers + Previous/Next** (the default) or **Previous/Next**.

On the **Style** tab:

* **Numbers**, for the Numbers type: **Color** and **Background**, each with **Normal**, **Hover** and **Active** states, and **Gap** (per device).
{% endtab %}

{% tab title="Load More" %}
**Load More** shows a button that adds the next posts below the ones already shown. Its options are in the **Load More** section:

* **Infinite Scroll**: the next posts load as the page scrolls, without a click.
* **Loading Effect**: **Spinner** or **Pulsate**, shown while the posts load.

On the **Style** tab:

* **Load More Button**, for the Load More type: **Color** and **Background**, each with **Normal** and **Hover** states.

{% hint style="info" %}
On a page with a Taxonomy Filter, **Load More** and **Infinite Scroll** keep to the terms picked in the filter. See [Taxonomy Filter](taxonomy-filter.md).
{% endhint %}
{% endtab %}
{% endtabs %}

***

### No Posts

The **No Posts** message shows only when the page has no posts, for example a category with nothing in it yet.

* **Message**: the text. Empty, it reads *There are no posts to show*.
* **Tag**: **Heading 2** to **Heading 6**, or **Paragraph**. **Heading 3** by default.
* **Color** (**Style** tab).

***

### The Post Card

Each post in the Posts Loop shows in the Post Card. To change it, click **Post Card** under **Posts Loop** in the Archive Page section.

{% content-ref url="post-card.md" %}
[post-card.md](post-card.md)
{% endcontent-ref %}

***

### Archive views

**Default Archive** lays out every page listed in [Which pages it lays out](#which-pages-it-lays-out). To give some of them a layout of their own, for example one category's archive, add an archive view and set its Display Conditions.

Each archive view has its own **Archive Layout** and its own **Post Card**. Duplicating **Default Archive** copies its layout but not its card: the new view's card starts from the default template, Oslo.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}
