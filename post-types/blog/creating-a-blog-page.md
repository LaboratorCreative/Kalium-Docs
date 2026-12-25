---
description: >-
  Tell WordPress which page lists your posts, or list posts on any other page
  with the Posts List block, or the Blog Posts element of Elementor and WPBakery.
---

# Creating a Blog Page

Your blog page is an ordinary WordPress page that you tell WordPress to fill with your posts. If your home page already shows your latest posts, you have one and can skip to [Creating a Blog Post](creating-a-blog-post.md).

### Create the page

1. In the WordPress admin, go to **Pages** -> **Add New Page**.
2. Enter a title, such as "Blog" or "News".
3. Click **Publish**.

<figure><img src="../../.gitbook/assets/creating-a-blog-page-new-page.png" alt="The block editor with a new page titled Blog, with the title marked 1 and the Publish button marked 2, and the Kalium icon in the top bar"><figcaption><p>Pages -> Add New Page</p></figcaption></figure>

### Set it as the posts page

1. Go to **Settings** -> **Reading**.
2. In **Your homepage displays**, select **A static page (select below)**.
3. In **Posts page**, choose the page you created.
4. Click **Save Changes**.

![Setting Your Blog Page](../../.gitbook/assets/blog-1.jpg)

Open the page on your site: it now lists your posts, newest first.

What the page looks like isn't set in the page itself. Kalium lays it out with the blog's [Archive Page](archive-page.md), where the page's title is the heading and whatever you write in the page shows through the **Archive Description** element. Each post shows in the [Post Card](post-card.md).

### List posts on any other page

To show posts on your home page or a landing page, add **Posts List** or **Blog Posts** to it, whichever your page builder has. Use it on a regular page, since the posts page shows the Archive Page layout in place of its own content.

Each picks which posts show, how many columns they take, and a card: the blog's own, one of the sixteen built-in Post Card templates, or one you saved. The cards look the way their template is built, so to restyle them, edit the [Post Card](post-card.md).

* In the block editor, add the **Posts List** block from the inserter's **Kalium** category. Its **Archive card** is the blog's own, and it can page and be filtered. See [Posts List](../../other/page-builders/posts-list.md).
* In Elementor, drag the **Blog Posts** widget from the **Kalium** group onto the page. Its **Layout** section has **Card Template**, **Columns** (1 by default), **Gap** and **Masonry Mode**, and its **Query** section picks the posts. See [Elementor](../../other/page-builders/elementor.md).
* In WPBakery, click **Add element**, open the **Laborator** tab and click **Blog Posts**. The **General** tab has **Columns** (3 by default), **Gap**, **Card Template** (**Lisbon** by default), **Masonry** and **More Link**, a button after the posts. The **Query** tab picks the posts. See [WPBakery](../../other/page-builders/wpbakery.md).

<figure><img src="../../.gitbook/assets/creating-a-blog-page-elementor-widget.png" alt="The Blog Posts widget in Elementor on the Content tab, with the Layout section open showing Card Template, Columns, Gap and Masonry Mode, and the Query section below"><figcaption><p>Elementor -> Blog Posts -> Content</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/creating-a-blog-page-wpbakery-settings.png" alt="The Blog Posts element's settings in WPBakery on the General tab, showing Columns, Gap, Card Template, Masonry and More Link, with the Query tab beside it"><figcaption><p>Blog Posts element settings</p></figcaption></figure>

Next, write a post so the page has something to list:

{% content-ref url="creating-a-blog-post.md" %}
[creating-a-blog-post.md](creating-a-blog-post.md)
{% endcontent-ref %}
