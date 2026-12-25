---
description: >-
  Write a blog post, and use the Video, Audio, Gallery, Quote and Link formats
  to show a player, a slider, a quote or an outside link in place of the image.
---

# Creating a Blog Post

A post is its title, its content and a featured image. How it looks on the site comes from the blog's [Single Page](single-page.md) layout and its [Post Card](post-card.md), so every post gets the same design.

### Create a post

1. Go to **Posts** -> **Add New Post**.
2. Enter a title and write the content.
3. In the editor's **Post** sidebar, click **Set featured image** and choose an image.
4. Pick at least one category, and add tags if you use them.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/creating-a-blog-post-sidebar.png" alt="The Post sidebar of a new post, with Set featured image marked 1, Format marked 2, Categories marked 3 and Tags marked 4"><figcaption><p>Posts -> Add New Post</p></figcaption></figure>

The post is now on your blog page and has a page of its own.

### Post formats

A format changes what shows where the featured image would be: a video or audio player, a slider or a quote. To set one, click the value beside **Format** in the **Post** sidebar.

Once a format is picked, the editor's **Kalium** sidebar (the Kalium icon in the top bar) shows that format's panel. A value you set there comes first. Left empty, Kalium looks in the post's content.

The media shows wherever a **Post Image** element has **Post Format Content** on. It's on in the Single Page templates, and in a card it depends on the card's Post Image.

<figure><img src="../../.gitbook/assets/creating-a-blog-post-video.png" alt="The block editor with the Kalium sidebar open on a Video post, showing the Layout, Header, Footer and Custom CSS panels and the open Video panel"><figcaption><p>Kalium sidebar on a Video post</p></figcaption></figure>

#### Standard and Image

The post shows its featured image. **Image** changes only the icon the **Post Format Icon** shows in a card.

#### Video

<figure><img src="../../.gitbook/assets/post-format-video.jpg" alt=""><figcaption><p>A Video post on its single page</p></figcaption></figure>

In the **Video** panel:

* **Video File**: click **Select Video** to choose a video from the Media Library.
* **Video Resolution**: the video's aspect ratio, as `16:9` (the default), or its size, as `300x240`.
* **Auto Play Video**: starts playing when the post opens. It has no effect in cards.

Without a **Video File**, Kalium uses the first video in the content: a **Video** block, an **Embed** block with a YouTube or Vimeo link, a `[video]` shortcode, or a link to a video file. The featured image becomes the video's poster.

#### Audio

<figure><img src="../../.gitbook/assets/post-format-audio.jpg" alt=""><figcaption><p>An Audio post on its single page</p></figcaption></figure>

In the **Audio** panel:

* **Audio File**: click **Select Audio** to choose a file from the Media Library.
* **Auto Play Audio**: starts playing when the post opens. It has no effect in cards.

Without an **Audio File**, Kalium uses the first audio in the content: an **Audio** block, an `[audio]` shortcode, or a link to an audio file.

#### Gallery

<figure><img src="../../.gitbook/assets/post-format-gallery.jpg" alt=""><figcaption><p>A Gallery post, with the slider's arrows</p></figcaption></figure>

In the **Post Gallery** panel:

* **Post Slider Images**: click **Add Images**, choose the slider's images and drag them into order.
* **Include Featured Image**: shows the featured image as the first slide. On by default.

<figure><img src="../../.gitbook/assets/creating-a-blog-post-gallery.png" alt="The Kalium sidebar's Post Gallery panel with three images in Post Slider Images and Include Featured Image on"><figcaption><p>Kalium sidebar -> Post Gallery</p></figcaption></figure>

The slider takes its images from this panel only. A **Gallery** block in the content stays part of the content. To make the slides change on their own, set **Gallery Auto Play** on the layout's **Post Image** element.

#### Quote

<figure><img src="../../.gitbook/assets/post-format-quote.jpg" alt=""><figcaption><p>A Quote post</p></figcaption></figure>

In the **Quote** panel, enter the **Quote** and then its **Author**, which shows once a quote is set. Without a **Quote**, Kalium uses the first **Pullquote** block in the content, or else the first quote, with its citation as the author.

#### Link

A Link post sends readers to another site: its title and image link there in lists, and opening the post's own page redirects there.

In the **Link** panel:

* **Link URL**: where the post leads. Without one, it leads to the first link in its content.
* **Open in New Tab**.

### Settings for one post

The same sidebar holds **Layout**, **Header**, **Footer** and **Custom CSS** panels, which change the container width, spacing, header and footer of this post alone. See [Kalium Sidebar](../../other/kalium-sidebar.md). The sidebar is part of the block editor, so a post edited in the classic editor keeps its saved settings but has no controls for them.

A post can't pick a layout of its own. To lay out one category, one format or a few posts differently, add a view on the [Single Page](single-page.md).

Next, design the pages your posts show on:

{% content-ref url="archive-page.md" %}
[archive-page.md](archive-page.md)
{% endcontent-ref %}
