---
description: Showcasing your work, and giving other post types the same layouts.
---

# Portfolio

Kalium's portfolio module lists your projects in a filterable grid and gives each project one of seven page layouts. This page covers turning it on, what it needs, and where its settings live.

<figure><img src="../../.gitbook/assets/portfolio-customizer-section.png" alt="The Customizer open on Content -> Portfolio, with the portfolio listing in the preview"><figcaption><p>Appearance -> Customize -> Content -> Portfolio</p></figcaption></figure>

***

### Turn on the portfolio

The portfolio is off on a fresh install.

1. Go to **Kalium** -> **Settings**.
2. Click the **Portfolio** tab.
3. Turn on **Portfolio Extension**.

The change saves on its own. A **Portfolio** menu appears in the WordPress sidebar, and a **Portfolio** section appears in the Customizer.

<figure><img src="../../.gitbook/assets/portfolio-settings-extension.png" alt="Kalium -> Settings with steps marked: 1 the Settings menu, 2 the Portfolio tab, 3 the Portfolio Extension toggle turned on"><figcaption><p>Kalium -> Settings -> Portfolio</p></figcaption></figure>

{% hint style="warning" %}
Turn it on before you import projects with **Tools** -> **Import** -> **WordPress**. The importer skips portfolio items while the extension is off.
{% endhint %}

{% content-ref url="../../getting-started/theme-settings/portfolio.md" %}
[portfolio.md](../../getting-started/theme-settings/portfolio.md)
{% endcontent-ref %}

***

### What it needs

The project settings are Advanced Custom Fields fields, so the portfolio needs the **ACF Pro** plugin. Install it from **Kalium** -> **Plugins**.

***

### It isn't only for portfolios

The module isn't tied to the Portfolio post type. On the same settings screen, **Portfolio Post Types** gives the whole module (project layouts, galleries, filters and hover effects) to any other public post type on your site.

That's how a **Case Studies**, **Services** or **Projects** section gets Kalium's project layouts and keeps its own name everywhere your visitors see it. Each post type gets its own set of Portfolio options, separate from the others.

{% content-ref url="portfolio-post-types.md" %}
[portfolio-post-types.md](portfolio-post-types.md)
{% endcontent-ref %}

***

### Where the settings live

| Where | What it controls |
| --- | --- |
| **Kalium** -> **Settings** -> **Portfolio** | Whether the module is on, which post types use it, and each one's **Preselected Item Type** and **Default Archive Page** |
| **Appearance** -> **Customize** -> **Content** -> **Portfolio** | How listings (**Portfolio Page**) and projects (**Project Page**) look site-wide |
| **Parameters and Options**, on a page using the **Portfolio Page** template | That one listing |
| **Parameters and Options**, on a project | That project's layout, gallery, links and hover colors |
| The **Kalium** sidebar, in the block editor on a project | That project's **Layout**, **Header**, **Footer** and **Custom CSS** |

The **Kalium** sidebar opens from the editor's toolbar. On a project it has the same panels as posts and pages:

* **Layout**: **Custom Container Width** (with **Container Width** and **Max Container Width**) and **Custom Block Spacing**.
* **Header**: **Header** (show or hide it), **Transparent Header**, **Sticky Header**, and a **Custom Logo** and **Sticky Logo** for this project.
* **Footer**: **Footer** (show or hide it) on this project.
* **Custom CSS**: CSS that loads only on this project.

{% content-ref url="../../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../../other/kalium-sidebar.md)
{% endcontent-ref %}

{% hint style="info" %}
**Project links returning a 404 error?** Go to **Settings** -> **Permalinks** and click **Save Changes** once.
{% endhint %}
