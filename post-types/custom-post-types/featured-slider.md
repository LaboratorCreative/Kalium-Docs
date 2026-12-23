---
description: >-
  Lead the posts of a custom post type with a slider of photos and videos in
  place of the featured image, on the post's own page and in its card.
---

# Featured Slider

A post can show a slider of photos and videos where its featured image would be. Visitors browse it on the post's own page and right in its card on the archive. This page covers turning it on for a post type, adding slides to a post, the Post Image's **Featured Slider** part, and how it shows.

***

### Turn on featured sliders for a post type

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, for example **Books Post Type**, turn on **Featured Slider**.
3. Edit a post of that type in the block editor.
4. Open the **Kalium** sidebar and its **Featured Slider** panel.
5. Add the slides and save the post.

**Featured Slider** is listed for each post type while its **Manage** switch is on, and it starts off. The switch is covered in [Custom Post Types](../../getting-started/theme-settings/custom-post-types.md).

The post type's single layout and post card show the slider at once: their **Post Image** gains a **Featured Slider** part, shown by default, so you don't need to change a layout.

***

### Add slides to a post

The **Featured Slider** panel follows **Featured Video** in the post's Kalium sidebar.

* **Slides**: click **Add Photos or Videos** to pick or upload them in the media library, or **Add from URL** to paste a YouTube or Vimeo link, or the address of an MP4, M4V, WebM or OGV file. Drag the slides into the order they show. A video shows a play mark on its thumbnail. Click a slide's **Remove** button (**×**) to take it out.
* **Include Featured Image**: on by default. Shows the post's featured image as the first slide. Shown once **Slides** holds an item.

If **Slides** lists the featured image itself, it keeps the place you gave it.

Turning on **Featured Slider** gives the post type custom fields, so its posts also get the **Layout** panel. See [Kalium Sidebar](../../other/kalium-sidebar.md).

***

### The Featured Slider part

The part sits inside the **Post Image** of the post type's **Single Layout** and **Post Card**. Click it under the **Post Image** in the dock to change it.

{% tabs %}
{% tab title="Content tab" %}
| Setting | Choices | Default |
| --- | --- | --- |
| **Navigation Arrows** | On or off | On |
| **Pagination** | **None**, **Dots**, **Numbers** | **Dots** |
| **Effect** | **Slide**, **Fade** | **Slide** |
| **Loop** | On or off | On |
| **Auto Play** | Seconds each slide shows, 0 to 100, 0 for none | Empty, no auto play |
| **Adapt Height** | On or off | On in the single layout, off in the card |
| **Video Playback** | **Player**, **Silent Loop** | **Player** in the single layout, **Silent Loop** in the card |

**Adapt Height** follows each slide's shape while the Post Image's **Aspect Ratio** is **Original**. Off, every slide takes the first slide's shape, so cards keep one shape.

**Video Playback** plays a video slide as the [Featured Video](featured-video.md) part does: **Player** with a play button, controls and sound, **Silent Loop** muted and on repeat.
{% endtab %}

{% tab title="Style tab" %}
* **Navigation Arrows** section, while the arrows are on: **Visible on Hover** (off in the single layout, on in the card), **Arrows Size** (**S**, **M** or **L**, **M** by default), and **Normal** and **Hover** tabs with **Background Color** and **Arrow Color**.
* **Pagination** section, while **Pagination** isn't **None**: **Pagination Color**.

Left unset, the arrows and the pagination take the page's background color, and the arrows have no background.
{% endtab %}
{% endtabs %}

#### What the Post Image's settings do

* **Image Size** sets the size of the photos and of the videos' posters.
* **Aspect Ratio**, other than **Original**, gives every slide that shape, the photos and videos cropped to fill it.
* **Link**: **Post** links each photo to the post. **Lightbox** opens the photos in the lightbox, in slide order, and the videos as a featured video does. **None** links nothing.

The **Hover Layer** doesn't show over a slider, since it would cover the arrows. The **Post Format Icon** still shows.

Hide the **Featured Slider** part with its eye to show the featured image in that layout or card.

***

### Which one shows

The **Post Image** shows the first of these a post has:

1. A featured video, when the post type also has **Featured Video** on. See [Featured Video](featured-video.md).
2. The slides. A slider of a single photo shows as the featured image does, its **Hover Layer** included.
3. What the **Post Image** shows without the feature: the post format content where **Post Format Content** is on, the featured image, or the **Placeholder**.

So a post with no slides, or whose only slide is its featured image, looks as it would without the feature.

***

### On the page

* **Only the slide on show plays its video.** A **Silent Loop** plays while its slide is the one on show, and a **Player** pauses when its slide leaves.
* **Auto play pauses for a video with sound** until it stops. A silent loop leaves it running.
* **A slider with a video rewinds** to the first slide after the last, in place of looping.
* **Visible on Hover** shows the arrows while the pointer is over the slider, the keyboard focus is in it, or the card's **Overlay** is hovered. On a touch screen they always show.
* **A masonry grid** rearranges its cards when a slider with **Adapt Height** changes height.

In the Customizer, the **Show Page in Preview** button of the post type's **Single Page** opens a post that has slides, when one of its ten latest posts has.

***

### For developers

* **A featured slider for any post type:** add the `kalium-featured-slider` post type support. This works for the blog's posts too, which have no switch:

```php
add_action( 'init', function () {
	add_post_type_support( 'post', 'kalium-featured-slider' );
} );
```

* **Change a post's slides:** filter `kalium_featured_slider`, which receives the slides and the post. Each slide has a `type`, `image` or `video`, and a `source`, an attachment ID or a URL. Return null for none.
* **Print a slider anywhere:** `kalium_featured_slider( [ 'post' => $id, 'pagination' => 'numbers' ] )`. It takes `slides` too, to print slides of your own. It's pluggable.

{% content-ref url="featured-video.md" %}
[featured-video.md](featured-video.md)
{% endcontent-ref %}
