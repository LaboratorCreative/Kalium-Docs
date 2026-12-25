---
description: >-
  Lay out every blog post: pick one of fifteen templates, then set the title,
  image, share buttons, author box, post navigation, related posts and comments.
---

# Single Page

**Single Page** is the layout of every blog post. You build it in **Appearance** -> **Customize** -> **Blog** -> **Single Page**, in the dock at the bottom of the screen.

<figure><img src="../../.gitbook/assets/single-page-overview.png" alt="Blog -> Single Page open in the Customizer, with the Single Layout card in the sidebar, the dock at the bottom and the latest post in the preview"><figcaption><p>Appearance -> Customize -> Blog -> Single Page</p></figcaption></figure>

Click **Show Page in Preview** (the eye icon in the section's title bar) to see your latest post. If the dock is new to you, read [The Builder](../../builder/README.md) first.

The same layout shows attachment pages and the posts of any post type Kalium doesn't manage. A managed custom post type gets a **Single Page** of its own, with the same templates and elements. See [Custom Post Types](../custom-post-types/README.md).

To give some posts another layout, such as one category (**Current Post** -> **Term**) or video posts (**Current Post** -> **Format**), add a view. See [Views](../../builder/views.md).

### Templates

Click **Templates** in the dock and pick one. A template replaces the whole layout. See [Building a Layout](../../builder/building-a-layout.md).

<figure><img src="../../.gitbook/assets/single-page-templates.png" alt="The dock's Templates tab for Blog -> Single Page, with the Templates tab marked 1 and the Standard tile marked 2 among the fifteen tiles"><figcaption><p>Blog -> Single Page -> Templates</p></figcaption></figure>

| Template | What it holds |
| --- | --- |
| **Standard** | The default. The title as Heading 1, a row of date, author and categories, then the featured image. Below: the content, the post's tags, **Share Buttons**, **Author Info** and **Post Navigation**, then **Related Posts**, the comments and the comment form. |
| **Boxed** | Everything 750px wide: the featured image over the title, and a date and category line with icons. **Related Posts** shows 2 posts. |
| **Wide** | The featured image at 16:9 in a 990px group, over 750px groups of title, meta and content. Share Buttons show as labels and Author Info sits on a filled background. Galleries change slides every 5 seconds. |
| **Full Width** | The featured image runs edge to edge, at 16:7 on desktops, 16:9 on tablets and 4:3 on phones. The meta adds the author's avatar. **Related Posts** shows 4 posts on a filled group. |
| **No Image** | Everything 750px wide, starting with the categories, title, date, author and comment count. The featured image shows only for a gallery, video or audio post. No Author Info and no Related Posts. |
| **Sidebar**, **Boxed + Sidebar**, **Wide + Sidebar**, **Full Width + Sidebar**, **No Image + Sidebar** | Each of the five above with its text beside a **Widget Area**. A wide or edge-to-edge image stays above the sidebar. |
| **Split Header** | The category, title, a 30-word excerpt, and the author and date on the left, with the featured image at 4:3 on the right, below them on phones. The content and the comments are 750px wide. |
| **Hero** | The category, title, author and date centered on a filled band across the page, with the featured image at 16:9 rising into it. A post without a featured image shows the band alone. The content and the comments are 750px wide. |
| **Details Sidebar** | The title, then the featured image, content, **Author Info** and **Post Navigation** beside a bordered box with the author, date, categories, tags and **Share Buttons**. The box stays in view while the page scrolls, and goes above the image on phones. |
| **Showcase** | The category, title and a 30-word excerpt, then a line with the author and date on one side and **Share Buttons** on the other. The featured image runs edge to edge, at 21:9 on desktops, 16:9 on tablets and 4:3 on phones. **Post Navigation** shows each post's image, and **Related Posts** shows the **Venice** card on a filled group. No Author Info. |
| **Documentation** | A **Widget Area** on the left, a quarter of the row wide, beside the **Breadcrumb**, title, last modified date, content and **Post Navigation**. On phones the widgets go below. No featured image, Related Posts or comments. |

In the sidebar templates and in **Documentation**, the **Widget Area** is left on **Default**, which on a blog post is the **Single Post** widget area. Add widgets to it in **Appearance** -> **Widgets**. See [Widget Areas](../../general/sidebars/widget-areas.md).

### Elements

A single layout offers the Core elements, such as **Group**, **Heading**, **Text**, **Image**, **Breadcrumb** and **Widget Area** (see [Elements](../../builder/elements.md)), the post elements a card has, and seven of its own: **Post Content**, **Share Buttons**, **Author Info**, **Post Navigation**, **Related Posts**, **Post Comments** and **Comment Form**. A custom post type with [Post Likes](../post-features/post-likes.md) on adds a **Like Button**.

#### The elements a card also has

**Post Image**, **Post Title**, **Post Excerpt**, **Post Date**, **Post Author**, **Post Taxonomy**, **Comment Count**, **Post Custom Field** and **Post Type** have the options described on [Post Card](post-card.md). A single layout starts two of them differently:

* **Post Image** starts at the **Large** size, with **Link** on **None** and **Post Format Content** on. A gallery, video, audio or quote post then shows its media or quote in place of the featured image, and that media is left out of **Post Content** below it, so it doesn't show twice. See [Creating a Blog Post](creating-a-blog-post.md).
* **Post Title** starts as **Heading 1**, with **Link to Post** off.

#### Post Content

The post's content. It has no options of its own.

#### Share Buttons

Links that share the post.

* **Title**: *Share:* by default.
* **Style**: **Icons** (the default) or **Labels**.
* **Networks**: Facebook, Twitter X, Bluesky, Threads, LinkedIn, Tumblr, Pinterest, Email, VKontakte, WhatsApp, Telegram and Print. Facebook, Twitter X, Pinterest and Email are on by default.

{% hint style="warning" %}
Screenshot needed: a single post on the site with Share Buttons, captured twice, with Style on Icons and on Labels. Show: the two rows of share links one above the other, each labelled with its Style, cropped to the buttons and a line of the post's text. Caption: "Share Buttons as Icons and as Labels".
{% endhint %}

#### Author Info

The author's avatar, name, role and biography.

* **Avatar** and **Biography**: both on by default.
* **Color** (**Style** tab), for the name and links: **Normal** and **Hover**.

The name links to the author's website, or to their archive when they have none.

#### Post Navigation

Links to the previous and next post.

<figure><img src="../../.gitbook/assets/single-page-post-navigation.png" alt="Post Navigation's settings in the dock on the Content tab, with the Layout section open showing Type, and the Title, Subtitle, Arrows and Image sections"><figcaption><p>Post Navigation, Content tab</p></figcaption></figure>

**Layout**

* **Type**: **Type 1** (the default), **Type 2** or **Type 3**, which shows arrows only.
* **Alignment** (Type 3): **Left**, **Center** or **Right**.
* **Label Visible On** (Types 1 and 2): the devices that show the labels, desktop and tablet by default.

**Title** (Types 1 and 2)

* **Title**: **Post Title** (the default), **Previous / Next** or **None**. **Previous / Next** adds **Previous Title** and **Next Title**.

**Subtitle** (Types 1 and 2)

* **Subtitle**: on by default.
* **Subtitle Content**: **Custom Labels** (the default), with **Previous Label** and **Next Label** (*Older Post* and *Newer Post* when empty), or **Taxonomy**, with **Subtitle Taxonomy**.
* **Subtitle Position**: **Above** or **Below** (the default).
* **Subtitle on Hover** (Type 1): holds the subtitle back until the visitor hovers.

**Arrows**

* **Arrows** (Type 1): on by default. Types 2 and 3 always have arrows.
* **Arrow Type**: **Type 1** or **Type 2**.

**Image** (Types 1 and 2)

* **Image**, with **Image Alignment** (**Outside** or **Inside**), **Image Size**, **Aspect Ratio** and **Image Visible On**.

**Archive Link** (Types 1 and 3)

* **Back to Archive**: adds a link to the archive.
* **Archive URL**: where it points, the post type's archive when empty.
* **Taxonomy as Archive Link**: links to the archive of the post's first term in **Archive Taxonomy** instead.

**Navigation**

* **Loop**: on by default. After the last post comes the first.
* **Same Category**: links only posts that share a term of the **Navigation Taxonomy**.
* **Reverse Order**: the newer post on the left, the older on the right.

The **Style** tab has **Title & Arrows** and **Subtitle** colors, each **Normal** and **Hover**.

#### Related Posts

Posts that share the post's terms, each in a post card. It shows nothing when a post has no related posts.

* **Title**: *Related posts* by default.
* **Relate By**: **Category** (the default), **Tag** or **Any**, which relates any post.
* **Posts to Show**: 1 to 12, 3 by default.
* **Card Template**: **Porto** by default. **Same as Archive** shows each post in the card of **Default Archive**. The list then holds the other built-in [Post Card](post-card.md) templates and the ones you saved in the blog's Post Card.
* **Columns** (per device): 3, 2 and 1 by default.
* **Gap** (per device): the space between the cards, 24px when empty.
* **View**: **Grid** (the default) or **Carousel**, one row of cards that visitors swipe or step through. **Carousel** adds **Arrows**, **Pagination** (**None**, **Dots**, **Numbers** or **Progress Bar**), their **Position** (**Over the Slides**, **Beside** or **Below**), **Show on Hover**, **Show Part of the Next Slide**, **Move By** (**One Slide** or **All in View**), **Loop** and **Auto Play**, and colors and an **Arrow Size** on the **Style** tab.

#### Post Comments and Comment Form

**Post Comments** shows the comments and **Comment Form** the form, so you can place them apart or leave one out. Neither has options. Both follow the post's **Discussion** settings.

### Things to know

* On attachment pages, **Share Buttons**, **Author Info**, **Post Comments** and **Comment Form** show nothing.
* A password-protected post shows Kalium's password form in place of the layout.
* A section or snippet can print around the image, the title and the content, at the **Single Page** locations. See [Placement](../../template-parts/settings/placement.md).
* One post can have its own container width, spacing, header and footer, set in the editor's [Kalium Sidebar](../../other/kalium-sidebar.md).
