---
description: >-
  The switches of Kalium -> Settings -> Custom Post Types: which post types are
  listed, and what Manage, the feature switches and the widget areas do.
---

# Custom Post Types Settings

**Kalium** -> **Settings** -> **Custom Post Types** decides which post types Kalium lays out, and which features and widget areas each one has. Settings on this screen save as soon as you change them.

<figure><img src="../../.gitbook/assets/custom-post-types-settings.png" alt="The Custom Post Types settings with Custom Post Types Extension on and the Books post type group showing Manage Books and, in the box under it, Featured Video, Featured Slider, Post Likes, Archive Widget Area and Single Widget Area"><figcaption><p>Kalium -> Settings -> Custom Post Types</p></figcaption></figure>

### The switches

**Custom Post Types Extension** (on by default) turns the whole feature on. Off, every post type listed here uses the blog's layouts.

Each post type then has a group headed with its name, such as **Books Post Type**:

| Switch | Default | What it does |
| --- | --- | --- |
| **Manage Books** (named for the post type) | On | Kalium lays out the post type's archive and single pages with the layouts you build in the Customizer. Off, its pages use the blog's layouts, and the switches below are hidden. |
| **Featured Video** | Off | A post can show a video in place of its featured image. See [Featured Video and Slider](../post-features/featured-video-and-slider.md). |
| **Featured Slider** | Off | A post can show a slider of photos and videos in place of its featured image. Same page. |
| **Post Likes** | Off, unless the post type's own code supports Kalium's likes | Visitors can like a post. See [Post Likes](../post-features/post-likes.md). |
| **Archive Widget Area** | Off | Adds a widget area named after the post type, such as **Books Archive**, to **Appearance** -> **Widgets**. Listed only for a post type with an archive page or a taxonomy. |
| **Single Widget Area** | Off | Adds a widget area for a single post, such as **Single Book**. |

Nothing is deleted when a switch goes off. The layouts, views and widget area settings stay stored and come back when you turn it on again.

Because **Manage** starts on, a plugin you activate gets Kalium's default layouts for its post type without a visit to this screen. Switch it off if you'd rather keep the plugin's own pages.

### Which post types are listed

A post type is listed when all of these are true:

* A plugin or custom code registers it. WordPress's own, such as Posts and Pages, are never listed.
* It has an admin screen and public pages that visitors can open.
* It isn't assigned to Portfolio.
* It isn't one Kalium knows to leave alone: WooCommerce products and orders, page builder templates, forms, sliders, popups, and the post types of events, courses and membership plugins, which lay out their own pages.

If none qualifies, the screen shows **Manage Post Types** with a note that no post types from plugins or custom code are registered.

### Portfolio and custom post types

A post type is managed in one place at a time. Add it under **Portfolio Post Types** and it leaves this list for the portfolio's layouts and options. Remove it there and it comes back, with the settings it had here. While **Portfolio Extension** is off, the post types assigned to Portfolio are listed here. See [Portfolio Post Types](../portfolio/portfolio-post-types.md).

### For developers

* To leave a post type out, add its name to the `kalium_ignored_custom_post_types` filter. A `*` stands for any run of letters, digits, hyphens or underscores, as in `my_plugin_*`.
* The `kalium_supported_post_types` filter receives the final list of post types Kalium lays out.
* To register a post type yourself, call `kalium()->post_type_manager->register( 'book', [ 'label' => 'Library' ] )` on `init` before priority 999. It keeps your arguments and has no group on this screen.
