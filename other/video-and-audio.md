---
description: >-
  The player Kalium gives the video and audio in your content, and its
  autoplay, repeat and YouTube settings.
---

# Video and Audio

Kalium plays the video and audio in your content in a player of its own, styled to match the site. The settings are in **Appearance** -> **Customize** -> **General** -> **Media**.

<figure><img src="../.gitbook/assets/video-audio.jpg" alt="" width="349"><figcaption></figcaption></figure>

### What the settings reach

They apply to video and audio added with WordPress's `[video]` and `[audio]` shortcodes, which is also what the classic editor inserts.

* The block editor's **Video**, **Audio** and **Embed** blocks print players of their own, and these settings don't change them.
* A featured video follows its own **Playback** setting, and the videos of a product's gallery follow **Video Playback**. See [Featured Video and Slider](../post-types/post-features/featured-video-and-slider.md) and [Product Videos](../post-types/woocommerce/general-settings/product-videos.md).
* A video opened in the [lightbox](lightbox.md) follows the lightbox's own **Autoplay Videos**.

### Media settings

* **Media Player**: **Video.js** (the default), Kalium's styled player, or **Browser Native**, the player built into each visitor's browser. Video.js loads only on pages that hold a video or audio.
* **Player Skin** (shown for **Video.js**): **Minimal** (the default) or **Standard**.
* **Autoplay Videos**: **Disable**, **Always** or **When Visible on Viewport**. Nothing autoplays until you pick one of the last two.
* **Auto Repeat**: starts a video or audio again when it ends.
* **Default YouTube Player** (shown for **Video.js**): plays YouTube videos in YouTube's own player. Off by default, so they play in Kalium's. Vimeo videos always play in Vimeo's own player.

{% hint style="warning" %}
Screenshot needed: one self-hosted video on a page, captured with Player Skin on Minimal and again on Standard, the controls visible in both, composed side by side. Show: the two players, labeled. Crop out the rest of the page. Caption: "The Minimal and Standard player skins".
{% endhint %}

### Autoplay and sound

Browsers refuse to start a video that has sound before the visitor has touched the page.

* **Always** starts every video when the page loads. Kalium mutes these videos so the browser lets them start. Audio is never muted, so a browser may hold it back.
* **When Visible on Viewport** is meant to start a video as it scrolls into view. Kalium doesn't mute these videos, so a browser may refuse to start them.

### One video at a time

An attribute on a shortcode overrides the site-wide setting for that one player. This video autoplays, muted, while the rest of the site stays on **Disable**:

```
[video src="film.mp4" autoplay="on" playsinline="yes"]
```

In the classic editor, the preview keeps WordPress's plain player. Kalium's player shows on the site.

[Shortcodes](shortcodes.md) lists the attributes Kalium adds to `[video]` and `[audio]`, such as `playsinline`, `object_fit` and a `poster` for audio.
