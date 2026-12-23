---
description: >-
  Design the card each post shows in on the blog's archives: pick one of sixteen
  templates, edit it, or build your own from the card's elements.
---

# Post Card

The Post Card is how each post looks in the blog's Posts Loop. This page covers its sixteen templates, making your own, the elements a card can hold and their options, and the Overlay.

The Search Result Card and each custom post type's Post Card are built the same way, with the same elements and templates.

<figure><img src="../../.gitbook/assets/post-card-templates.png" alt="Blog -> Archive Page -> Post Card in the Customizer, showing the Templates and User Templates tabs and the sixteen template tiles with Oslo selected" width="375"><figcaption><p>Blog -> Archive Page -> Post Card</p></figcaption></figure>

***

### Pick a template

1. Go to **Appearance** -> **Customize** -> **Blog** -> **Archive Page**.
2. Under **Posts Loop**, click **Post Card**.
3. On the **Templates** tab, click a template.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the blog's archive with the new card. How many cards sit in a row is the Posts Loop's **Columns**, set in the Archive Page's layout. See [Archive Page](archive-page.md#posts-loop).

***

### The templates

The blog's card starts from **Oslo**.

| Template | What it shows |
| --- | --- |
| **Oslo** | The image on the left, about a third of the card wide, with the title, excerpt, date and categories beside it. On mobile the image goes above. |
| **Lisbon** | The image above the title, excerpt, date and categories. |
| **Porto** | Like Lisbon, without the excerpt, and without post format content in the image. |
| **Athens** | A tall image (3:4). On hover, the categories, title and date fade in over its bottom left corner, and the image zooms in. |
| **Dublin** | A small image (120 px wide, 80 px on mobile) on the left, with the title, excerpt and **Read More** beside it. |
| **Amsterdam** | The image (3:2), then the post type, title, a 20-word excerpt and **Read More**. |
| **Warsaw** | No image: the post type, title, a 40-word excerpt and the date. |
| **Budapest** | The post type, title, excerpt and date, with a square image on the right (160 px wide, 90 px on mobile). |
| **Milan** | A framed card: the image (3:2), then the category, title and an 18-word excerpt, with the author and date along the bottom. |
| **Barcelona** | A rounded image (4:3) with the category as a pill on its top left corner, then the title, date and comment count. |
| **Florence** | A tall image (3:4), then the title with the category on its right. |
| **Venice** | A square image with the category, title, author and date over its bottom left corner, always shown. The image zooms in on hover. |
| **Monaco** | A round image above a centered title, category and 16-word excerpt. It suits people, such as a team. |
| **Munich** | A filled card for quotes: a quotation mark and a 40-word excerpt, then a small round image beside the title and category. |
| **Zagreb** | A framed card: a small image (60 px wide), the title, a 22-word excerpt and **Read More** at the bottom. |
| **Riga** | No image: the date, the title over its categories, and **Read More**, on one line. On mobile the date goes above. |

Oslo, Dublin and Budapest set the image beside the text, and Riga is a single line, so they suit a Posts Loop of one column. The others suit a grid.

In a grid, Milan, Munich and Zagreb are as tall as the tallest card in their row, so their frames line up. With **Masonry Layout** on, each keeps its own height.

In Oslo, Lisbon and Porto, the **Post Image** shows its **Placeholder**, **Hover Layer** and **Post Format Icon**. Barcelona and Florence show the **Placeholder** and **Hover Layer**. Athens, Milan, Venice and Monaco show the **Placeholder** only. Dublin, Amsterdam, Budapest, Munich and Zagreb show none of them, so a post without a featured image shows no image there. Warsaw and Riga hold no Post Image.

***

### Edit a template

You don't change a built-in template. You edit a copy, which is saved as one of your templates.

1. Open **Blog** -> **Archive Page** -> **Post Card**.
2. On the **Templates** tab, click the settings icon beside a template's name (**Modify template**).
3. Change the card under **Template Layout**: add, move, hide or remove elements, and click an element to change its options.
4. Under **Save Template**, enter a name.
5. Click **Save**.
6. Click **Publish**.

The copy is added to the **User Templates** tab and becomes the card. The built-in template stays as it was.

