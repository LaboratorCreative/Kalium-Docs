---
description: Writing a post, the post formats Kalium shows, and the settings a post has in the Kalium sidebar.
---

# Creating a Blog Post

This page covers writing a post, the post formats Kalium shows and the media each one uses, and the settings a post has in the Kalium sidebar of the block editor.

### Create a post

1. Go to **Posts** -> **Add New Post**.
2. Enter a title.
3. Write the post's content.
4. In the editor's **Post** sidebar, click **Set featured image** and choose an image.
5. Optional: set the post's **Format**.
6. Assign at least one category.
7. Add tags, if you use them.
8. Click **Publish**.

<figure><img src="../../.gitbook/assets/creating-a-blog-post-sidebar.png" alt="The Post sidebar of a new post, with Set featured image marked 1, Format marked 2, Categories marked 3 and Tags marked 4"><figcaption><p>Posts -> Add New Post</p></figcaption></figure>

How the post looks is set by the blog's **Single Page** layout, not by the post. See [Single Page](single-page.md).

***

### Blog post formats

Kalium supports these formats:

* [Standard](creating-a-blog-post.md#standard-and-image)
* [Image](creating-a-blog-post.md#standard-and-image)
* [Video](creating-a-blog-post.md#video)
* [Audio](creating-a-blog-post.md#audio)
* [Gallery](creating-a-blog-post.md#gallery)
* [Quote](creating-a-blog-post.md#quote)
* [Link](creating-a-blog-post.md#link)

To set a post's format:

1. Open the post in the editor.
2. In the **Post** sidebar, click the value beside **Format**.
3. Choose the format.
4. Click **Save** or **Update**.

A video, audio, gallery or quote post shows its media or quote where the featured image would be. That happens wherever a **Post Image** element has **Post Format Content** on. It's on in every **Single Page** template. In a post card, it depends on the card's **Post Image**. See [Post Card](post-card.md).

Once a format is picked, the Kalium sidebar shows that format's panel, if it has one: **Video**, **Audio**, **Post Gallery**, **Quote** or **Link**. A value you set there comes first. Left empty, Kalium looks in the post's content.

#### Standard and Image

The post shows its featured image. The **Image** format shows the same, and changes only the icon the **Post Format Icon** shows in a card.

#### Video

<figure><img src="../../.gitbook/assets/post-format-video.jpg" alt=""><figcaption><p>A Video post on its single page</p></figcaption></figure>

1. Set the post's **Format** to **Video**.
2. Open the Kalium sidebar's **Video** panel.
3. Click **Select Video** and choose a video file, or leave **Video File** empty and add the video to the content.
4. Optional: set **Video Resolution** and turn on **Auto Play Video**.
5. Click **Update**.

* **Video File**: a video from the Media Library. It's shown in place of a video in the content.
* **Video Resolution**: the video's aspect ratio, as `16:9`, or its size, as `300x240`. `16:9` by default.
* **Auto Play Video**: starts playing when the post opens. It has no effect in cards.

Without a **Video File**, Kalium uses the first video in the content: a **Video** block, an **Embed** block with a YouTube or Vimeo link, a `[video]` shortcode, or a link to a video file. The featured image becomes the video's poster. On the post's own page, the video is taken out of the content, so it shows once.

#### Audio

<figure><img src="../../.gitbook/assets/post-format-audio.jpg" alt=""><figcaption><p>An Audio post on its single page</p></figcaption></figure>

1. Set the post's **Format** to **Audio**.
2. Open the Kalium sidebar's **Audio** panel.
3. Click **Select Audio** and choose an audio file, or leave **Audio File** empty and add the audio to the content.
4. Optional: turn on **Auto Play Audio**.
5. Click **Update**.

* **Audio File**: an audio file from the Media Library. It's shown in place of audio in the content.
* **Auto Play Audio**: starts playing when the post opens. It has no effect in cards.

Without an **Audio File**, Kalium uses the first audio in the content: an **Audio** block, an `[audio]` shortcode, or a link to an audio file. On the post's own page, the audio is taken out of the content, so it shows once.

#### Gallery

<figure><img src="../../.gitbook/assets/post-format-gallery.jpg" alt=""><figcaption><p>A Gallery post, with the slider's arrows</p></figcaption></figure>

1. Set the post's **Format** to **Gallery**.
2. Open the Kalium sidebar's **Post Gallery** panel.
3. Click **Add Images** and choose the slider's images.
4. Drag the images into the order you want.
5. Click **Update**.

* **Post Slider Images**: the images of the slider.
* **Include Featured Image**: shows the featured image as the first slide. On by default.

The slider takes its images from **Post Slider Images** only. A **Gallery** block in the content stays part of the content. To make the slides change on their own, set **Gallery Auto Play** on the layout's **Post Image** element.

<figure><img src="../../.gitbook/assets/creating-a-blog-post-gallery.png" alt="The Kalium sidebar's Post Gallery panel with three images in Post Slider Images and Include Featured Image on"><figcaption><p>Kalium sidebar -> Post Gallery</p></figcaption></figure>

#### Quote

<figure><img src="../../.gitbook/assets/post-format-quote.jpg" alt=""><figcaption><p>A Quote post</p></figcaption></figure>

1. Set the post's **Format** to **Quote**.
2. Open the Kalium sidebar's **Quote** panel.
3. Enter the **Quote**.
4. Enter its **Author**.
5. Click **Update**.

* **Quote**: shown in place of a quote in the content.
* **Author**: the quote's author. Shown once a quote is set.

Without a **Quote**, Kalium uses the first **Pullquote** block in the content, or else the first quote in the content, with its citation as the author.

#### Link

A Link post sends readers to another site.

1. Set the post's **Format** to **Link**.
2. Open the Kalium sidebar's **Link** panel.
3. Enter the **Link URL**.
4. Optional: turn on **Open in New Tab**.
5. Click **Update**.

* **Link URL**: where the post leads. Without one, the post leads to the first link in its content.
* **Open in New Tab**: opens the link in a new tab, wherever the post is linked.

The post's title and image link to that URL in lists, and opening the post's own page redirects there.

***

### Post settings in the Kalium sidebar

Each post has a **Kalium** sidebar in the block editor, with settings for that post alone. To open it, click the Kalium icon in the editor's top bar, or choose it from the editor's options menu (⋮).

<figure><img src="../../.gitbook/assets/creating-a-blog-post-video.png" alt="The block editor with the Kalium sidebar open on a Video post, showing the Layout, Header, Footer and Custom CSS panels and the open Video panel"><figcaption><p>Kalium sidebar on a Video post</p></figcaption></figure>

A post has these panels:

| Panel | Settings |
| --- | --- |
| **Layout** | **Custom Container Width**, which reveals **Container Width** (**Full Width**, **L**, **M**, **S** or **Custom**) and **Max Container Width**. **Custom Block Spacing**, which reveals **Block Spacing** (**No Spacing** to **XX Large**, or **Custom**) and **Custom Spacing**. |
| **Header** | **Header** (**Inherit**, **Show** or **Hide**), **Transparent Header** with its **Spacing**, **Sticky Header**, and **Custom Logo**, **Logo Width**, **Sticky Logo** and **Sticky Logo Width**. |
| **Footer** | **Footer**: **Inherit**, **Show** or **Hide**. |
| **Custom CSS** | **Custom CSS**: CSS for this post alone, without style tags. |
| **Video**, **Audio**, **Post Gallery**, **Quote** or **Link** | The settings of the post's format, described above. Only the panel of the current format shows. |

{% content-ref url="../../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../../other/kalium-sidebar.md)
{% endcontent-ref %}

{% hint style="info" %}
The Kalium sidebar is part of the block editor. A post edited in the classic editor keeps its saved settings, but has no controls for them.
{% endhint %}

#### Give one post a different layout

A post has no layout settings of its own. To lay out some posts differently, for example a category, a format or a single post, add a single view with Display Conditions that match them. See [Single views](single-page.md#single-views).

#### Parameters and Options

Kalium adds no fields of its own to **Parameters and Options** on a blog post, unless a developer has turned on the legacy page heading, which adds its own fields there. Every post setting is in the Kalium sidebar. See [Parameters and Options](../../other/parameters-and-options.md).
