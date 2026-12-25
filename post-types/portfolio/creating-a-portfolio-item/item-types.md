---
description: The seven layouts a project's page can use, and the settings each one adds.
---

# Item Types

The item type is the layout of a project's page. You choose it per project, in **Parameters and Options** -> **Project Layout** -> **Item Type**, and the type's own tab appears beside it.

| Item type | The page | Gallery takes |
| --- | --- | --- |
| [Side Portfolio](#side-portfolio) | Text on one side, gallery on the other | Images, sliders, comparisons, videos, quotes, HTML |
| [Columned](#columned) | Text above or below a gallery laid out in columns | The same as Side Portfolio |
| [Carousel](#carousel) | Text, then a slideshow across the whole width | Images |
| [Zig Zag](#zig-zag) | Gallery items down the page, each with its own text on its left or right | The same as Side Portfolio, less quotes |
| [Fullscreen](#fullscreen) | A gallery that fills the window, text in a box over it | Images and videos |
| [Lightbox](#lightbox) | Opens in a lightbox from the listing | Set on its own tab |
| [Design Your Own](#design-your-own) | Whatever you build in the editor or a page builder | None |

The gallery itself, its settings and the fields of each gallery item are in [Project Gallery](project-gallery.md). The tabs every project shares are in [Creating a Portfolio Item](README.md).

### Side Portfolio

The gallery and the project's text sit side by side.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Preview.jpg" alt=""><figcaption><p>Side Portfolio item type preview</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/side-portfolio-options-tab.png" alt="Parameters and Options on the Side Portfolio tab, with Item Description Alignment, Item Description Width, Gallery Type, Sticky Description and Masonry Mode Gallery"><figcaption><p>Parameters and Options -> Side Portfolio</p></figcaption></figure>

* **Item Description Alignment**: The side the text is on, **Left** (the default) or **Right**.
* **Item Description Width**: **One fourth (1/4)**, **One third (1/3)** (the default) or **Half width (1/2)** of the container.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Content Alignment.jpg" alt=""><figcaption></figcaption></figure>

* **Sticky Description**: Keeps the text in view while the visitor scrolls through the gallery, below the header when the header is sticky.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Sticky Description.jpg" alt=""><figcaption></figcaption></figure>

* **Gallery Type**: **Inline with the content** (the default) keeps the gallery inside the container. **Full background** stretches it to the edge of the window on the side it sits on.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Stretch Gallery.jpg" alt="" width="299"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/Side Portfolio - Stretch Gallery Preview.jpg" alt=""><figcaption></figcaption></figure>

* **Stick Photos to Top** (shown while **Gallery Type** is **Full background**): Also pulls the gallery up to the top edge of the page. On by default.

The gallery stretches on screens 992 pixels wide and up. On smaller screens it stays inside the container.

{% hint style="warning" %}
Screenshot needed: open a Side Portfolio project with Gallery Type set to Full background on the site, once with Stick Photos to Top on and once with it off. Show: the top of the page in both, header included, so the gallery touching the top edge in one and the gap above it in the other can be compared. Caption: "Stick Photos to Top on (left) and off (right)".
{% endhint %}

* **Masonry Mode Gallery**: Packs gallery items of different heights together, leaving no gaps between rows.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Masonry Columns.jpg" alt=""><figcaption></figcaption></figure>

### Columned

The gallery is a grid of columns above or below the project's text. Each gallery item's **Column Width** decides how many sit in a row (see [Project Gallery](project-gallery.md#column-width)).

<figure><img src="../../../.gitbook/assets/Columned Portfolio - Preview.jpg" alt=""><figcaption><p>Columned item type preview</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/columned-options-tab.png" alt="Parameters and Options on the Columned tab, with Layout Type, Gallery Position, Share and Like Position, Full-width Gallery, Show Featured Image and Masonry Mode Gallery"><figcaption><p>Parameters and Options -> Columned</p></figcaption></figure>

* **Layout Type**: **Default Layout** aligns the title and text to the left. **Centered Content Layout** centers them, and moves the checklists and the project link with them.

<div><figure><img src="../../../.gitbook/assets/Columned Portfolio - Default Alignment.jpg" alt="" width="375"><figcaption><p>Left alignment (Right in RTL)</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Columned Portfolio - Centered Alignment.jpg" alt="" width="375"><figcaption><p>Centered content alignment</p></figcaption></figure></div>

* **Gallery Position**: **Below description** or **Above description**.
* **Share and Like Position**: Puts the like button and the share links **Before gallery** (the default) or **After gallery**.
* **Full-width Gallery**: Stretches the gallery across the window.
* **Show Featured Image**: Shows the featured image above the title.
* **Full-width Featured Image** (shown while **Show Featured Image** is on): Stretches that image across the window.

<div><figure><img src="../../../.gitbook/assets/Columned Portfolio - Featured Image.jpg" alt="" width="375"><figcaption><p>Featured Image enabled</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Columned Portfolio - Featured Image Full Width.jpg" alt="" width="375"><figcaption><p>Full width featured image</p></figcaption></figure></div>

* **Masonry Mode Gallery**: Packs gallery items of different heights together, leaving no gaps between rows.

<figure><img src="../../../.gitbook/assets/Columned Portfolio - Masonry Mode Gallery.jpg" alt=""><figcaption></figcaption></figure>

### Carousel

The project's images run in a slideshow across the whole width of the page, under the title and text. The gallery takes images only.

<figure><img src="../../../.gitbook/assets/Carousel - Preview.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/carousel-options-tab.png" alt="Parameters and Options on the Carousel tab, showing Layout Type"><figcaption><p>Parameters and Options -> Carousel</p></figcaption></figure>

The tab has one setting, **Layout Type**: **Default Layout** aligns the text to the left, and **Centered Content Layout** centers it.

<div><figure><img src="../../../.gitbook/assets/Carousel - Content Alignment - Start.jpg" alt="" width="375"><figcaption><p>Left alignment (Right in RTL)</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Carousel - Content Alignment - Center.jpg" alt="" width="375"><figcaption><p>Centered content alignment</p></figcaption></figure></div>

How the slideshow starts, loops and plays is set with the gallery. See [Carousel](project-gallery.md#carousel) in Project Gallery.

### Zig Zag

Gallery items follow each other down the page, each with a description of its own beside it. Put the description on the left of one item and on the right of the next, and the page zigzags. The description, its width and its side are fields of each gallery item (see [Zig Zag](project-gallery.md#zig-zag) in Project Gallery).

<figure><img src="../../../.gitbook/assets/Zig Zag - Preview.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/zig-zag-options-tab.png" alt="Parameters and Options on the Zig Zag tab, with Layout Type and Share and Like Position"><figcaption><p>Parameters and Options -> Zig Zag</p></figcaption></figure>

* **Layout Type**: **Default Layout** aligns the title and text to the left, and **Centered Content Layout** centers them.

<div><figure><img src="../../../.gitbook/assets/Zig Zag - Content Alignment - Left.jpg" alt="" width="375"><figcaption><p>Left alignment (Right in RTL)</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Zig Zag - Content Alignment - Center.jpg" alt="" width="375"><figcaption><p>Centered content alignment</p></figcaption></figure></div>

* **Share and Like Position**: Puts the like button and the share links **Before gallery** (the default) or **After gallery (in the end)**.

### Fullscreen

The gallery fills the window and the project's text sits in a box over it, which visitors open and close. Choose it for projects where the images or videos come first.

{% hint style="warning" %}
Screenshot needed: open a Fullscreen project on the site with its description box collapsed. Show: the whole window, with the gallery image filling it, the collapsed box with its "Click here to show project info" text, and the navigation arrows at the bottom right. Caption: "Fullscreen item type preview".
{% endhint %}

<figure><img src="../../../.gitbook/assets/fullscreen-options-tab.png" alt="Parameters and Options on the Fullscreen tab, with Item Description Visibility, Show Project Info Text and Hide Project Description"><figcaption><p>Parameters and Options -> Fullscreen</p></figcaption></figure>

* **Item Description Visibility**: The box starts **Collapsed by default** (the default) or **Expanded by default**.
* **Show Project Info Text**: The text on the collapsed box. It reads "Click here to show project info" until you enter your own.
* **Hide Project Description**: Leaves the box out. The two settings above then hide.

<div><figure><img src="../../../.gitbook/assets/Fullscreen - Content Box State - Collapsed.jpg" alt="" width="375"><figcaption><p>Collapsed content</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Fullscreen - Content Box State - Expanded.jpg" alt="" width="375"><figcaption><p>Expanded content</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Fullscreen - Content Box State - Hidden.jpg" alt="" width="375"><figcaption><p>Hidden content</p></figcaption></figure></div>

On a Fullscreen project, the links to the previous and next project use navigation Type 2 or Type 3 only (see [Project Page](../project-page.md#navigation)), and the Scroll to Top button is left out.

### Lightbox

A click on the project's card opens its media in a lightbox over the listing, without leaving the grid.

<figure><img src="../../../.gitbook/assets/Lightbox - Preview.jpg" alt=""><figcaption></figcaption></figure>

The **Lightbox** tab has **Content to Show**, which sets what opens:

{% tabs %}
{% tab title="Featured Image" %}
The project's featured image, with nothing else to set. This is the default.

<figure><img src="../../../.gitbook/assets/lightbox-featured-image.png" alt="Parameters and Options on the Lightbox tab with Content to Show set to Featured Image"><figcaption><p>Content to Show: Featured Image</p></figcaption></figure>
{% endtab %}

{% tab title="Custom Image" %}
The card keeps the featured image, and the lightbox opens the image you set in **Custom Image**.

<figure><img src="../../../.gitbook/assets/lightbox-custom-image.png" alt="The Lightbox tab with Content to Show set to Custom Image and the empty Custom Image field"><figcaption><p>Content to Show: Custom Image</p></figcaption></figure>
{% endtab %}

{% tab title="Video Content" %}
**Self-Hosted Video**, **YouTube** or **Vimeo** opens one video. Each has a field for the file or the address, and a **Video Poster** for the still shown before it plays.

<figure><img src="../../../.gitbook/assets/lightbox-youtube.png" alt="The Lightbox tab with Content to Show set to YouTube, showing YouTube Video URL and Video Poster"><figcaption><p>Content to Show: YouTube</p></figcaption></figure>
{% endtab %}

{% tab title="Mix of Images and Videos" %}
**Multiple Images and/or Video Gallery** opens several images and videos, which the visitor steps through.

<figure><img src="../../../.gitbook/assets/lightbox-gallery.png" alt="The Lightbox tab with Content to Show set to Multiple Images and/or Video Gallery, holding three images and a video"><figcaption><p>Content to Show: Multiple Images and/or Video Gallery</p></figcaption></figure>
{% endtab %}
{% endtabs %}

* The lightbox shows the project's title and its text as the caption.
* A password-protected project is left out of the lightbox.
* The project still has an address of its own. That page shows the title, the subtitle and the featured image, which opens the lightbox. Visitors don't reach it from the grid.
* Whether the lightbox arrows move on to the next project, and how the address bar follows, is set for the whole listing in [Lightbox Type](../portfolio-page.md#lightbox-type). The viewer's own controls are in [Lightbox](../../../other/lightbox.md).

### Design Your Own

The page is yours to build, in the block editor, Elementor or WPBakery. This type has no tab of its own and no gallery, project link or checklists.

Kalium prints what you built, followed by the links to the previous and next project when **Navigation** is on. It adds no title, like button or share links. To bring the last two back, use WPBakery's **Like + Share** element, or the `[kalium_ajax_like_button]` and `[kalium_portfolio_share_buttons]` shortcodes (see [Shortcodes](../../../other/shortcodes.md)).

With the layout set, add the project's media:

{% content-ref url="project-gallery.md" %}
[project-gallery.md](project-gallery.md)
{% endcontent-ref %}
