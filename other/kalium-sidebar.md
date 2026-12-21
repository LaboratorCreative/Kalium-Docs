---
description: >-
  The block editor's Kalium sidebar, where one post, page or portfolio item
  sets its own layout, header, footer, CSS, post format content and featured
  video or slider.
---

# Kalium Sidebar

The **Kalium** sidebar is a panel in the block editor that holds settings for the post, page or portfolio item you're editing, and for nothing else. This page covers how to open it, its panels and every setting in them, which post types get which panels, and what **Inherit** means.

***

### Open the Kalium sidebar

1. Open the post, page or portfolio item in the block editor.
2. Click the **Kalium** icon in the editor's top bar.
3. Open the panel you need, for example **Layout**.
4. Change the settings.
5. Save the post or page.

If the icon isn't in the top bar, open the editor's options menu (⋮) and choose **Kalium**. To put the icon back, click the star beside the sidebar's title (**Pin to toolbar**).

<figure><img src="../.gitbook/assets/kalium-sidebar-open.png" alt="The block editor on a page, with the Kalium icon in the top bar marked 1 and the Layout panel of the open Kalium sidebar marked 2, above the Header, Footer and Custom CSS panels"><figcaption><p>The Kalium sidebar</p></figcaption></figure>

The settings are saved with the post when you click **Save** or **Update**, and **Undo** and **Redo** in the editor reach them too.

{% hint style="info" %}
The sidebar is part of the block editor. A post edited in the classic editor, or in a page builder's own editor, keeps the settings it has saved and still applies them, but shows no controls for them.
{% endhint %}

***

### Which panels a post type gets

| Content | Panels |
| --- | --- |
| **Posts** | **Layout**, **Header**, **Footer**, **Custom CSS**, and the panel of the post's format: **Video**, **Audio**, **Post Gallery**, **Quote** or **Link** |
| **Pages** | **Layout**, **Header**, **Footer**, **Custom CSS** |
| **Portfolio items**, and every post type assigned to the portfolio | **Layout**, **Header**, **Footer**, **Custom CSS** |
| **Products** | **Layout**, **Header**, **Footer**, **Custom CSS** are registered for products. See the note below. |
| **Custom post types** | **Layout**, when the post type supports custom fields and is shown in the REST API. **Featured Video** and **Featured Slider**, while each is on for the post type |

The panels show in this order: **Featured Video**, **Featured Slider**, **Layout**, **Header**, **Footer**, **Custom CSS**, then the format panel. **Custom CSS** starts closed.

TODO(verify): whether the product edit screen shows these panels. The code registers them for products, but WooCommerce edits products in the classic editor, which has no Kalium sidebar (conflict C4). A product keeps any values it has saved.

A custom post type comes from a plugin or your own code. Most post type plugins offer custom fields and the REST API as options. Turning on **Featured Video** or **Featured Slider** for a post type, in **Kalium** -> **Settings** -> **Custom Post Types**, gives it custom fields. See [Custom Post Types](../post-types/custom-post-types/README.md).

***

### What Inherit means

A setting on **Inherit** follows the site: what you set in **Appearance** -> **Customize** applies to this page too. Pick another choice and this page goes its own way, whatever the site setting says. Switch back to **Inherit** to follow the site again.

The same goes for a switch that is off, such as **Custom Container Width**, and for a field you leave empty, such as **Custom Logo**. A new post starts on **Inherit** in the **Header** and **Footer** panels, with the **Layout** switches off and **Custom CSS** empty, so it looks like the rest of the site until you change something.

***

### Layout

The page's own container width and the space between its blocks. These are the settings of **Appearance** -> **Customize** -> **Styling** -> **Layout**, for this page alone.

**Custom Container Width**\
Sets a container width for this page alone. The two settings below show while it's on.

**Container Width**\
**Full Width**, **L**, **M**, **S** or **Custom**. Hover a size to see its width. It starts on **L**.

**Max Container Width**\
Shown for **Custom**. The maximum content width in pixels, from 600 to 2600.

**Custom Block Spacing**\
Sets the space between blocks for this page alone.

**Block Spacing**\
Shown while **Custom Block Spacing** is on. **No Spacing**, **XX Small**, **X Small**, **Small**, **Medium**, **Large**, **X Large**, **XX Large** or **Custom**. It starts on **Medium**.

**Custom Spacing**\
Shown for **Custom**. The space per device, in the unit you choose.

