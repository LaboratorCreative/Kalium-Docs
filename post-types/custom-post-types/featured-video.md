---
description: >-
  Lead the posts of a custom post type with a video in place of the featured
  image, on the post's own page and in its card.
---

# Featured Video

A post can show a video where its featured image would be: in a player on its own page, and as a silent loop in its card on the archive. This page covers turning it on for a post type, adding a video to a post, the Post Image's **Featured Video** part, and how the video plays.

***

### Turn on featured videos for a post type

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, for example **Books Post Type**, turn on **Featured Video**.
3. Edit a post of that type in the block editor.
4. Open the **Kalium** sidebar and its **Featured Video** panel.
5. Add the video and save the post.

**Featured Video** is listed for each post type while its **Manage** switch is on, and it starts off. The switch is covered in [Custom Post Types](../../getting-started/theme-settings/custom-post-types.md).

The post type's single layout and post card show the video at once: their **Post Image** gains a **Featured Video** part, shown by default, so you don't need to change a layout.

{% hint style="info" %}
**Portfolio items have their own featured video.** The portfolio's post types take it from **Parameters and Options**, and this switch doesn't reach them. See [Creating a Portfolio Item](../portfolio/creating-a-portfolio-item/README.md#featured-video).
{% endhint %}

***

### Add a video to a post

The **Featured Video** panel is the first in the post's Kalium sidebar.

* **Video**: click **Select Video** to pick or upload a video in the media library, or **Add from URL** to paste a YouTube or Vimeo link, or the address of an MP4, M4V, WebM or OGV file. Press **Enter** to add the link. A link that isn't a video is refused with a message.
* **Poster**: the image shown before the video plays. Click **Select Poster** to pick one. Empty shows the featured image.
* **Aspect Ratio**: the video's shape, such as `16:9` or `1920x1080`. Empty uses the video's own.

**Poster** and **Aspect Ratio** show once a video is set. A video set in the panel shows a preview, with **Replace** and **Remove** buttons.

Turning on **Featured Video** gives the post type custom fields, so its posts also get the **Layout** panel. See [Kalium Sidebar](../../other/kalium-sidebar.md).

***

### The Featured Video part

The part sits inside the **Post Image** of the post type's **Single Layout** and **Post Card**. Click it under the **Post Image** in the dock to change it.

{% tabs %}
{% tab title="Content tab" %}
**Playback**:

* **Player**: the poster with a play button. A click plays the video with sound and the player's controls. The default in the single layout.
* **Silent Loop**: the video plays muted and on repeat while it's in view, with no controls. The default in the card.
* **On Hover**: the video plays muted while the pointer is over it, and stops when it leaves. On a touch screen it plays as **Silent Loop**.
{% endtab %}

{% tab title="Style tab" %}
**Play Button** section, for **Player**:

* **Color** and **Background**, each with **Normal** and **Hover**.
* **Size** (per device).

Left unset, the button is a circle in the page's background color with the play mark in the headings' color.
{% endtab %}
{% endtabs %}

#### What the Post Image's settings do

* **Image Size** sets the poster's size.
* **Aspect Ratio**, other than **Original**, crops the video to the image's ratio, as it crops a featured image. **Original** uses the video's own shape, or the **Aspect Ratio** set on the post.
* **Link**: **Post** links a **Silent Loop** or **On Hover** video to the post, while a **Player** plays where it is. **Lightbox** opens the video in the lightbox. **None** links nothing.
* The image's border radius rounds the video too.

The **Hover Layer** shows over a **Silent Loop** or **On Hover** video, and never over a **Player**. The **Post Format Icon** hides while the video plays.

Hide the **Featured Video** part with its eye to show the featured image in that layout or card. A post without a video shows its featured image as before.

***

### How the video plays

* **Videos from the media library and file links** play in the theme's player, set in **Appearance** -> **Customize** -> **General** -> **Media**. **YouTube** plays there too while **Default YouTube Player** is off. **Vimeo**, and YouTube with that setting on, play in their own players.
* **Autoplay Videos** and **Auto Repeat** don't apply. Each **Playback** decides when the video starts and whether it repeats. See [Video and Audio](../../other/video-and-audio.md).
* **YouTube and Vimeo load only when needed**: a **Player** loads them once a visitor clicks it, and a loop when it first plays. A post with neither a poster nor a featured image shows the video's own picture, which comes from YouTube or Vimeo with the page.
* **Visitors who ask for less motion or for data saving** see the poster of a **Silent Loop** or **On Hover** video, which then never plays.
* **A loop never stops a video with sound.** A **Player** playing pauses other videos with sound, and leaves the silent loops playing.

In the Customizer, the **Show Page in Preview** button of the post type's **Single Page** opens a post that has a featured video, when one of its ten latest posts has.

***

### For developers

* **A featured video for any post type:** add the `kalium-featured-video` post type support. This works for the blog's posts too, which have no switch:

```php
add_action( 'init', function () {
	add_post_type_support( 'post', 'kalium-featured-video' );
} );
```

* **Change a post's video:** filter `kalium_featured_video`, which receives the video and the post. Return null for none.
* **Print a video anywhere:** `kalium_featured_video( [ 'post' => $id, 'playback' => 'loop' ] )`. It takes `video` too, an attachment ID or a URL, to print a video of your own. It's pluggable.

{% content-ref url="featured-slider.md" %}
[featured-slider.md](featured-slider.md)
{% endcontent-ref %}
