---
description: >-
  Show a video, or a slider of photos and videos, where a post's featured
  image would be, on its own page and in its card.
---

# Featured Video and Slider

A post can show a video, or a slider of photos and videos, where its featured image would be: on its own page and right in its card on the archive. They're two switches of a custom post type, **Featured Video** and **Featured Slider**, and you can turn on either or both.

{% hint style="warning" %}
Screenshot needed: the archive of a custom post type on the site, in a grid, where one card shows a featured slider with its arrows and dots and another a featured video playing as a silent loop. Show: two or three cards, cropped to the grid, no browser frame. Caption: "A featured slider and a featured video in post cards".
{% endhint %}

Portfolio items have a featured video of their own, set in **Parameters and Options**, and these switches don't reach them. See [Creating a Portfolio Item](../portfolio/creating-a-portfolio-item/README.md). Blog posts have no switch and take either feature from code, shown at the end of this page.

### Turn it on

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, such as **Books Post Type**, turn on **Featured Video**, **Featured Slider** or both.
3. Edit a post of that type in the block editor.
4. Open the **Kalium** sidebar (the Kalium icon in the editor's top bar).
5. Add a video in the **Featured Video** panel, or slides in the **Featured Slider** panel, and save the post.

The post's page and its card show the media at once. You don't change a layout: the **Post Image** of the post type's single layout and post card gains a **Featured Video** or **Featured Slider** part, shown by default.

Either switch also gives the post type custom fields, so its posts get the sidebar's **Layout** panel too. See [Kalium Sidebar](../../other/kalium-sidebar.md).

### Add a video to a post

{% hint style="warning" %}
Screenshot needed: edit a post of a post type with Featured Video on, open the Kalium sidebar and add a video in the Featured Video panel. Show: the panel with the video's preview and its Replace and Remove buttons, Poster and Aspect Ratio. Crop to the sidebar. Caption: "Kalium sidebar -> Featured Video".
{% endhint %}

* **Video**: click **Select Video** to pick or upload a video, or **Add from URL** to paste a YouTube or Vimeo link, or the address of an MP4, M4V, WebM or OGV file, and press Enter. A link that isn't a video is refused.
* **Poster** (shown once a video is set): the image shown before the video plays. Empty shows the featured image.
* **Aspect Ratio** (shown once a video is set): the video's shape, such as `16:9` or `1920x1080`. Empty uses the video's own.

### Add slides to a post

{% hint style="warning" %}
Screenshot needed: edit a post of a post type with Featured Slider on, open the Kalium sidebar and add three or four slides in the Featured Slider panel, one of them a video. Show: the Slides list with the video's play mark on its thumbnail, and Include Featured Image on. Crop to the sidebar. Caption: "Kalium sidebar -> Featured Slider".
{% endhint %}

* **Slides**: click **Add Photos or Videos** to pick or upload them, or **Add from URL** for a video link, as above. Drag the slides into order.
* **Include Featured Image** (shown once **Slides** holds an item): shows the post's featured image as the first slide. On by default. If **Slides** lists the featured image itself, it keeps the place you gave it.

### Which one shows

The Post Image shows the first of these a post has:

1. A featured video, when the post type has **Featured Video** on.
2. The slides. A slider of a single photo shows as the featured image does.
3. What the Post Image shows without either feature: post format content, the featured image or the **Placeholder**.

### The Featured Video part

Click the part under the **Post Image** in the dock to change it. It has one setting on the **Content** tab, **Playback**:

* **Player**: the poster with a play button. A click plays the video with sound and controls. The default in the single layout.
* **Silent Loop**: the video plays muted and on repeat while it's in view, with no controls. The default in the card.
* **On Hover**: the video plays muted while the pointer is over it. On a touch screen it plays as **Silent Loop**.

On the **Style** tab, **Play Button** (for **Player**) has **Color** and **Background**, each with **Normal** and **Hover**, and a **Size** (per device).

### The Featured Slider part

On the **Content** tab:

| Setting | Choices | Default |
| --- | --- | --- |
| **Navigation Arrows** | On or off | On |
| **Pagination** | **None**, **Dots**, **Numbers** | **Dots** |
| **Effect** | **Slide**, **Fade** | **Slide** |
| **Loop** | On or off | On |
| **Auto Play** | Seconds each slide shows, 0 to 100 | Empty, no auto play |
| **Adapt Height** | On or off | On in the single layout, off in the card |
| **Video Playback** | **Player**, **Silent Loop** | **Player** in the single layout, **Silent Loop** in the card |

**Adapt Height** follows each slide's shape while the Post Image's **Aspect Ratio** is **Original**. Off, every slide takes the first slide's shape, so cards keep one shape.

On the **Style** tab:

* **Navigation Arrows** (shown while the arrows are on): **Visible on Hover** (off in the single layout, on in the card), **Arrows Size** (**S**, **M** or **L**, **M** by default), and **Background Color** and **Arrow Color**, each with **Normal** and **Hover**.
* **Pagination** (shown while **Pagination** isn't **None**): **Pagination Color**.

### What the Post Image's settings do

The parts sit inside the [Post Image](../blog/post-card.md), and its settings still apply:

* **Image Size** sets the size of the photos and of the videos' posters.
* **Aspect Ratio**, other than **Original**, crops the video or every slide to that shape.
* **Link**: **Post** links a photo, or a video on **Silent Loop** or **On Hover**, to the post. A **Player** plays where it is. **Lightbox** opens the photos and videos in the lightbox.
* The **Hover Layer** shows over a **Silent Loop** or **On Hover** video. It doesn't show over a **Player** or a slider.

To show the plain featured image in one layout or card, hide the part there with its eye icon.

### How videos play

* Videos from the media library and file links play in the theme's player, as does YouTube while **Default YouTube Player** is off. Vimeo, and YouTube with that setting on, play in their own players. The player's **Autoplay Videos** and **Auto Repeat** settings don't apply here: **Playback** decides. See [Video and Audio](../../other/video-and-audio.md).
* YouTube and Vimeo load only when needed: a **Player** when a visitor clicks it, a loop when it first plays.
* Visitors who ask for less motion or for data saving see the poster of a **Silent Loop** or **On Hover** video, which then never plays.
* In a slider, only the slide on show plays its video, and auto play waits while a video plays with sound.
* A slider with a video goes back to the first slide after the last, in place of looping.

### For developers

* To give any post type the features, add the `kalium-featured-video` or `kalium-featured-slider` post type support. This is how blog posts get them:

```php
add_action( 'init', function () {
	add_post_type_support( 'post', 'kalium-featured-video' );
	add_post_type_support( 'post', 'kalium-featured-slider' );
} );
```

* The `kalium_featured_video` filter receives a post's video and the post, and `kalium_featured_slider` its slides and the post. Each slide has a `type`, `image` or `video`, and a `source`, an attachment ID or a URL. Return null for none.
* `kalium_featured_video( [ 'post' => $id, 'playback' => 'loop' ] )` and `kalium_featured_slider( [ 'post' => $id, 'pagination' => 'numbers' ] )` print them anywhere. They take `video` and `slides` too, to print media of your own. Both are pluggable.
