---
description: >-
  Let visitors like the posts of a custom post type, add the Like Button to its
  layouts, and read or reset the like counts.
---

# Post Likes

Visitors can like a post with one click, and the count shows beside the button. This page covers turning likes on for a post type, the **Like Button** element, how likes are counted, resetting them, and how likes from Kalium 4 carry over.

<figure><img src="../../.gitbook/assets/post-likes-like-button.png" alt="The Like Button element's settings in the dock, showing its Icon and Count settings"><figcaption><p>Like Button settings</p></figcaption></figure>

***

### Turn on likes for a post type

1. Go to **Kalium** -> **Settings** -> **Custom Post Types**.
2. Under the post type's group, for example **Books Post Type**, turn on **Post Likes**.
3. Go to **Appearance** -> **Customize**.
4. Open the post type's section, for example **Books**, then **Single Page**.
5. Add a **Like Button** element to the layout.
6. Click **Publish**.

To show the button on the archive too, open **Archive Page** -> **Post Card** and add a **Like Button** to the card.

**Post Likes** is listed for each post type while its **Manage** switch is on. It starts on only if the post type's own code already supports Kalium's likes. The switch is covered in [Custom Post Types](../../getting-started/theme-settings/custom-post-types.md).

{% hint style="info" %}
**Portfolio items have their own switch.** The portfolio's post types take likes from **Like Feature** in the portfolio's settings, and show the button in the portfolio's own grid. See [Portfolio Page](../portfolio/portfolio-page.md).
{% endhint %}

***

### The Like Button element

The **Like Button** is a post element. It's offered in the **Single Layout** and the **Post Card** of a post type with likes, and nowhere else.

{% tabs %}
{% tab title="Content tab" %}
| Setting | Choices | Default |
| --- | --- | --- |
| **Icon** | **Heart**, **Thumb**, **Star** | **Heart** |
| **Count** | **Always**, **On Hover**, **None** | **Always** |

* **Always** shows the count beside the icon.
* **On Hover** reveals the count when the pointer rests on the button.
* **None** shows the icon alone.
{% endtab %}

{% tab title="Style tab" %}
* **Icon Size** (per device): the size of the icon.
* **Color**: the button's color, with **Normal** and **Hover**.
{% endtab %}
{% endtabs %}

The **Advanced** tab holds the settings every element shares. See [Element Settings](../../builder/element-settings.md).

{% hint style="info" %}
**The button follows the switch.** Turn **Post Likes** off for a post type and its Like Buttons show nothing, though they stay in your layouts. Turn it back on and they show again, with the counts they had.
{% endhint %}

***

### How likes are counted

* A visitor clicks the button to like a post, and clicks it again to take the like back.
* Every Like Button of the same post on the page updates at once.
* A like belongs to the visitor's IP address. Visitors who share one address share one like, and a logged-in user has no like of their own.
* Kalium stores a hash of each address, never the address itself.
* Only published posts that visitors can open can be liked. Drafts and private posts can't.
* With WP Super Cache, the post's cached pages are cleared when someone likes it.

{% hint style="warning" %}
**Changing your WordPress salts resets who liked what.** The counts stay, but every visitor can like each post again, and each new like adds to the count.
{% endhint %}

#### Where to see the counts

The post type's list of posts in the WordPress admin gains a **Likes** column, before the date, with each post's count.

#### The shortcode

`[kalium_ajax_like_button]` prints the Like Button with its count for the current post. Add `id="123"` to show the button of another post. It prints nothing for a post whose post type has no likes. See [Shortcodes](../../other/shortcodes.md).

***

### Reset a post's likes

1. Open the post type's list of posts in the WordPress admin.
2. Hover over the post's row.
3. Click **Reset Likes**.

The post's count drops to 0 at once.

{% hint style="danger" %}
**Reset Likes asks for no confirmation and can't be undone.** It removes every like of that post.
{% endhint %}

**Reset Likes** shows on the posts of a post type with likes, and only to users who can edit the post.

***

### Likes from Kalium 4

Kalium 4 kept likes as a list of IP addresses on each post, which mostly meant portfolio items. When you upgrade, the v5 updater copies each post's likes into Kalium 5's storage as hashes, adding them to any likes made since. Running it again doesn't count a like twice.

* Until the updater runs, the counts read 0.
* The Kalium 4 likes stay on each post, so a return to Kalium 4 finds them as they were.
* The portfolio's **Like Feature** setting keeps its value.

{% content-ref url="../../getting-started/migrating-from-kalium-4-to-5/README.md" %}
[README.md](../../getting-started/migrating-from-kalium-4-to-5/README.md)
{% endcontent-ref %}

***

### For developers

* **Likes for any post type:** add the `kalium-post-likes` post type support. This works for the blog's posts too, which have no switch:

```php
add_action( 'init', function () {
	add_post_type_support( 'post', 'kalium-post-likes' );
} );
```

* **Read a post's likes:** `kalium_get_post_likes( $post_id )` returns `liked`, whether the current visitor liked it, and `count`.
* **Print a button anywhere:** `kalium_like_button( [ 'post_id' => $id, 'display_count' => true ] )`. It's pluggable.
* **React to a like:** listen for the `kaliumPostLike` event on `document`. Its `detail` holds `postId`, `liked` and `count`.
