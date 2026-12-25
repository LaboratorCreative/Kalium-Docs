---
description: Decide where the list of your projects lives, at its own address or on a page you build.
---

# Creating a Portfolio Page

Your projects need a page that lists them. One exists as soon as the portfolio is on, at `yoursite.com/portfolio`, and you can build your own in three more ways.

| Way | Use it when |
| --- | --- |
| [The portfolio archive](#the-portfolio-archive) | The ready-made list is enough |
| [The Portfolio Page template](#the-portfolio-page-template) | One page should list a selection of projects, or lay them out in a pattern of your own |
| [The Portfolio Items block](#the-portfolio-items-block) | The projects sit among other content, or the page lists another post type |
| [An Elementor widget or a WPBakery element](#elementor-and-wpbakery) | You build the page in one of those builders |

Every listing takes its look from the Customizer's [Portfolio Page](portfolio-page.md) settings, and each way lets you change some of it for that one page.

### The portfolio archive

WordPress makes this page for the Portfolio post type. There's nothing to set up.

Its address comes from **Settings** -> **Permalinks**, where a **Portfolio** section holds:

* **Portfolio base**: The first part of the archive's address and of every project's (`yoursite.com/portfolio/project-name`).
* **Portfolio Categories** and **Portfolio Tags**: The first part of category and tag addresses. Empty, they are `portfolio-category` and `portfolio-tag`.

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Permalinks.jpg" alt=""><figcaption></figcaption></figure>

Empty **Portfolio base** to drop the prefix from project addresses. The archive goes with it, so list your projects on a page built in one of the ways below.

### The Portfolio Page template

1. Create a page.
2. In the page's settings, set **Template** to **Portfolio Page**.
3. Click **Publish**.

<figure><img src="../../.gitbook/assets/creating-a-portfolio-page-template.png" alt="The block editor on a page titled Our Projects, with steps marked: 1 Template set to Portfolio Page in the Page panel, 2 the Portfolio Settings tab of Parameters and Options"><figcaption><p>Template -> Portfolio Page</p></figcaption></figure>

The page now lists your projects the way the Customizer sets them. To change that for this page, open **Parameters and Options** -> **Portfolio Settings**, below the editor. Anything left on **Use from Theme Options** keeps the Customizer's value.

#### General Details

<figure><img src="../../.gitbook/assets/creating-a-portfolio-page-portfolio-settings.png" alt="Parameters and Options -> Portfolio Settings on the General Details tab, with Show Title & Description, Custom Query, Masonry Style Portfolio and Default Filter Category"><figcaption><p>Parameters and Options -> Portfolio Settings -> General Details</p></figcaption></figure>

* **Show Title & Description**: Shows the [portfolio heading](portfolio-page.md#title-and-description). Turn it off when the page has a heading of its own.
* **Custom Query**: Adds a **Custom Query** tab, where you choose which projects the page lists.
* **Masonry Style Portfolio**: Adds a **Masonry Items** tab, where you give the cards sizes of your own.
* **Default Filter Category**: The category selected when the page loads.
* **Hide "All" filter link from portfolio** (shown once a default category is chosen): Removes **All** from the filters.

#### Grid Settings

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Page Template Options 2.jpg" alt=""><figcaption></figcaption></figure>

* **Columns Count**: 1 to 6 projects per row on desktop.
* **Reveal Effect**: The animation of the cards as they scroll into view. See [Reveal Effect](portfolio-page.md#reveal-effect).
* **Full-width Container**: **Yes** stretches the listing across the window. See [Full Width Container](portfolio-page.md#full-width-container).
* **Title and Filter Container** (shown while **Full-width Container** is **Yes**): **Yes** keeps the heading and the filters at the normal width. **No (Full-width)** stretches them too.

#### Layout Type

**Layout Type** picks the card layout for this page: **Thumbnails with Visible Titles** (the Customizer's **Type 1**) or **Thumbnails with Titles Inside** (**Type 2**).

<div><figure><img src="../../.gitbook/assets/Creating a Portfolio - Page Template Layout Type 1.jpg" alt=""><figcaption><p>Layout Type 1</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Creating a Portfolio - Page Template Layout Type 2.jpg" alt=""><figcaption><p>Layout Type 2</p></figcaption></figure></div>

Each choice shows its own settings: **Dynamic Image Height**, **Thumbnail Hover Effect** and **Custom Hover Background Color** for both, plus **Grid Spacing**, **Thumbnail Hover Text Position** and **Thumbnail Hover Style** for **Thumbnails with Titles Inside**.

#### Custom Query

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Page Template - Custom Query.jpg" alt=""><figcaption></figcaption></figure>

* **Portfolio Items**: The projects to list, picked one by one.
* **Select From Category** and **Select From Tags**: Lists every project in those categories or tags. Choose either and the **Portfolio Items** list is ignored.
* **Order By**: **List order** (the default, the order of **Portfolio Items**), **Default**, **Date**, **Random**, **Menu Order**, **Title**, **Post name (post slug)** or **Relevance**.
* **Order**: **Default**, **Ascending (ASC)** or **Descending (DESC)**.
* **Items per Page**: Leave it empty to use the Customizer's number.

#### Masonry Items

A pattern of card sizes on a grid 12 columns wide.

1. Click **Add Row**, then **Add Item** for each card in that row.
2. Give each card a **Box Size**, from **25% - small** to **100% - large**. The percentage is the card's width, and small, medium and large its height. The widths in a row should add up to 100%.
3. Optional: choose a project in **Item (Optional)**.

Leave every **Item (Optional)** empty and the pattern repeats over your projects in their usual order. Choose projects and the page lists those projects only, in the order of the list.

A masonry page always uses the **Type 2** card, with the title over the image.

{% hint style="warning" %}
Screenshot needed: edit a page with the Portfolio Page template, turn on Masonry Style Portfolio and build two rows on the Masonry Items tab (for example 50% + 25% + 25%, then 33% + 65%). Show: the Masonry Items tab with both rows and their Box Size fields, and beside it the same page on the site. Caption: "Masonry Items and the grid they make".
{% endhint %}

### The Portfolio Items block

1. Edit a page in the block editor.
2. Add the **Portfolio Items** block, from the **Kalium** category.
3. Set it up in the block's sidebar. Anything left on **Inherit from Theme Options** keeps the Customizer's value.

| Panel | What it holds |
| --- | --- |
| **Layout** | **Item Layout Type** (details below the thumbnail or over it), **Layout Mode** (**Masonry** or **Fit Rows**), **Reveal Effect**, **Columns** per device and **Columns Gap (px)** |
| **Heading** | **Show Heading**, **Title**, **Description** and **Heading Layout** |
| **Filters** | **Show Filters**, then for each taxonomy a switch to offer it as a filter and the term selected when the page loads |
| **Query** | **Post Type**, the categories and tags to list, **Include Posts**, **Exclude Posts**, **Authors**, **Posts Per Page** or **Show All Posts**, **Order By** and **Sort Order** |
| **Pagination** | **Pagination Type**: **No Pagination** (the default), **Load More** (with **Auto Reveal**, **Button Text** and **Reached End Text**) or **Static Link** (a button with **Button Text** and **Button Link**) |
| **Featured Image** | The image size and aspect ratio of the cards |
| **Custom Masonry** | **Custom Masonry Pattern**, then **Masonry Items**, a list of box sizes that repeats over the projects |

The block starts with 3 columns and no pagination, whatever the Customizer says. It's offered while **Portfolio Extension** is on.

{% hint style="warning" %}
Screenshot needed: edit a page in the block editor, add a Portfolio Items block and select it. Show: the block's preview in the canvas and the block sidebar with the seven panels listed, Layout open. Caption: "The Portfolio Items block and its panels".
{% endhint %}

### Elementor and WPBakery

In Elementor, add the **Portfolio Items** widget from the **Kalium** category. Its **Content** tab holds the heading, the filters, the query and the pagination, and its **Layout** tab the layout, the custom masonry and the featured image. See [Elementor](../../other/page-builders/elementor.md).

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Elementor Widget.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Elementor - Portfolio Items - Content.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Creating a Portfolio - Elementor - Portfolio Items - Layout.jpg" alt=""><figcaption></figcaption></figure>

In WPBakery, click **Add element** and choose **Portfolio** on the **Laborator** tab. Its settings are on the **General**, **Layout** and **Pagination** tabs. For a masonry grid built by hand, use **Masonry Portfolio** with a **Portfolio Item** inside it for each card. See [WPBakery](../../other/page-builders/wpbakery.md).

<figure><img src="../../.gitbook/assets/creating-a-portfolio-page-wpbakery-portfolio-dialog.png" alt="The WPBakery Portfolio element dialog on its General tab, with Title tag, Title, Description, Category Filter and Default filter category, over the page editor"><figcaption><p>Portfolio element -> General</p></figcaption></figure>

<div><figure><img src="../../.gitbook/assets/Creating a Portfolio - WPBakery - Settings 2.jpg" alt="" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Creating a Portfolio - WPBakery - Settings 3.jpg" alt="" width="375"><figcaption></figcaption></figure></div>

### Make your page the portfolio's home

Links to the portfolio go to the built-in archive until you choose your page as its home.

1. Go to **Kalium** -> **Settings** -> **Portfolio**.
2. Under **Portfolio Post Type**, choose your page in **Default Archive Page**.

From then on:

* **Back to Archive** on a project, and every other link to the portfolio, goes to your page.
* The built-in archive at `yoursite.com/portfolio` is switched off.
* Category and tag links open under your page's address.

The page has to list the projects itself, through the template, the block or a builder element. **Default Archive Page** only points to it.

{% hint style="warning" %}
Screenshot needed: go to Kalium -> Settings -> Portfolio with Portfolio Extension on. Show: the Portfolio Post Type group with Preselected Item Type and Default Archive Page, the latter opened on the list of pages. Crop out the rest of the screen. Caption: "Default Archive Page".
{% endhint %}

### A listing for another post type

The **Portfolio Page** template lists the first post type in **Portfolio Post Types** only, which is Portfolio unless you changed the list. A post type you added, such as Case Studies, is listed at its own archive address when it has one. To build its listing yourself:

1. Add a **Portfolio Items** block or Elementor widget to a page.
2. In the block's **Query** panel (or the widget's query), set **Post Type** to the post type.
3. Under **Kalium** -> **Settings** -> **Portfolio**, choose that page as the post type's **Default Archive Page**.

See [Portfolio Post Types](portfolio-post-types.md) for adding the post type.

With the page in place, set how its cards, filters and pagination look:

{% content-ref url="portfolio-page.md" %}
[portfolio-page.md](portfolio-page.md)
{% endcontent-ref %}
