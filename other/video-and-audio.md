---
description: >-
  Which player Kalium uses for video and audio, and how autoplay, repeat and
  YouTube behave.
---

# Video and Audio

Kalium replaces WordPress's plain media player with a themed one, so video and audio match the rest of your site.

The settings are at **Appearance** -> **Customize** -> **General** -> **Media**, and they apply to every video and audio on your site at once.

<figure><img src="../.gitbook/assets/video-audio.jpg" alt="" width="349"><figcaption></figcaption></figure>

***

### Media Player

**Video.js**\
Kalium's themed player. This is the default, and it's what makes video match your site's styling. It is loaded on demand, only where the page holds a video or audio element, so it costs nothing on pages without one.

**Browser Native**\
The player built into the visitor's browser. It differs from browser to browser, but it is the lightest option.

Stay on **Video.js** unless you have a reason not to.

***

### Player Skin

Only appears when **Media Player** is Video.js.

**Minimal**\
A clean, understated set of controls. This is the default.

**Standard**\
The fuller control bar.

***

### Autoplay Videos

**Disable**\
Videos wait for the visitor to press play. This is the default, and the safest.

**Always**\
Videos start on page load.

**When Visible on Viewport**\
Videos start when they scroll into view. This is the one to use if you want autoplay at all.

{% hint style="warning" %}
**Browsers block autoplay with sound.** Kalium mutes an autoplaying video for you so the browser lets it start. Audio is never muted, since muted audio would play in silence. TODO(verify): whether a video autoplayed by the site-wide **When Visible on Viewport** setting is muted too; the theme mutes **Always** and the `autoplay` attribute.

**Always** frequently doesn't work as expected, because a browser may decline to play a video the visitor hasn't scrolled to yet. **When Visible on Viewport** is far more reliable.
{% endhint %}

***

### Auto Repeat

Restarts video or audio from the beginning when it finishes.

It suits a short background clip, and is irritating for anything with sound.

***

### Default YouTube Player

Only appears when **Media Player** is Video.js.

**On**\
YouTube videos use YouTube's own player, with its branding and suggested videos at the end.

**Off**\
YouTube videos use Kalium's player, matching everything else on your site.

***

### Overriding these on one video

The site-wide settings apply everywhere, but an attribute on an individual shortcode always wins. So you can autoplay one video without autoplaying all of them:

```
[video src="film.mp4" autoplay="on-viewport" playsinline="yes"]
```

Kalium adds several attributes WordPress doesn't have, including `playsinline` (play inline on iPhone rather than going fullscreen), `object_fit`, and `poster` on audio.

{% content-ref url="shortcodes.md" %}
[shortcodes.md](shortcodes.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>Every video on my site autoplays</summary>

That's **Autoplay Videos** here, not the individual videos.

</details>

<details>

<summary>A featured video ignores Autoplay Videos and Auto Repeat</summary>

Expected. The **Playback** of a custom post type's **Featured Video** decides when it starts and whether it repeats. See [Featured Video](../post-types/custom-post-types/featured-video.md). For the videos in a product's gallery, **Video Playback** decides. See [Product Videos](../post-types/woocommerce/general-settings/product-videos.md).

</details>

<details>

<summary>A video won't autoplay</summary>

Browsers block audible autoplay. Kalium mutes an autoplaying video so it can start, unless the shortcode sets a `muted` attribute of its own. Audio with sound may not autoplay at all. Prefer **When Visible on Viewport**.

</details>

<details>

<summary>The video looks different in the editor than on the site</summary>

Expected. Kalium deliberately leaves the editor's media preview alone, so you see the plain player there and the themed one on your site. Check the front end.

</details>

<details>

<summary>My audio player is tiny</summary>

Without a poster image, audio defaults to a narrow bar. Give it a `width`, or a `poster`.

</details>

<details>

<summary>Videos are slow to load</summary>

Host long videos on YouTube or Vimeo rather than uploading them to your site. Self-hosted video is the heaviest thing most sites serve.

</details>

{% content-ref url="performance.md" %}
[performance.md](performance.md)
{% endcontent-ref %}
