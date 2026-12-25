---
description: Add images, sliders, videos and more to a project, and set how each one sits in the gallery.
---

# Project Gallery

The **Project Gallery** tab of **Parameters and Options** holds a project's media. Side Portfolio, Columned, Carousel, Zig Zag and Fullscreen projects have it, and what it takes depends on the [item type](item-types.md).

<figure><img src="../../../.gitbook/assets/side-portfolio-project-gallery.png" alt="Parameters and Options -> Project Gallery on a Side Portfolio item, with Images Reveal Effect, Image Spacing, Image Captions Position, Gallery Columns Gap and Gallery"><figcaption><p>Parameters and Options -> Project Gallery</p></figcaption></figure>

### Add media

1. Under **Gallery**, click **Add New**.
2. Pick a media type.
3. Fill in its fields.
4. Repeat for each piece of media, then update the project.

<figure><img src="../../../.gitbook/assets/Side Portfolio - Project Gallery - Add New.jpg" alt="" width="212"><figcaption></figcaption></figure>

### Media types

Side Portfolio and Columned take all eight. Zig Zag takes all but **Text Quote**. Carousel and Fullscreen have a shorter list, [further down](#carousel).

| Media type | Its fields |
| --- | --- |
| **Image** | **Image**, **Image Size** |
| **Images Slider** | **Images**, **Image Size**, and **Auto Switch**, the seconds between slides (empty or 0 keeps it still) |
| **Comparison Images** | **Image 1** (the after picture), **Image 2** (the before picture), **Image Size**. Visitors drag a handle between the two |
| **YouTube Video** | **Video URL**, **Video Resolution**, **Video Poster**, **Auto Play**, **Loop** |
| **Vimeo Video** | **Video URL**, **Video Resolution**, **Auto Play**, **Loop** |
| **Self-Hosted Video** | **Video**, **Video Resolution**, **Video Poster**, **Auto Play**, **Loop** |
| **Text Quote** | **Quote Text**, **Quote Author** |
| **HTML** | **Content**, an editor that also runs shortcodes |

* **Image Size** takes the name of an image size (`full`, `large`, `medium`, `thumbnail`) or dimensions such as `500x300`. Leave it empty to use the size set for all galleries in [Project Page](../project-page.md#gallery).
* **Video Resolution** is the video's proportions, written like `16:9`, which is also what an empty field means.
* An image's caption is the **Caption** it has in the Media Library. On **Comparison Images**, the two pictures are labeled with their titles while captions are on.

The same comparison is available outside the portfolio as the **Before/After** block. See [The WordPress Block Editor](../../../other/page-builders/block-editor.md).

#### Column Width

On Side Portfolio and Columned projects, every gallery item ends with **Column Width**: **Full width (1/1)** (the default), **Half width (1/2)**, **One third (1/3)**, **Two thirds (2/3)** or **One fourth (1/4)**. It's what puts items side by side: three items at **One third (1/3)** fill a row, and so do a **Two thirds (2/3)** and a **One third (1/3)**. A gallery left on the default is one item per row.

{% hint style="warning" %}
Screenshot needed: edit a Columned project, open Parameters and Options -> Project Gallery and expand one Image item. Show: the item with its Image, Image Size and Column Width fields, Column Width opened on its five choices. Crop out the other tabs. Caption: "A gallery item's fields, with Column Width".
{% endhint %}

### Gallery settings

The settings above the **Gallery** list apply to the whole gallery of this project.

| Setting | Choices | Item types |
| --- | --- | --- |
| **Images Reveal Effect** | How items appear as they scroll into view: **None**, **Fade** or **Slide and Fade** (the default) | Side Portfolio, Columned, Carousel, Zig Zag |
| **Image Spacing** | **Default spacing** (the default) or **No spacing (merged)** | Side Portfolio, Columned, Carousel, Zig Zag |
| **Image Captions Position** | **Use from Theme Options** (the default), **On hover** or **Below image** | Side Portfolio, Columned, Carousel, Zig Zag |
| **Gallery Columns Gap** | The space between items in pixels, 30 when empty. Shown while **Image Spacing** is **Default spacing** | Side Portfolio, Columned, Carousel |

**Use from Theme Options** means **Caption Position** in [Project Page](../project-page.md#gallery), where captions can also be turned off for every project.

### Zig Zag

A Zig Zag gallery item has no **Column Width**. It has a text of its own instead, shown beside the media:

* **Description**: The text, in an editor.
* **Description Width**: **Six columns (50%)**, **Five columns (40%)** (the default) or **Four columns (33%)**.
* **Description Alignment**: The side the text is on, **Left** (the default) or **Right**. Alternate it from item to item for the zigzag.

<figure><img src="../../../.gitbook/assets/zig-zag-project-gallery.png" alt="Parameters and Options -> Project Gallery on a Zig Zag item, with Images Reveal Effect, Image Spacing, Image Captions Position and Gallery"><figcaption><p>Parameters and Options -> Project Gallery</p></figcaption></figure>

### Carousel

A Carousel gallery takes **Image** items only. Each has **Image**, **Image Size**, and an optional **Link URL** that makes the slide a link, with **Link Target** to open it in a new tab (on by default).

Four more settings sit above the list:

* **Maximum Image Height**: The tallest a slide may be, in pixels. Enter `-1` to show images at their original height.
* **Carousel Start Position**: Where the first image starts, **Center** or **Left**.
* **Infinite Loop Slides**: After the last slide, the carousel continues from the first.
* **Auto Play**: The seconds between slides. It starts at 7, so a new carousel moves by itself. Empty it to stop that.

<figure><img src="../../../.gitbook/assets/carousel-project-gallery.png" alt="Parameters and Options -> Project Gallery on a Carousel item, with Images Reveal Effect, Image Spacing, Image Captions Position, Gallery Columns Gap, Maximum Image Height, Carousel Start Position, Infinite Loop Slides, Auto Play and Gallery"><figcaption><p>Parameters and Options -> Project Gallery</p></figcaption></figure>

<div><figure><img src="../../../.gitbook/assets/Carousel - Carousel Items Alignment - Start.jpg" alt="" width="375"><figcaption><p>Left start position</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/Carousel - Carousel Items Alignment - Center.jpg" alt="" width="375"><figcaption><p>Center start position</p></figcaption></figure></div>

### Fullscreen

A Fullscreen gallery has one setting, **Auto Play**, which works as on Carousel and also starts at 7. It takes two media types:

* **Image**: **Image** and **Image Size**.
* **Video**: Choose a **Video Type**, **Self-Hosted Video** or **YouTube Video** (Vimeo isn't offered here), then add the file or the address. **Video Poster** is the still shown before it plays. **Autoplay** starts the video when its slide comes up, always muted. **Mute** shows while **Autoplay** is off, and **Controls** while it's on. **Loop** repeats the video. **Viewport Fit**, on by default, makes the video cover the whole window.

<figure><img src="../../../.gitbook/assets/fullscreen-project-gallery.png" alt="Parameters and Options -> Project Gallery on a Fullscreen item, with Auto Play and Gallery"><figcaption><p>Parameters and Options -> Project Gallery</p></figcaption></figure>

Gallery images open in a lightbox when clicked, unless you turn **Lightbox** off in [Project Page](../project-page.md).

Your project is ready. Next, give your projects a page to be listed on:

{% content-ref url="../creating-a-portfolio-page.md" %}
[creating-a-portfolio-page.md](../creating-a-portfolio-page.md)
{% endcontent-ref %}
