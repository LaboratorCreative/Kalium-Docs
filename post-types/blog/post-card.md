---
description: >-
  Design the card each post shows in: pick one of sixteen templates, edit it or
  build your own, and set the options of the elements a card holds.
---

# Post Card

The Post Card is how each post looks in a list of posts. Pick one of sixteen templates, or build your own from the card's elements.

<figure><img src="../../.gitbook/assets/post-card-templates.png" alt="Blog -> Archive Page -> Post Card in the Customizer, showing the Templates and User Templates tabs and the sixteen template tiles with Oslo selected" width="375"><figcaption><p>Blog -> Archive Page -> Post Card</p></figcaption></figure>

The Search Result Card and each custom post type's Post Card are the same card, with the same templates and elements. The post elements described here are also the ones a [Single Page](single-page.md) holds.

### Pick a template

1. Go to **Appearance** -> **Customize** -> **Blog** -> **Archive Page**.
2. Under **Posts Loop**, click **Post Card**.
3. On the **Templates** tab, click a template.
4. Click **Show Page in Preview** (the eye icon in the section's title bar) to see the blog with the new card.
5. Click **Publish**.

How many cards sit in a row is the Posts Loop's **Columns**, set on the [Archive Page](archive-page.md).

### The templates

The blog's card starts from **Oslo**.

{% hint style="warning" %}
Screenshot needed: build a page that lists the same three or four posts once in each of the sixteen card templates, or capture each template's card on the blog archive and assemble them. Show: one card per template in the order of the table below, each labelled with the template's name, on a plain background, with no browser frame or Customizer. Caption: "The sixteen Post Card templates".
{% endhint %}

| Template | What it shows |
| --- | --- |
| **Oslo** | The image on the left, about a third of the card wide, with the title, excerpt, date and categories beside it. On mobile the image goes above. |
| **Lisbon** | The image above the title, excerpt, date and categories. |
| **Porto** | Like Lisbon, without the excerpt, and without post format content in the image. |
| **Athens** | A tall image (3:4). On hover, the categories, title and date fade in over its bottom left corner, and the image zooms in. |
| **Dublin** | A small image (120px wide, 80px on mobile) on the left, with the title, excerpt and **Read More** beside it. |
| **Amsterdam** | The image (3:2), then the post type, title, a 20-word excerpt and **Read More**. |
| **Warsaw** | No image: the post type, title, a 40-word excerpt and the date. |
| **Budapest** | The post type, title, excerpt and date, with a square image on the right (160px wide, 90px on mobile). |
| **Milan** | A framed card: the image (3:2), then the category, title and an 18-word excerpt, with the author and date along the bottom. |
| **Barcelona** | A rounded image (4:3) with the category as a pill on its top left corner, then the title, date and comment count. |
| **Florence** | A tall image (3:4), then the title with the category on its right. |
| **Venice** | A square image with the category, title, author and date over its bottom left corner, always shown. The image zooms in on hover. |
| **Monaco** | A round image above a centered title, category and 16-word excerpt. It suits people, such as a team. |
| **Munich** | A filled card for quotes: a quotation mark and a 40-word excerpt, then a small round image beside the title and category. |
| **Zagreb** | A framed card: a small image (60px wide), the title, a 22-word excerpt and **Read More** at the bottom. |
| **Riga** | No image: the date, the title over its categories, and **Read More**, on one line. On mobile the date goes above. |

* Oslo, Dublin and Budapest set the image beside the text, and Riga is a single line, so they suit a Posts Loop of one column. The others suit a grid.
* In a grid, Milan, Munich and Zagreb are as tall as the tallest card in their row, so their frames line up. With **Masonry Layout** on, each keeps its own height.
* In Dublin, Amsterdam, Budapest, Munich and Zagreb, a post without a featured image shows no image. The other templates with an image show its **Placeholder**.

### Change a template or make your own

You never change a built-in template. Click the settings icon beside its name (**Modify template**), change the card under **Template Layout**, and save it under a name: the copy is listed on the **User Templates** tab and becomes the card. **Add** on that tab starts a card from nothing. The steps are in [Building a Layout](../../builder/building-a-layout.md).

<figure><img src="../../.gitbook/assets/post-card-edit-template.png" alt="The Post Card's Edit template screen, with Template Layout listing the card's elements and the Save Template name field"><figcaption><p>Post Card -> Edit template</p></figcaption></figure>

Delete the template in use and the card goes back to Oslo. The **Posts List** block offers your templates when you pick its card, and the **Blog Posts** Elementor widget and WPBakery element in their **Card Template**, next to the built-in ones. See [Creating a Blog Page](creating-a-blog-page.md).

### How a card is built

A card is a list of elements, from top to bottom. To put elements side by side, use a **Row** with **Columns**, or a **Group** with its **Direction** set to **Row**. Beside those and **Text**, a card offers the **Overlay** and ten post elements: **Post Image**, **Post Title**, **Post Excerpt**, **Post Date**, **Post Author**, **Post Taxonomy**, **Comment Count**, **Post Custom Field**, **Post Type** and **Read More**. Each goes in a card once, except **Post Taxonomy** and **Post Custom Field**. A custom post type with [Post Likes](../post-features/post-likes.md) on adds a **Like Button**.

The card's frame is designed in the card too: give a Row, Column or Group a **Background** on its **Style** tab, and set padding, a border, a radius and a shadow on its **Advanced** tab. An element's font and text alignment are in the **Text** section of the same tab. See [Element Settings](../../builder/element-settings.md), and [Elements](../../builder/elements.md) for **Row**, **Group** and **Text**.

### Post Image

The post's featured image.

* **Image Size**: one of the site's image sizes, listed with their dimensions, **Medium** for a new Post Image. **Custom Image Size** takes a **Custom Size** such as `600x400`.
* **Aspect Ratio** (per device): **Original** (the default) keeps each image's own shape. A ratio such as **Square - 1:1** or **Wide - 16:9** crops every image to it, and **Custom** takes a **Custom Ratio** such as `16/9`.
* **Link**: **Post** (the default), **Lightbox**, which opens the full-size image, or **None**.
* **Post Format Content**: a gallery, video, audio or quote post shows its media or quote in place of the image. Off for a new Post Image.
* **Gallery Auto Play** (shown while **Post Format Content** is on): the seconds each image of a gallery post shows, 0 for none.

The Post Image holds three parts, listed under it. In a new Post Image each is hidden: click its eye icon to show it.

{% hint style="warning" %}
Screenshot needed: open Blog -> Archive Page -> Post Card, click Modify template on Oslo, and expand the Post Image under Template Layout. Show: the Post Image row with its three parts, Placeholder, Hover Layer and Post Format Icon, and their eye icons. Crop out the preview. Caption: "The Post Image and its parts".
{% endhint %}

* **Placeholder** shows when a post has no featured image. Options: **Image** (**Select Image**), **Aspect Ratio** (**Same as Post Image** by default) and **Color** on the **Style** tab. The site-wide placeholder is on [Image Placeholder](../../other/image-placeholder.md).
* **Hover Layer** shows over the image on hover. **Icon** is **None** (the default), **Eye Icon** (**Static** or **Animated**) or **Custom Icon**, an image with an **Icon Width**. On the **Style** tab: **Background** and **Offset**. It doesn't show over post format content.
* **Post Format Icon** shows a badge of the post's format on the image. **Position** is one of nine, **Top Left** by default, with an **Offset**.

A post type with a featured video or slider adds a fourth part. See [Featured Video and Slider](../post-features/featured-video-and-slider.md).

### Post Title

* **Tag**: **Heading 2** (the default) to **Heading 6**, or **Paragraph**. Most templates set **Heading 3**.
* **Link to Post**: on by default.
* **Apply Link Style** (shown while **Link to Post** is on): the title takes your site's link style from [Links](../../styling/link-styles.md).
* **Color** (**Style** tab): **Normal** and **Hover**.

A post without a title shows no Post Title.

### Post Excerpt

* **Max. Words**: shortens an excerpt WordPress makes from the content, 55 words when empty. An excerpt you wrote shows whole.
* **Color** (**Style** tab).

### Post Date, Post Author, Post Taxonomy and Comment Count

Each has an **Icon** option, except Post Author, and a **Color** on the **Style** tab.

**Post Date**

* **Type**: **Published** (the default) or **Last Modified**.
* **Date Format**: a PHP date format, such as `F j, Y`. Empty, it uses the site's format from **Settings** -> **General**.

**Post Author**

* **Text Before**: text before the name, such as *by*.
* **Link to Author**: on by default.
* **Avatar**, with **Avatar Size** (16 to 128px, 24 by default).

**Post Taxonomy**

* **Taxonomy**: **Categories (any post type)** (the default), **Tags (any post type)** or one of the site's taxonomies. The first two find each post type's own categories or tags, so a product shows its product categories.
* **Separator**: the text between terms, a comma when empty.
* **Max. Terms**: empty shows all.
* **Link to Archive**: on by default.

**Comment Count**

* **Link to Comments**: on by default.
* **Show When Empty**: shows the count on a post with no comments.

### Post Custom Field

The value of one custom field.

* **Field Name**: the field's name, as ACF or the editor's Custom Fields panel shows it.
* **Text Before** and **Text After**.
* **Icon**, and **Color** on the **Style** tab.

### Post Type

The name of the post's type, such as Post or Page. Its one option is **Color** (**Style** tab). It earns its place in the Search Result Card, which lists several types.

### Read More

A link or a button to the post.

* **Display Type**: **Link** (the default) or **Button**.
* **Label**: empty, it reads *Continue*.
* **Icon**: an arrow by default, with **Icon Alignment** (**Before the Label** or **After the Label**).
* **Color** (**Style** tab): **Normal** and **Hover**, and a **Background** for a **Button**.

### Overlay

**Overlay** lays a **Layer** over its **Content**: usually the Post Image in **Content**, and the title, date or terms in **Layer**. **Athens** and **Venice** are built this way.

1. Add an **Overlay** to the card.
2. Drag a **Post Image** into its **Content**.
3. Drag the elements to show over it into its **Layer**.
4. Click the cog on the **Overlay** to set how the Layer shows.
5. Click the cog on **Layer** to set where its elements sit and what a click does.

{% hint style="warning" %}
Screenshot needed: open Blog -> Archive Page -> Post Card and click Modify template on Athens. Show: Template Layout with the Overlay expanded, the Post Image inside Content and the categories, title and date inside Layer. Crop out the preview. Caption: "An Overlay with its Content and Layer".
{% endhint %}

On the Overlay, in the **Layer** section:

* **Show Layer**: **On Hover** (the default), **Always** or **Until Hover**.
* **Hover On**: **Overlay** (the default) or **Card**, where the card reacts to the pointer anywhere on it.
* **Animation** (for **On Hover** and **Until Hover**): **None**, **Fade** (the default), or a fade, scale or slide in a direction, such as **Fade Up** or **Slide Left**.
* **Duration**: the time the hover change takes.
* **Stagger**: the Layer's elements enter one after another.
* **Content Effect**: **None** (the default), **Zoom In**, **Zoom Out**, **Grayscale** or **Blur**, applied to the Content's image on hover.

On the **Layer**:

* **Link**: **Click Through** (the default) lets clicks reach the Content beneath, usually the image's link. **Post** links the whole Layer. A link or button inside the Layer keeps its own click either way.
* **Position** (per device): from **Top Left** to **Bottom Right**, **Center** by default.
* **Inset** (per device): the Layer's distance from the Content's edges.
* **Padding** and **Gap** (per device).
* **Color**: **Normal** and **Hover**, for the text on the Layer.
* **Background**.

The Layer's **Effects** section, on its **Advanced** tab, has no **Hover** tab, since the Overlay already does the hover change. A **Transform** set there adds to the Overlay's **Animation**, and a **Backdrop Filter** blurs the image under the Layer. Visitors who ask for reduced motion see every animation as a fade.

On touch screens the first tap shows the Layer and the second follows the link. A post without an image shows the Layer in the image's place, so the card keeps its text. Product cards and the Category Card have the same Overlay.

### Template parts in a card

A section or snippet can print around each card, its image and its title, at the **Loop** and **Post Card** locations. See [Placement](../../template-parts/settings/placement.md).

Next, lay out the post itself:

{% content-ref url="single-page.md" %}
[single-page.md](single-page.md)
{% endcontent-ref %}
