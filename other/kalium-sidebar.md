---
description: >-
  The block editor's Kalium sidebar, where one post, page or portfolio item
  sets its own layout, header, footer, CSS, post format content and featured
  video or slider.
---

# Kalium Sidebar

The **Kalium** sidebar holds the settings of the one post, page or portfolio item you're editing: its container width, its header and footer, its own CSS.

<figure><img src="../.gitbook/assets/kalium-sidebar-open.png" alt="The block editor on a page, with the Kalium icon in the top bar marked 1 and the Layout panel of the open Kalium sidebar marked 2, above the Header, Footer and Custom CSS panels"><figcaption><p>The Kalium sidebar</p></figcaption></figure>

### Open it

1. Open the post, page or portfolio item in the block editor.
2. Click the **Kalium** icon in the editor's top bar.
3. Open a panel, for example **Layout**, and change its settings.
4. Save the post or page.

If the icon isn't in the top bar, open the editor's options menu (⋮) and choose **Kalium**. The star beside the sidebar's title (**Pin to toolbar**) puts the icon back.

The settings are saved with the post, and the editor's **Undo** and **Redo** reach them too.

### Which panels show

| Content | Panels |
| --- | --- |
| Posts | **Layout**, **Header**, **Footer**, **Custom CSS**, and the panel of the post's format |
| Pages | **Layout**, **Header**, **Footer**, **Custom CSS** |
| Portfolio items, and every post type assigned to the portfolio | **Layout**, **Header**, **Footer**, **Custom CSS** |
| Custom post types | **Layout**, when the post type supports custom fields and is shown in the REST API. **Featured Video** and **Featured Slider**, while each is on for the post type |
| Products | None. WooCommerce edits products in the classic editor, which has no Kalium sidebar |

The sidebar belongs to the block editor. A post edited in the classic editor, or in a page builder's own editor, shows no controls for these settings, but the values it has saved still apply. The same goes for a product.

### Inherit

A setting on **Inherit** follows the site: what you set in **Appearance** -> **Customize** applies to this page too. Any other choice applies to this page whatever the site says. A switch that's off, such as **Custom Container Width**, and a field left empty, such as **Custom Logo**, follow the site the same way.

A new post starts with everything on **Inherit**, off or empty, so it looks like the rest of the site until you change something.

### Layout

The page's own container width and block spacing, in place of the site's from [Layout](../styling/layout.md). The block editor shows the width too.

1. Open the post or page in the block editor.
2. Open the **Kalium** sidebar.
3. Open the **Layout** panel.
4. Turn on **Custom Container Width**.
5. Pick a **Container Width**.
6. Optional: turn on **Custom Block Spacing** and pick a **Block Spacing**.
7. Save the post or page.

<figure><img src="../.gitbook/assets/layout-kalium-sidebar.png" alt="The block editor's Kalium sidebar with the Layout panel open: Custom Container Width on, marked 4, the Container Width bar, marked 5, and Custom Block Spacing on, marked 6, with Block Spacing"><figcaption><p>Kalium sidebar -> Layout</p></figcaption></figure>

| Setting | What it does |
| --- | --- |
| **Custom Container Width** | Gives this page its own container width. Off by default |
| **Container Width** | **Full Width**, **L**, **M**, **S** or **Custom**. Hover a size to see its width. Starts on **L** |
| **Max Container Width** | For **Custom**: the content's maximum width, from 600 to 2600 pixels |
| **Custom Block Spacing** | Gives this page its own space between blocks. Off by default |
| **Block Spacing** | **No Spacing**, **XX Small**, **X Small**, **Small**, **Medium**, **Large**, **X Large**, **XX Large** or **Custom**. Starts on **Medium** |
| **Custom Spacing** | For **Custom**: the space, per device, in the unit you choose |

### Header

