---
description: >-
  The blocks Kalium adds to the WordPress block editor, and where to find the
  Kalium sidebar for per-page settings.
---

# The WordPress Block Editor

The block editor is part of WordPress, and it's what opens when you create a page or post. This page covers the blocks Kalium adds to it, how they update, the Kalium sidebar and template parts built with the block editor.

***

### Kalium's blocks

Kalium adds four blocks to the inserter, in a category named **Kalium**.

1. Open a page in the block editor.
2. Click the block inserter (the **+** button).
3. Scroll to the **Kalium** category, or search for the block's name.
4. Click the block to add it.

{% hint style="warning" %}
Screenshot needed: the block inserter open on the Kalium category, showing Blog Posts, Portfolio Items, Content Section and Social Icons.
{% endhint %}

**Blog Posts**\
A grid of posts. The **Layout** panel sets the **Card Template**, **Columns** and **Gap (px)** per device, and **Masonry Mode**. The **Query** panel picks which posts show. **Card Template** lists **Same as Blog Archive**, the built-in Post Card templates and your own. See [Post Card](../../post-types/blog/post-card.md).

**Portfolio Items**\
A grid of portfolio items, with the layout, column, heading, filter and pagination choices of a portfolio page. It's offered only while **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio**.

**Content Section**\
Places a template part of type **Section**. Pick the section in the block, or in its **Select Section** panel. Turn on **Check Conditions** to show it only where its Display Conditions match. **Edit Section** opens the section in a new tab. The block is offered only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**.

**Social Icons**\
One of your social icons groups, with the settings of the builder's **Social Icons** element. See [The Social Icons block](#the-social-icons-block) below.

{% hint style="info" %}
The **Kalium** category takes the theme's name. On a white-labeled site, it carries the name set in **White Label**.
{% endhint %}

***

### The Social Icons block

The block shows the icons of one group from **Appearance** -> **Customize** -> **General** -> **Social Icons**.

**Settings** tab:

* **Content** panel: **Group** (**Global Social Icons** by default), **Icon** (on by default) and **Label**.
* **Links** panel: **Open in New Tab** (on by default) and **Nofollow**.

**Styles** tab:

* **Icons** panel: **Gap**, **Icon Size**, **Shape** (**None**, **Circle**, **Square** or **Custom**), **Radius** for a **Custom** shape, and **Fill** (**Solid** or **Outline**) for a shaped icon. **Icon Size** and **Shape** show only while **Icon** is on.
* **Color** panel: **Color** and **Hover Color**.
* **Label Color** panel, while **Label** is on: **Label Color** and **Label Hover Color**.
* **Shape Color** panel, for a shaped icon: **Background** and **Hover Background**.

Each color is **Inherit**, **Brand** (each network's own color) or **Custom**, which shows a color picker.

When the group has no icons, or **Icon** and **Label** are both off, the editor says so and the page shows nothing.

{% hint style="warning" %}
Screenshot needed: a Social Icons block selected, with the Styles tab open on the Icons and Color panels.
{% endhint %}

{% content-ref url="../social-icons.md" %}
[social-icons.md](../social-icons.md)
{% endcontent-ref %}

***

### These blocks render live

Kalium's blocks store their settings, not their output. The page asks your site for the content each time it loads.

Publish a new portfolio item and it shows in every **Portfolio Items** block. Edit a section and every **Content Section** block that shows it changes too. Change a social icons group and every **Social Icons** block on it follows. You don't need to edit the pages again.

***

### Per-page settings: the Kalium sidebar

Settings that belong to one page, post or portfolio item, such as its container width, header, footer and custom CSS, are in the **Kalium** sidebar of the block editor. Open it from the editor's toolbar.

{% content-ref url="../kalium-sidebar.md" %}
[kalium-sidebar.md](../kalium-sidebar.md)
{% endcontent-ref %}

***

### Colors in the block editor

The block editor's color palette lists your **Colors** Style Tokens, named **Theme Color 1** and on, and the heading colors you changed in **Styling** -> **Colors**. See [Colors](../../styling/colors.md).

***

### Building template parts with the block editor

Template parts open in the block editor, so you can build a section, header, footer, popup or page with no extra plugin.

A **Snippet** template part uses the block editor too, with one locked code block in place of the usual canvas. That code block isn't in the inserter, and you can't add it to a page.

{% content-ref url="../../template-parts/creating-template-parts/" %}
[creating-template-parts](../../template-parts/creating-template-parts/)
{% endcontent-ref %}

***

### Using it with a page builder

You can mix builders across a site, as long as each page uses one. If a page was built with WPBakery or Elementor, keep editing it there. Moving it to the block editor means building it again.

***

### Common questions

**I don't see a Kalium category in the inserter.**\
**Blog Posts** and **Social Icons** are always offered. If those are missing too, reload the editor. If only **Portfolio Items** or **Content Section** is missing, turn on its extension in **Kalium** -> **Settings**.

**A block shows "This block has encountered an error".**\
A caching or optimization plugin is often interfering with the editor. Clear your caches and reload.

**The block looks different on the site than in the editor.**\
Check the page itself before you change anything. The editor shows a preview, and the theme's full styles apply only on the live page.
