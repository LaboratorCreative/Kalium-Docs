---
description: >-
  Lay out every blog post in the builder: the Single Page templates, the post
  elements and their options, and views for posts that need their own layout.
---

# Single Page

**Single Page** lays out each blog post in the builder. This page covers its fifteen templates, the elements a post layout offers, the options that matter most on each, and how to give some posts a layout of their own with views.

***

### Open the Single Page layout

1. Go to **Appearance** -> **Customize** -> **Blog**.
2. Click **Single Page**.
3. Change the layout in the dock that opens at the bottom of the screen.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see your latest post. The layout is called **Single Layout**, and the view every post uses until you add another is **Default Single Page**.

<figure><img src="../../.gitbook/assets/single-page-overview.png" alt="Blog -> Single Page open in the Customizer, with the Single Layout card in the sidebar, the dock at the bottom and the latest post in the preview"><figcaption><p>Appearance -> Customize -> Blog -> Single Page</p></figcaption></figure>

For how the dock, rows, columns and devices work, see [How the Builder Works](../../builder/README.md).

{% hint style="info" %}
**Single Page** lays out more than blog posts. Attachment pages, and the posts of any post type Kalium doesn't manage, also use it. A custom post type you manage in **Kalium** -> **Settings** -> **Custom Post Types** gets a **Single Page** of its own, with the same templates and elements. See [Custom Post Types](../custom-post-types/README.md).
{% endhint %}

***

### Templates

**Single Page** offers fifteen templates. **Standard** is the default.

| Template | What it holds |
| --- | --- |
| **Standard** | The title as Heading 1, a row of date, author and categories, then the featured image. Below: the content, the post's tags, **Share Buttons**, **Author Info** and **Post Navigation**, then **Related Posts**, then the comments and the comment form. |
| **Boxed** | Everything 750px wide: the featured image over the title, and a date and category line with icons. **Related Posts** shows 2 posts. |
| **Wide** | The featured image at 16:9 in a 990px group, over 750px groups of title, meta and content. Share Buttons show as labels and Author Info sits on a filled background. Galleries change slides every 5 seconds. |
| **Full Width** | The featured image runs edge to edge, at 16:7 on desktops, 16:9 on tablets and 4:3 on phones. The meta adds the author's avatar. **Related Posts** shows 4 posts on a filled group. |
| **No Image** | Everything 750px wide, starting with the categories, title, date, author and comment count. The featured image shows only for a gallery, video or audio post. No Author Info and no Related Posts. |
| **Sidebar** | **Standard** with the content beside a **Widget Area**. |
| **Boxed + Sidebar**, **Wide + Sidebar**, **Full Width + Sidebar**, **No Image + Sidebar** | Each base template with its text beside a **Widget Area**. A wide or edge-to-edge image stays above the sidebar. |
| **Split Header** | The category, title, a 30-word excerpt, and the author and date on the left, with the featured image at 4:3 on the right, below them on phones. The content and the comments are 750px wide. |
| **Hero** | The category, title, author and date centered on a filled band across the page, with the featured image at 16:9 rising into it. A post without a featured image shows the band alone. The content and the comments are 750px wide. |
| **Details Sidebar** | The title, then the featured image, content, **Author Info** and **Post Navigation** beside a bordered box with the author, date, categories, tags and **Share Buttons**. The box stays in view while the page scrolls, and goes above the image on phones. |
| **Showcase** | The category, title and a 30-word excerpt, then a line with the author and date on one side and **Share Buttons** on the other. The featured image runs edge to edge, at 21:9 on desktops, 16:9 on tablets and 4:3 on phones. **Post Navigation** shows each post's image, and **Related Posts** shows the **Venice** card on a filled group. No Author Info. |
| **Documentation** | A **Widget Area** on the left, a quarter of the row wide, beside the **Breadcrumb**, title, last modified date, content and **Post Navigation**. On phones the widgets go below. No featured image, Related Posts or comments. |

To apply a template:

1. Open **Blog** -> **Single Page**.
2. Click **Templates**.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/single-page-templates.png" alt="The dock's Templates tab for Blog -> Single Page, with the Templates tab marked 1 and the Standard tile marked 2 among the fifteen tiles"><figcaption><p>Blog -> Single Page -> Templates</p></figcaption></figure>