| Setting | What it does |
| --- | --- |
| **Header** | **Inherit**, **Show** or **Hide**. **Hide** removes the header from this page and hides the rest of the panel. **Show** shows the **Global Header** here even while it's switched off |
| **Transparent Header** | **Inherit**, **On** or **Off**. **On** lays the header over the content |
| **Spacing** | For a transparent header that's **On**: the space above the content in pixels, in place of the header's own. Empty, the header's own applies, and `0` removes it |
| **Sticky Header** | **Inherit**, **On** or **Off** |
| **Custom Logo** | Click **Select Logo** to give this page its own logo |
| **Dark Mode Logo** | Once a **Custom Logo** is picked, while [Dark Mode](../styling/dark-mode.md#use-another-logo-in-dark-mode) is on: its version for dark mode |
| **Logo Width** | Once a **Custom Logo** is picked: its width in pixels, per device |
| **Sticky Logo** | The logo shown once the header sticks. Hidden while **Sticky Header** is **Off** |
| **Dark Mode Sticky Logo** | Once a **Sticky Logo** is picked, while Dark Mode is on: its version for dark mode |
| **Sticky Logo Width** | Once a **Sticky Logo** is picked: its width in pixels once the header sticks |

[Header Settings for One Page](../general/header/in-page-options.md) explains how each one combines with the header's own settings.

### Footer

**Footer** is **Inherit**, **Show** or **Hide**.

* **Hide** removes the footer from this page. A footer you placed with a template part still shows.
* **Show** shows the **Global Footer** here even while it's switched off. A footer you added whose Display Conditions match the page still takes its place.

### Custom CSS

CSS for this page alone. Write the CSS itself, without `<style>` tags, which are removed when you save. The panel starts closed.

Write `{{ID}}` where you need the page's ID, for example in `.postid-{{ID}}` or `.page-id-{{ID}}`. For CSS that applies to more than one page, see [Adding Custom Code](custom-code.md).

### Post format panels

A post shows one more panel, for its format. Change the post's **Format** in the editor's settings sidebar and the panel changes with it.

| Panel | Format | Settings |
| --- | --- | --- |
| **Video** | Video | **Video File** (**Select Video**), **Video Resolution**, **Auto Play Video** |
| **Audio** | Audio | **Audio File** (**Select Audio**), **Auto Play Audio** |
| **Post Gallery** | Gallery | **Post Slider Images** (**Add Images**), **Include Featured Image** |
| **Quote** | Quote | **Quote**, **Author** |
| **Link** | Link | **Link URL**, **Open in New Tab** |

A standard post shows no format panel. See [Creating a Blog Post](../post-types/blog/creating-a-blog-post.md).

{% hint style="warning" %}
Screenshot needed: edit a blog post, set its Format to Video, open the Kalium sidebar and expand the Video panel. Show: the sidebar with the Video panel open (Video File, Video Resolution, Auto Play Video) under the other panels. Crop out the post's content. Caption: "The Video panel of a post in the Video format".
{% endhint %}

### Featured Video and Featured Slider

A custom post type with **Featured Video** on shows a **Featured Video** panel (**Video**, **Poster** and **Aspect Ratio**), and with **Featured Slider** on, a **Featured Slider** panel (**Slides** and **Include Featured Image**). You turn the two on per post type in **Kalium** -> **Settings** -> **Custom Post Types**. See [Featured Video and Slider](../post-types/post-features/featured-video-and-slider.md).

### Where the settings apply

* On the post or page itself. In a list of posts, a card shows only the format content and the featured video or slider, through its **Post Image** element.
* The settings of the page set as your posts page apply to the blog's main page, and those of the WooCommerce Shop page to the shop and its product category and tag pages.
* With WPML, a translation takes the original's values. Change them on the original, since a change made on a translation is replaced when it's saved.

Portfolio items have one more place for their settings, the box below the editor:

{% content-ref url="parameters-and-options.md" %}
[parameters-and-options.md](parameters-and-options.md)
{% endcontent-ref %}
