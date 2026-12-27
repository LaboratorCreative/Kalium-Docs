---
description: >-
  Let visitors like a post with one click: turn likes on for a post type, add
  the Like Button to its layouts, and see or reset the counts.
---

# Post Likes

Visitors like a post with one click on a heart, and the count shows beside it. Likes are turned on per post type: a custom post type with its **Post Likes** switch, a portfolio with **Like Feature** in the portfolio's settings (see [Portfolio Page](../portfolio/portfolio-page.md)). Blog posts have no switch and take likes from code, shown at the end of this page.

### Turn on likes for a custom post type

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, such as **Books Post Type**, turn on **Post Likes**.
3. Go to **Appearance** -> **Customize** and open the post type's section, then **Single Page**.
4. Add a **Like Button** element to the layout.
5. Click **Publish**.

To show the button on the archive too, open **Archive Page** -> **Post Card** and add a **Like Button** to the card.

Turn the switch off later and the Like Buttons show nothing, though they stay in your layouts. Turn it back on and they return with the counts they had.

### The Like Button

The element is offered in the single layout and the post card of a post type with likes.

<figure><img src="../../.gitbook/assets/post-likes-like-button.png" alt="The Like Button element's settings in the dock, showing its Icon and Count settings"><figcaption><p>Like Button settings</p></figcaption></figure>

* **Icon**: **Heart** (the default), **Thumb** or **Star**.
* **Animation**: what plays when a visitor likes the post. **Sparkles** (the default), **Ring**, **Confetti**, **Floating Icons**, **Heartbeat** or **None**. Visitors whose device asks for reduced motion see none.
* **Count**: **Always** (the default) keeps the count in view, **On Hover** shows it in place of the icon after half a second under the pointer, and **None** shows the icon alone. On a touch screen, **On Hover** shows the count for a moment after a tap.
* **Count Position** (shown while **Count** is **Always**): **After** (the default), **Before**, **Above** or **Below** the icon, or **Badge**, a small label on its corner.

The **Style** tab has three sections.

**Icon**

* **Icon Size**, per device.
* **Color**: **Normal**, **Hover** and **Liked**, the color of a post the visitor has liked.
* **Animation Color**: the icon's color unless you pick one. Not shown for **Heartbeat** and **None**, which have nothing to color.

**Shape**

* **Shape**: **None** (the default), **Circle** or **Square**, with a **Radius** for the square.
* **Around**: **Icon**, or **Icon and Count** to put both in one pill. Shown while the count stands beside, above or below the icon.
* **Padding**, per device: the space between the shape and what it holds.
* **Fill**: **Solid** for a background, **Outline** for a ring, or **Both**.
* **Background** and **Outline Color**: **Normal**, **Hover** and **Liked**.
* **Outline Width**.

**Count**

* **Typography**.
* **Color**: **Normal**, **Hover** and **Liked**.
* **Background** (with **Badge**): the site's accent color unless you pick one. The number turns white or black to stay readable on it.
* **Gap**: the space between the count and the icon.

The shortcode `[kalium_ajax_like_button]` prints the same button for the current post. Add `id="123"` for another post. See [Shortcodes](../../other/shortcodes.md).

### How likes are counted

* A click likes the post, and a second click takes the like back.
* A like belongs to the visitor's IP address. Visitors who share one address share one like, and logging in makes no difference.
* Kalium stores a hash of each address, never the address itself.
* Only published posts that visitors can open can be liked.
* Changing your WordPress salts resets who liked what. The counts stay, but every visitor can like each post again.

### See and reset the counts

The post type's list of posts in the WordPress admin has a **Likes** column, before the date.

To reset a post's likes, hover over its row in that list and click **Reset Likes**. The count drops to 0 at once.

{% hint style="warning" %}
Screenshot needed: open the posts list of a post type with likes in the WordPress admin and hover over a row that has likes. Show: the Likes column with counts, and the Reset Likes link under the hovered row's title. Crop to the list table. Caption: "The Likes column and Reset Likes".
{% endhint %}

{% hint style="danger" %}
**Reset Likes** asks for no confirmation and can't be undone.
{% endhint %}

### For developers

* To give any post type likes, add the `kalium-post-likes` post type support. This is how blog posts get them:

```php
add_action( 'init', function () {
	add_post_type_support( 'post', 'kalium-post-likes' );
} );
```

* `kalium_get_post_likes( $post_id )` returns `liked`, whether the current visitor liked the post, and `count`.
* `kalium_like_button( [ 'post_id' => $id, 'display_count' => true ] )` prints a button anywhere. It's pluggable.
* A like fires the `kaliumPostLike` event on `document`. Its `detail` holds `postId`, `liked` and `count`.