Applying a template replaces the whole layout. See [Templates](../../builder/README.md#templates).

#### The sidebar templates

In the sidebar templates and in **Documentation**, the **Widget Area** element is left on **Default**. On a blog post, **Default** shows the **Single Post** widget area. Add widgets to it in **Appearance** -> **Widgets**. The sidebar takes the style you set in [Sidebars](../../general/sidebars/README.md). Its width and the space beside it are the row's columns and **Horizontal Gap**.

***

### Elements

A single layout offers the Core elements, such as **Group**, **Heading**, **Text**, **Image**, **Button**, **Breadcrumb** and **Widget Area**, and the post elements below. The add list groups them under **Core** and **Post**. The Core elements are described on [Elements](../../builder/elements.md).

The post elements show the post the page belongs to:

| Element | What it shows |
| --- | --- |
| **Post Image** | The featured image, or a gallery, video, audio or quote post's media |
| **Post Title** | The title |
| **Post Content** | The post's content |
| **Post Excerpt** | The excerpt |
| **Post Date** | The published or last modified date |
| **Post Author** | The author's name, and optionally the avatar |
| **Post Taxonomy** | The post's terms in one taxonomy, such as its categories or tags |
| **Post Custom Field** | The value of one custom field |
| **Comment Count** | The number of comments, linked to them |
| **Post Type** | The name of the post's type |
| **Share Buttons** | Links that share the post on social networks |
| **Author Info** | The author's avatar, name, role and biography |
| **Post Navigation** | Links to the previous and next post |
| **Related Posts** | Posts that share the post's terms, each in a post card |
| **Post Comments** | The comments |
| **Comment Form** | The form to leave a comment |
| **Like Button** | The like button and its count, only on post types with **Post Likes** on |

The settings every element shares, such as **Margin**, **Padding**, **Border**, **Visible On**, **Show When** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

{% hint style="info" %}
Blog posts have no **Like Button**. It's offered only for post types with **Post Likes** switched on in **Kalium** -> **Settings** -> **Custom Post Types**. See [Post Likes](../custom-post-types/post-likes.md).
{% endhint %}

***

### Element options

#### Post Image

* **Image Size**: any registered size, or **Custom**. A single layout starts at **Large**.
* **Aspect Ratio**, per device, with **Custom Ratio** for your own, for example `16/9`.
* **Link**: **Post**, **Lightbox** or **None**. A single layout starts at **None**.
* **Post Format Content**: on in a single layout. A gallery, video, audio or quote post shows its media or quote in place of the featured image. See [Creating a Blog Post](creating-a-blog-post.md#blog-post-formats).
* **Gallery Auto Play**: seconds each slide of a gallery post shows, 0 to 100. At 0 the slides don't change on their own. Shown while **Post Format Content** is on.

When the image shows a post's video, audio or quote, that media is left out of **Post Content** below it, so it doesn't show twice.

The image has three parts, **Placeholder**, **Hover Layer** and **Post Format Icon**, which start hidden. They matter most in cards. See [Post Card](post-card.md).

#### Post Title

* **Tag**: **Heading 1** to **Heading 6**, or **Paragraph**. A single layout starts at **Heading 1**.
* **Link to Post**: off in a single layout.
* **Apply Link Style**: shown while **Link to Post** is on. The title's link takes your site's link style, from **Styling** -> **Links**. Off by default.
* **Color**, in the **Style** tab: **Normal** and **Hover**.

#### Post Date, Post Author, Post Taxonomy and Comment Count

* **Post Date**: **Type** (**Published** or **Last Modified**), **Date Format** and **Icon**.
* **Post Author**: **Text Before**, **Link to Author**, **Avatar** and **Avatar Size** (16 to 128px, 24 by default).
* **Post Taxonomy**: **Taxonomy**, **Separator**, **Max. Terms** (empty shows all), **Link to Archive** and **Icon**. **Taxonomy** offers **Categories (any post type)**, **Tags (any post type)** and every public taxonomy.
* **Comment Count**: **Link to Comments**, **Show When Empty** and **Icon**.

Each also has a **Color** in the **Style** tab.

#### Post Custom Field

* **Field Name**: the field's name, as ACF or the editor's **Custom Fields** panel shows it.
* **Text Before** and **Text After**.
* **Icon**.

#### Post Excerpt

* **Max. Words**: shortens an excerpt WordPress makes from the content. An excerpt you wrote shows whole.

#### Share Buttons

* **Title**: *Share:* by default.
* **Style**: **Labels** or **Icons**. **Icons** is the default.
* **Networks**: Facebook, Twitter X, Bluesky, Threads, LinkedIn, Tumblr, Pinterest, Email, VKontakte, WhatsApp, Telegram and Print. Facebook, Twitter X, Pinterest and Email are on by default.

#### Author Info

* **Avatar** and **Biography**: both on by default.
* **Color**, in the **Style** tab, for the name and links: **Normal** and **Hover**.
* A background, padding, border, radius and shadow, from the element's **Style** and **Advanced** tabs.

The name links to the author's website, or to their archive when they have none.

#### Post Navigation

<figure><img src="../../.gitbook/assets/single-page-post-navigation.png" alt="Post Navigation's settings in the dock on the Content tab, with the Layout section open showing Type, and the Title, Subtitle, Arrows and Image sections"><figcaption><p>Post Navigation, Content tab</p></figcaption></figure>

**Layout**

* **Type**: **Type 1**, **Type 2** or **Type 3**. Type 3 shows arrows only.
* **Alignment**: **Left**, **Center** or **Right**. Type 3 only.
* **Label Visible On** (Types 1 and 2): the devices that show the labels. Desktop and tablet by default.

**Title** (Types 1 and 2)

* **Title**: **Post Title**, **Previous / Next** or **None**. **Previous / Next** adds **Previous Title** and **Next Title**.

**Subtitle** (Types 1 and 2)

* **Subtitle**: on by default. **Subtitle Content** is **Custom Labels**, with **Previous Label** and **Next Label** (*Older Post* and *Newer Post* when empty), or **Taxonomy**, with **Subtitle Taxonomy**. **Subtitle Position** is **Above** or **Below**. **Subtitle on Hover** (Type 1) holds the subtitle back until the visitor hovers.

**Arrows**

* **Arrows** (Type 1): adds arrows. Types 2 and 3 always have them.
* **Arrow Type**: **Type 1** or **Type 2**.

**Image** (Types 1 and 2)

* **Image**, with **Image Alignment** (**Outside** or **Inside**), **Image Size**, **Aspect Ratio** and **Image Visible On**.

**Archive Link** (Types 1 and 3)

* **Back to Archive**: adds a link to the archive. **Archive URL** sets where it points, the post type's archive when empty. **Taxonomy as Archive Link** links to the archive of the post's first term in **Archive Taxonomy** instead.

**Navigation**

* **Loop**: on by default. After the last post comes the first.
* **Same Category**: links only posts that share a term of the **Navigation Taxonomy**.
* **Reverse Order**: the newer post on the left, the older on the right.

The **Style** tab sets **Title & Arrows** and **Subtitle** colors, each **Normal** and **Hover**.

#### Related Posts

* **Title**: *Related posts* by default.
* **Relate By**: **Category**, **Tag** or **Any**. **Category** is the default. **Any** relates any post.
* **Posts to Show**: 1 to 12, 3 by default.
* **Card Template**: **Same as Archive**, one of the sixteen built-in card templates, or a card template you saved. **Porto** is the default. **Same as Archive** shows each post in the card of the blog's **Default Archive**.
* **Columns**, per device: 3, 2 and 1 by default.
* **Gap**: the space between the cards.
* **View**: **Grid** (the default) or **Carousel**, one row of cards that visitors swipe or step through, with **Columns** of them in view. Its options are the ones of the shop's **Related Products**. See [Show products in a carousel](../woocommerce/product-page.md#show-products-in-a-carousel).

The element shows nothing when a post has no related posts. See [Post Card](post-card.md) for the card templates.

#### Post Comments and Comment Form

**Post Comments** shows the comments and **Comment Form** the form, so you can place them apart or leave one out. Neither has options of its own. Both follow the post's **Discussion** settings.

{% hint style="info" %}
On attachment pages, **Share Buttons**, **Author Info**, **Post Comments** and **Comment Form** show nothing. A password-protected post shows Kalium's password form instead of the layout.
{% endhint %}

***

### Template Parts in the layout

A section or snippet placed at a **Single Page** location prints around the layout's elements:

* **Featured Image Before** and **Featured Image After**, around **Post Image**.
* **Title Before**, before **Post Title**.
* **Content Before** and **Content After**, around **Post Content**.

**Main Content Before** and **Main Content After** print around the whole layout. If the layout doesn't hold an element, its locations don't print. See [Placement](../../template-parts/settings/placement.md).

***

### Single views

A single view is another layout for some of your posts, shown where its Display Conditions match. Use one to give a category, a post format or a few posts a layout of their own. A single view's conditions are checked only on single posts.

1. Open **Blog** -> **Single Page**.
2. Click **Duplicate** in the section's title bar, or **Add Single View** once you have two views.
3. Enter a **Title** and create the view.
4. Under **Display Conditions**, click **Add Condition**.
5. Choose the rule, for example **Current Post** -> **Term**, **Has**, then the category.
6. Change the view's layout.
7. Click **Publish**.

Other useful rules are **Current Post** -> **Format**, for example to give video posts their own layout, and **Singular Content** -> **Single Post**, to pick posts by name.

The last view that is switched on and whose conditions match wins. Posts no view matches show **Default Single Page**. Adding, duplicating and reordering views save at once, without **Publish**. Everything about views is on [Views](../../builder/views.md).

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### Related pages

* [Archive Page](archive-page.md): the posts page and the blog's archives.
* [Post Card](post-card.md): the card each post shows in, in lists and in **Related Posts**.
* [Creating a Blog Post](creating-a-blog-post.md): post formats and the settings of each post.
* [Pages](../pages.md): the layout of your pages, built the same way.