<figure><img src="../../.gitbook/assets/post-card-edit-template.png" alt="The Post Card's Edit template screen, with Template Layout listing the card's elements and the Save Template name field"><figcaption><p>Post Card -> Edit template</p></figcaption></figure>

***

### Make your own template

1. Open **Blog** -> **Archive Page** -> **Post Card**.
2. Click the **User Templates** tab.
3. Click **Add**.
4. Under **Template Layout**, click **Add Element** and pick an element. Repeat for each element you want.
5. Under **Save Template**, enter a name.
6. Click **Save**.
7. Click **Publish**.

If you go back with changes you haven't saved, Kalium asks *Do you want to dismiss changes?*. A new template you never saved is removed.

#### Manage your templates

Each template on the **User Templates** tab has:

* **Its name.** Click it to use the template as the card.
* **Duplicate**, which adds a copy.
* **Edit**, which opens it under **Template Layout**.
* **Delete**, which removes it. If it was the card, the card goes back to Oslo.

Changes to your templates, like the template you pick, reach your site when you click **Publish**.

The Blog Posts block, the Elementor **Blog Posts** widget and the WPBakery **Blog Posts** element can pick one of your templates as their **Card Template**, next to the built-in ones. They list the templates of the **Default Archive** card. See [Creating a Blog Page](creating-a-blog-page.md).

***

### How a card is built

A card is a list of elements, from top to bottom. To put elements side by side, use a **Row** with **Columns**, or a **Group** with its **Direction** set to **Row**. A Row holds only Columns. A Column or a Group holds any element but a Column.

The card offers these elements:

| Element | What it shows |
| --- | --- |
| **Row** and **Column** | Columns side by side, each with a **Gap** and a **Background** |
| **Group** | Elements together, in a stack or a row, with a **Gap** and a **Background** |
| **Text** | Free text |
| **Overlay** | One part of the card laid over another, such as the title over the image |
| **Post Image** | The featured image, with its **Placeholder**, **Hover Layer** and **Post Format Icon** |
| **Post Title** | The title |
| **Post Excerpt** | The excerpt |
| **Post Date** | The date |
| **Post Author** | The author |
| **Post Taxonomy** | The post's categories, tags or other terms |
| **Comment Count** | The number of comments |
| **Post Custom Field** | The value of one custom field |
| **Post Type** | The name of the post's type |
| **Read More** | A link or button to the post |

Each element goes in a card once, except **Post Taxonomy** and **Post Custom Field**.

The card's frame is designed in the card too: give a Row, Column or Group a **Background** on its **Style** tab, and set padding, border, radius and shadow on the **Advanced** tab. The settings every element shares are on [Element Settings](../../builder/element-settings.md). **Row**, **Group** and **Text** are described on [Elements](../../builder/elements.md#core-elements).

{% hint style="info" %}
A custom post type with **Post Likes** on also offers **Like Button** in its card. The blog has no **Post Likes** switch. See [Post Likes](../custom-post-types/post-likes.md).
{% endhint %}

***

### Post elements

#### Post Image

* **Image Size**: one of the site's image sizes, listed with their dimensions. **Medium** for a new Post Image, **Large** in Oslo, Lisbon, Porto and Athens. **Custom Image Size** takes a **Custom Size** such as `600x400`.
* **Aspect Ratio** (per device): **Original** keeps each image's own shape. Pick a ratio, such as **Square - 1:1** or **Wide - 16:9**, to crop every image to it, or **Custom** with a **Custom Ratio**.
* **Link**: **Post**, **Lightbox** (the full-size image in a lightbox) or **None**.
* **Post Format Content**: a gallery, video, audio or quote post shows its media or quote in place of the image. Off for a new Post Image.
* **Gallery Auto Play**, while **Post Format Content** is on: the seconds each image of a gallery post shows, 0 for none.

The Post Image holds three parts. Each starts hidden in a new Post Image: click its eye icon to show it.

