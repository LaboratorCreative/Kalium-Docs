---
description: >-
  Turn the portfolio module on or off, and give its layouts to any post type on
  your site.
---

# Portfolio Settings

**Kalium** -> **Settings** -> **Portfolio** controls the portfolio module: whether it's loaded at all, and which post types get to use it.

<figure><img src="../../.gitbook/assets/portfolio-settings.png" alt="The Portfolio settings with Portfolio Extension on, Portfolio Post Types set to Portfolio and Case Studies, and a group for each post type with Preselected Item Type and Default Archive Page"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

***

### Portfolio Extension

**Off on a fresh install.** Turn it on before you add projects, or before you import them with **Tools** -> **Import** -> **WordPress**, which skips portfolio items while it's off.

This loads the portfolio module, the Portfolio post type, its project layouts, its Customizer screens and its builder elements.

Turning it off removes all of that. If you're building a shop or a blog and have no use for a portfolio, switching it off keeps your Customizer tidier. Nothing is deleted; your projects stay in the database.

{% hint style="info" %}
**"My Portfolio options disappeared from the Customizer."** This setting is the usual reason.
{% endhint %}

***

### Portfolio Post Types

**The portfolio module is not tied to the Portfolio post type.** Add any post type to this list and it gains the entire module, the same layouts, galleries and options that Portfolio has. The list holds public custom post types, leaving out WordPress's built-in ones and the plugin-owned types the theme ignores.

That's how a **Case Studies**, **Services** or **Projects** post type gets Kalium's project layouts without being called Portfolio.

A post type you add receives:

* **Its taxonomies attached automatically**, so filtering works
* **Its own complete set of Portfolio options in the Customizer**, named after the post type
* **The Parameters and Options panel** on its items, Project Layout, Project Gallery, Checklists and the rest
* **Its own Preselected Item Type and Default Archive Page** (below)

<figure><img src="../../.gitbook/assets/portfolio-post-types-dropdown.png" alt="The Portfolio Post Types dropdown open, listing Portfolio, Books and Case Studies, with Portfolio and Case Studies selected"><figcaption><p>Portfolio Post Types</p></figcaption></figure>

***

### Per-post-type settings

For **each** post type you add, two more settings appear under a heading named after it:

**Preselected Item Type**\
The project layout new items start on. If most of your case studies use the same layout, set it here and stop choosing it every time.

**Default Archive Page**\
The page used as that post type's archive, the listing visitors see.

***

### Adding a post type

1. Select it under **Portfolio Post Types**. The change saves on its own.
2. Open or reload the Customizer. Its Portfolio screens are there.

{% hint style="warning" %}
**If the new options don't show in the Customizer**, reload the Customizer. The screens are registered on the next load.

**If project URLs return a 404 error** after adding or removing a post type, go to **Settings** -> **Permalinks** and click Save once. Nothing needs changing, saving is what rebuilds the URLs.
{% endhint %}

***

### Removing a post type

Remove it from **Portfolio Post Types**.

The post type keeps all its posts. It stops using the portfolio module, and its Portfolio option screens disappear. If it qualifies as a custom post type, it moves to [Custom Post Types](custom-post-types.md), which gives it Kalium's archive and single layouts.

{% hint style="success" %}
**Your settings are kept**, so adding it again restores everything as it was.
{% endhint %}

***

### Turning the portfolio off entirely

Switch **Portfolio Extension** off. Nothing is deleted, the module just stops loading.

{% content-ref url="../../post-types/portfolio/" %}
[portfolio](../../post-types/portfolio/)
{% endcontent-ref %}
