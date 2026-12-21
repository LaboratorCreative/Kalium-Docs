---
description: >-
  Use Kalium's project layouts on a Case Studies, Services or any other post
  type, without calling it Portfolio.
---

# Portfolio Post Types

Kalium's portfolio module isn't tied to the Portfolio post type. This page covers giving the module to another post type, such as **Case Studies**, and what happens when you take it away again.

***

### What a post type gains

Add a post type under **Portfolio Post Types** and it receives the complete module:

* Its taxonomies, attached automatically, so filters work.
* Its own Portfolio options in the Customizer, in a section named after the post type, with its own **Portfolio Page** and **Project Page**.
* The **Parameters and Options** box on its items: Project Layout, Project Gallery, Checklists and the rest.
* Its own **Preselected Item Type** and **Default Archive Page**.

Nothing is shared with the Portfolio post type. Your Case Studies can use the Carousel layout while your Portfolio uses Columned.

***

### Add a post type

1. Go to **Kalium** -> **Settings** -> **Portfolio**.
2. Under **Portfolio Post Types**, select the post type. The change saves on its own.
3. Reload the page to see the post type's own settings.
4. Open or reload the Customizer. Its Portfolio section is there.

<figure><img src="../../.gitbook/assets/portfolio-post-types-settings.png" alt="Kalium -> Settings -> Portfolio with steps marked: 1 the Portfolio tab, 2 Portfolio Post Types holding Portfolio and Case Studies, with the Case Studies group below"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

**Portfolio Post Types** shows while **Portfolio Extension** is on.

{% hint style="info" %}
**The list holds public custom post types only.** A post type is left out when it isn't public, when it's one of WordPress's built-in types (posts, pages), when its name is one the theme uses for its own settings (such as `shop` or `header`), or when it's on the theme's ignore list of types that plugins keep for their own purposes (forms, sliders, popups, page builder templates and the like).
{% endhint %}

***

### Set it up

Each post type you add gets a group of its own, under a **{Post type} Post Type** heading, for example **Case Studies Post Type**:

**Preselected Item Type**\
The project layout new items start on. If most of your case studies use the same layout, set it here instead of choosing it every time.

**Default Archive Page**\
The page used as that post type's listing.

***

### If something doesn't show

{% hint style="warning" %}
**If the new options don't show in the Customizer**, reload the Customizer. The screens are registered on the next load.

**If your item URLs return a 404 error**, go to **Settings** -> **Permalinks** and click **Save Changes** once. Kalium rebuilds the addresses when this list changes, and saving the permalinks rebuilds them again.
{% endhint %}

***

### Remove a post type

Remove it from **Portfolio Post Types**.

{% hint style="success" %}
**Nothing is deleted.** The post type keeps all its posts. It stops using the portfolio module, and its Portfolio section leaves the Customizer.
{% endhint %}

The post type then shows under **Kalium** -> **Settings** -> **Custom Post Types**, which lays out its archive and single pages with Kalium's builder.

{% content-ref url="../custom-post-types/README.md" %}
[README.md](../custom-post-types/README.md)
{% endcontent-ref %}

**Your settings are kept**, so adding it back later restores its Portfolio options as they were.

***

### A worked example

You run a design studio. You want a **Portfolio** of visual work and a separate **Case Studies** section with longer write-ups. Both should use Kalium's project layouts, but a visitor should never see the word "portfolio" on a case study.

1. Create the **Case Studies** post type, with a plugin like Custom Post Type UI or however you normally add one.
2. Go to **Kalium** -> **Settings** -> **Portfolio** and add **Case Studies** to **Portfolio Post Types**.
3. Reload the settings page and set **Preselected Item Type** under **Case Studies Post Type** to the layout you'll use most.
4. Open the Customizer. Under **Content**, there's now a **Case Studies** section beside **Portfolio**.
5. Set up the listing in its **Portfolio Page**, separately from your Portfolio.

Both sections now have the full module, their own settings and their own names.

***

### Turn the portfolio off entirely

If your site has no use for a portfolio, switch **Portfolio Extension** off at **Kalium** -> **Settings** -> **Portfolio**. That removes the module, the Portfolio post type and the Customizer sections.

{% hint style="success" %}
Nothing is deleted. Your projects stay in the database and come back when you switch it on again.
{% endhint %}

The other post types you added to Portfolio then show under **Kalium** -> **Settings** -> **Custom Post Types**. TODO(verify): whether their single and archive pages take the Custom Post Types layouts while Portfolio is off (KALIUM-5.md, Minor, says they're laid out from Custom Post Types; `kalium_portfolio_template_include()` and PORTFOLIO.md §2.5 still route their single and archive pages to the portfolio templates).

{% content-ref url="../../getting-started/theme-settings/portfolio.md" %}
[portfolio.md](../../getting-started/theme-settings/portfolio.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>A post type I added has no Portfolio options.</summary>

Reload the Customizer.

</details>

<details>

<summary>My items return a 404 error.</summary>

Go to **Settings** -> **Permalinks** and click **Save Changes** once.

</details>

<details>

<summary>My Portfolio options disappeared from the Customizer.</summary>

Either **Portfolio Extension** is off, or the post type was removed from **Portfolio Post Types**.

</details>

<details>

<summary>The post type I want isn't in the list.</summary>

It isn't public, it's built into WordPress, its name is one the theme reserves, or it's on the theme's ignore list of plugin-owned types.

</details>

{% content-ref url="../../troubleshooting/settings-not-applying.md" %}
[settings-not-applying.md](../../troubleshooting/settings-not-applying.md)
{% endcontent-ref %}
