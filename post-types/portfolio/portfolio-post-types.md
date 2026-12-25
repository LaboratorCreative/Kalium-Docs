---
description: >-
  Give the portfolio's layouts to Case Studies, Services or any other post
  type, and look up the settings of the Portfolio tab.
---

# Portfolio Post Types

The portfolio isn't tied to the Portfolio post type. Add **Case Studies**, **Services** or any other custom post type to **Portfolio Post Types**, and it gets the same project layouts, galleries and filters, under its own name.

### What a post type gets

* The seven [item types](creating-a-portfolio-item/item-types.md) and the rest of **Parameters and Options** on its items.
* Its own section in the Customizer, named after it, with its own [Portfolio Page](portfolio-page.md) and [Project Page](project-page.md).
* Its own **Preselected Item Type** and **Default Archive Page**.
* Its taxonomies as filters.

Nothing is shared with the Portfolio post type. Your case studies can use Carousel in a three-column grid while your portfolio uses Columned in four.

### Add a post type

The post type has to exist first. Create it with a plugin such as Custom Post Type UI, or in code.

1. Go to **Kalium** -> **Settings** -> **Portfolio**.
2. Under **Portfolio Post Types**, select the post type. The change saves on its own.
3. Reload the page. A group for the post type appears below, under a heading such as **Case Studies Post Type**.
4. Set its **Preselected Item Type** to the layout most of its items will use.
5. Open the Customizer, or reload it if it was open. Under **Content**, a section named after the post type sits beside **Portfolio**.

<figure><img src="../../.gitbook/assets/portfolio-post-types-settings.png" alt="Kalium -> Settings -> Portfolio with steps marked: 1 the Portfolio tab, 2 Portfolio Post Types holding Portfolio and Case Studies, with the Case Studies group below"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

The list offers public custom post types. WordPress's own types (posts, pages) are left out, and so are the types plugins keep for themselves, such as forms, sliders and page builder templates.

The post type also gets a section of its own under **Settings** -> **Permalinks**. If its items return a 404 error after you add or remove a post type, click **Save Changes** there once.

To give the post type a page that lists its items, see [A listing for another post type](creating-a-portfolio-page.md#a-listing-for-another-post-type).

### Remove a post type

Remove it from **Portfolio Post Types**. Its posts stay, and so do its portfolio settings, which come back if you add it again. Its section leaves the Customizer, and the post type shows under **Kalium** -> **Settings** -> **Custom Post Types** instead (see [Custom Post Types](../custom-post-types/README.md)).

### Turn the portfolio off

Switch **Portfolio Extension** off and the Portfolio post type goes away with its admin menu, along with every portfolio section of the Customizer and the **Portfolio Items** block, widget and elements. Nothing is deleted: your projects are back when you switch it on again.

The other post types you added then show under **Kalium** -> **Settings** -> **Custom Post Types**.

### The Portfolio tab

Every setting under **Kalium** -> **Settings** -> **Portfolio** saves as you change it.

<figure><img src="../../.gitbook/assets/portfolio-settings.png" alt="The Portfolio settings with Portfolio Extension on, Portfolio Post Types set to Portfolio and Case Studies, and a group for each post type with Preselected Item Type and Default Archive Page"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

| Setting | What it does | Default |
| --- | --- | --- |
| **Portfolio Extension** | Turns the portfolio on | Off |
| **Portfolio Post Types** | The post types that use the portfolio. Shown while **Portfolio Extension** is on | Portfolio |
| **Preselected Item Type** | The item type a new item starts on. One per post type | **Default**, which is Side Portfolio |
| **Default Archive Page** | The page that takes the place of the post type's archive. One per post type. See [Make your page the portfolio's home](creating-a-portfolio-page.md#make-your-page-the-portfolios-home) | **Default**, the built-in archive |