* **Placeholder** shows in place of the image when a post has no featured image. Its options are **Image** (**Select Image**), **Aspect Ratio**, **Same as Post Image** by default, and a **Color** on the **Style** tab. **Original** shows the placeholder image whole.
* **Hover Layer** shows over the image on hover. **Icon** is **None**, **Eye Icon** (**Static** or **Animated**) or **Custom Icon**, an image you pick with **Icon Width**. On the **Style** tab, **Background** and **Offset**. It doesn't show over post format content.
* **Post Format Icon** shows a badge of the post's format on the image. **Position** is one of nine, **Top Left** by default, with an **Offset** for all but **Center**.

The global placeholder settings are on [Image Placeholder](../../other/image-placeholder.md).

#### Post Title

* **Tag**: **Heading 2** to **Heading 6**, or **Paragraph**. **Heading 2** for a new Post Title. The blog's templates use **Heading 3**.
* **Link to Post**: on by default.
* **Apply Link Style**: shown while **Link to Post** is on. The title's link takes your site's link style, from **Styling** -> **Links**. Off by default.
* **Color** (**Style** tab): **Normal** and **Hover**.

A post without a title shows no Post Title.

#### Post Excerpt

* **Max. Words**: shortens an excerpt WordPress makes from the content. An excerpt you wrote shows whole.
* **Color** (**Style** tab).

#### Post Date

* **Type**: **Published** or **Last Modified**.
* **Date Format**: a PHP date format. Empty, it uses the site's format from **Settings** -> **General**.
* **Icon**.
* **Color** (**Style** tab).

#### Post Author

* **Text Before**: text before the name.
* **Link to Author**: on by default.
* **Avatar**, and **Avatar Size** (16 to 128, 24 by default) while it's on.
* **Color** (**Style** tab): **Normal** and **Hover**.

#### Post Taxonomy

* **Taxonomy**: **Categories (any post type)**, **Tags (any post type)**, or one of the site's taxonomies. **Categories (any post type)** by default.
* **Separator**: the text between terms, a comma by default.
* **Max. Terms**: empty shows all.
* **Link to Archive**: on by default.
* **Icon**.
* **Color** (**Style** tab): **Normal** and **Hover**.

#### Comment Count

* **Link to Comments**: on by default.
* **Show When Empty**: shows the count when a post has no comments. Off by default.
* **Icon**.
* **Color** (**Style** tab): **Normal** and **Hover**.

#### Post Custom Field

* **Field Name**: the field's name, as ACF or the editor's Custom Fields panel shows it.
* **Text Before** and **Text After**.
* **Icon**.
* **Color** (**Style** tab).

#### Post Type

The name of the post's type, such as Post or Page. Its one option is **Color** (**Style** tab). It's most useful in the Search Result Card, which lists several types.

#### Read More

* **Display Type**: **Link** or **Button**.
* **Label**: empty, it reads *Continue*.
* **Icon**: an arrow by default. **Icon Alignment**, **Before the Label** or **After the Label**, shows once an icon is set.
* **Color** (**Style** tab): **Normal** and **Hover**. **Background** too, for a **Button**.

***

### The Overlay

**Overlay** lays a **Layer** over its **Content**: usually the Post Image in **Content**, and the title, date or terms in **Layer**. The Layer can show on hover, always, or until hover, with an animation, and the image under it can zoom, blur or turn gray. **Athens** and **Venice** are built this way.

To build one:

1. Add an **Overlay** to the card.
2. Drag a **Post Image** into its **Content**.
3. Drag the elements to show over it into its **Layer**.
4. Click the cog on the **Overlay** and set **Show Layer**, **Hover On** and **Animation**.
5. Click the cog on **Layer** to set its **Link**, **Position** and **Background**.

Every Overlay option is described here:

{% content-ref url="../../builder/elements.md" %}
[elements.md](../../builder/elements.md)
{% endcontent-ref %}

***

### Cards in archive views

Each archive view has its own Post Card, opened from that view's section. Duplicating **Default Archive** copies its layout but not its card: the new view's card starts from Oslo. Copy a view you added, and its card comes along.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### Template parts in a card

Template parts can be placed in every card: **Loop Card Before** and **Loop Card After** in the **Loop** group of locations, and **Image Before**, **Image After** and **Title Before** in the **Post Card** group. **Image Before** and **Image After** show only where the card prints a **Post Image**, and **Title Before** only where it prints a **Post Title**. See [Placement](../../template-parts/settings/placement.md).