The page's container width replaces the site's on that page, and the block editor shows it too. See [Layout](../styling/layout.md) and [Pages](../post-types/pages.md).

***

### Header

**Header**\
**Inherit**, **Show** or **Hide**. **Hide** removes the header from this page and hides the other settings in the panel. **Show** shows the **Global Header** on this page even while it's switched off.

**Transparent Header**\
**Inherit**, **On** or **Off**. **On** lays the header over the content on this page. **Off** keeps it from being transparent here.

**Spacing**\
Shown when **Transparent Header** is **On**. The space above the content in pixels, in place of the header's own. Left empty, the header's own applies. `0` removes it.

**Sticky Header**\
**Inherit**, **On** or **Off**. **On** makes the header stick on this page. **Off** keeps it from sticking.

**Custom Logo**\
Click **Select Logo** to give this page its own logo.

**Logo Width**\
Shown once you pick a **Custom Logo**. The logo's width in pixels, per device.

**Sticky Logo**\
The logo shown once the header sticks. Hidden while **Sticky Header** is **Off**.

**Sticky Logo Width**\
Shown once you pick a **Sticky Logo**. Its width in pixels once the header sticks.

Each setting, and how it combines with the header's own, is covered on [In-Page Options](../general/header/in-page-options.md).

***

### Footer

**Footer**\
**Inherit**, **Show** or **Hide**.

* **Hide** removes the footer from this page. A footer you placed with a template part still shows.
* **Show** shows the **Global Footer** on this page even while it's switched off. A footer you added whose Display Conditions match the page still takes its place.

See [Footer](../general/footer/README.md).

***

### Custom CSS

**Custom CSS**\
CSS for this page alone. Write the CSS itself, without `<style>` tags. Any tags are removed when you save.

Write `{{ID}}` where you need the page's ID, for example in `.postid-{{ID}}` or `.page-id-{{ID}}`. It's replaced with the ID when the page shows.

For CSS that applies to the whole site, or to more than one page, see [Adding Custom Code](custom-code.md).

***

### Featured Video and Featured Slider

The posts of a custom post type with **Featured Video** on show a **Featured Video** panel: **Video**, **Poster** and **Aspect Ratio**. With **Featured Slider** on, a **Featured Slider** panel: **Slides** and **Include Featured Image**. Each setting is described on [Featured Video](../post-types/custom-post-types/featured-video.md) and [Featured Slider](../post-types/custom-post-types/featured-slider.md).

***

### Post format panels

A post shows one more panel, for its format. Change the post's **Format** in the editor's settings sidebar and the panel changes with it.

| Panel | Format | Settings |
| --- | --- | --- |
| **Video** | Video | **Video File** (**Select Video**), **Video Resolution**, **Auto Play Video** |
| **Audio** | Audio | **Audio File** (**Select Audio**), **Auto Play Audio** |
| **Post Gallery** | Gallery | **Post Slider Images** (**Add Images**), **Include Featured Image** |
| **Quote** | Quote | **Quote**, **Author** |
| **Link** | Link | **Link URL**, **Open in New Tab** |

A standard post, or one in another format, shows no format panel. Each setting is described on [Creating a Blog Post](../post-types/blog/creating-a-blog-post.md).

***

### Settings per device

**Logo Width** and **Custom Spacing** hold a value per device. Pick the device with the icons beside the setting's name. They follow the editor's own preview device: switching one switches the other. A device left empty takes the value of the next larger device.

***

### Where the settings apply

* **On the post or page itself.** In a list of posts, only the format settings apply, where the card's **Post Image** has **Post Format Content** on, and the **Featured Video** and **Featured Slider** settings, through the card's **Post Image**.
* **On the Shop page's archives.** The settings of the page set as your WooCommerce Shop page also apply to the shop's product category and tag archives. The same goes for the page set as your posts page and the blog. See [In-Page Options](../general/header/in-page-options.md#where-these-settings-apply) for the header settings there.
* **Translations.** With WPML, a translation takes the original's values. Change them on the original: a change made on a translation is replaced when it's saved.

***

### Parameters and Options

The **Parameters and Options** box below the editor remains for portfolio settings only: a portfolio item's layout and project details, and the **Portfolio Settings** of a page that uses the Portfolio template. Everything else it held is in the Kalium sidebar now, or is set in the builder.

{% content-ref url="parameters-and-options.md" %}
[parameters-and-options.md](parameters-and-options.md)
{% endcontent-ref %}
