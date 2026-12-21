---
description: >-
  Choose which post types from plugins or custom code get Kalium's archive and
  single layouts, widget areas and features: likes, featured videos and
  featured sliders.
---

# Custom Post Types

This page covers the Custom Post Types section of the Kalium settings: which post types it lists, the switches each one gets, and how it shares post types with Portfolio. Designing the layouts themselves is covered in [Custom Post Types](../../post-types/custom-post-types/README.md) under Post Types.

<figure><img src="../../.gitbook/assets/custom-post-types-settings.png" alt="The Custom Post Types settings with Custom Post Types Extension on and the Books post type group showing Manage Books and, in the box under it, Featured Video, Featured Slider, Post Likes, Archive Widget Area and Single Widget Area"><figcaption><p>Kalium -> Settings -> Custom Post Types</p></figcaption></figure>

***

### Where to find it

Go to **Kalium** -> **Settings** -> **Custom Post Types**. Changes save as soon as you make them.

***

### Custom Post Types Extension

**On by default.**

Lets you design the archive and single pages of custom post types. Turn it off and every post type listed here goes back to the blog's layouts. Nothing is deleted: the layouts you built stay stored and come back when you turn it on again.

***

### Which post types are listed

A post type appears here when all of these are true:

* A plugin or custom code registers it. WordPress's own post types, such as Posts and Pages, are never listed.
* It has an admin screen and public pages that visitors can open.
* It isn't assigned to Portfolio (see [Portfolio and Custom Post Types](#portfolio-and-custom-post-types) below).
* It isn't a post type Kalium knows to leave alone. That covers WooCommerce products and orders, page builder templates (Elementor, WPBakery and others), forms, sliders, popups, events, courses and membership plugins, which lay out their own pages.

If no post type qualifies, the section shows **Manage Post Types** with a note that no post types from plugins or custom code are registered on the site.

{% hint style="info" %}
**A post type is laid out as soon as it qualifies.** Its switches start on, so a plugin you activate gets Kalium's default layouts for its post type without a visit to this screen. Switch it off here if you'd rather keep the plugin's own pages.
{% endhint %}

***

### Settings for each post type

Each post type gets a group headed with its name, for example **Projects Post Type**.

#### Manage

**On by default.** Named for the post type, for example **Manage Projects**.

Kalium renders the post type's archive and single pages with layouts you build in **Appearance** -> **Customize** -> **Content**, under the post type's name. For a post type with neither archive pages nor taxonomies, only the single page.

Off, the post type stays registered and keeps its posts, and its pages use the blog's layouts. The switches below sit in a box under it and are hidden while it's off.

#### Featured Video

**Off by default.**

Shows a video in place of the featured image, on single posts and post cards. It adds a **Featured Video** panel to the post's Kalium sidebar and a **Featured Video** part to the **Post Image** of the single layout and the post card. See [Featured Video](../../post-types/custom-post-types/featured-video.md).

#### Featured Slider

**Off by default.**

Shows a slider of photos and videos in place of the featured image, on single posts and post cards. It adds a **Featured Slider** panel to the post's Kalium sidebar and a **Featured Slider** part to the **Post Image** of the single layout and the post card. See [Featured Slider](../../post-types/custom-post-types/featured-slider.md).

Either one also gives the post type custom fields, which the Kalium sidebar needs.

#### Post Likes

Lets visitors like a post. It adds a **Like Button** element for the single layout and the post card, and a **Likes** column in the post type's list of posts.

It starts on only if the post type's own code already supports Kalium's post likes. Otherwise it starts off.

#### Archive Widget Area

**Off by default.** Shown only for post types that have archive pages or taxonomies.

Adds a widget area named after the post type, for example **Projects Archive**, to **Appearance** -> **Widgets**. Place it in the archive layout with a **Widget Area** element.

#### Single Widget Area

**Off by default.**

Adds a widget area named for a single post, for example **Single Project**, to **Appearance** -> **Widgets**. Place it in the single layout with a **Widget Area** element.

***

### Portfolio and Custom Post Types

A post type is managed in one place at a time.

* **Assigned to Portfolio:** when you add a post type under **Portfolio Post Types** in [Portfolio](portfolio.md), it leaves this list and uses the portfolio module's layouts and options instead.
* **Removed from Portfolio:** it comes back to this list.
* **Portfolio Extension off:** the post types assigned to Portfolio are listed here, if they otherwise qualify, while the extension stays off.

The settings you made here for a post type are kept while it's away, and apply again when it returns.

***

### Designing the layouts

{% content-ref url="../../post-types/custom-post-types/README.md" %}
[README.md](../../post-types/custom-post-types/README.md)
{% endcontent-ref %}
