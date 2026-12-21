---
description: >-
  The box below the editor that holds a portfolio item's settings and a
  portfolio page's, and where the rest of its old settings went.
---

# Parameters and Options

**Parameters and Options** is the box below the editor that holds portfolio settings. This page covers where it shows, the tabs it still has, and where each setting it used to hold for posts and pages went.

***

### Where it shows

The box shows on two screens:

* **A portfolio item**, or an item of any post type assigned to the portfolio. It holds the project's layout and details.
* **A page that uses the Portfolio template.** It holds that page's **Portfolio Settings**.

On any other post or page there's no box. The settings a post or page sets for itself are in the block editor's **Kalium** sidebar:

{% content-ref url="kalium-sidebar.md" %}
[kalium-sidebar.md](kalium-sidebar.md)
{% endcontent-ref %}

{% hint style="info" %}
The box needs the **ACF Pro** plugin, which is bundled with Kalium. Install it from **Kalium** -> **Plugins**. ACF Pro is needed only for the portfolio, so a site without a portfolio can leave it out.
{% endhint %}

<figure><img src="../.gitbook/assets/parameters-and-options-portfolio-item.png" alt="The block editor on the Bangju Church portfolio item with Parameters and Options below the content, open on Project Layout, and a note on the Kalium sidebar icon in the top bar"><figcaption><p>Parameters and Options on a portfolio item</p></figcaption></figure>

***

### The tabs on a portfolio item

The tabs depend on the item's **Item Type**, chosen on the first tab:

| Tab | Shown for |
| --- | --- |
| **Project Layout** | Every item. Holds **Item Type**: **Side Portfolio**, **Columned**, **Carousel**, **Zig Zag**, **Fullscreen**, **Lightbox** or **Design Your Own**. |
| The type's own tab, for example **Side Portfolio** | Every type but **Design Your Own** |
| **General Details** | Every item |
| **Project Link** | **Side Portfolio**, **Columned**, **Carousel**, **Zig Zag** and **Fullscreen** |
| **Checklists** | **Side Portfolio**, **Columned**, **Carousel**, **Zig Zag** and **Fullscreen** |
| **Project Gallery** | **Side Portfolio**, **Columned**, **Carousel**, **Zig Zag** and **Fullscreen** |
| **Featured Video** | Every item |
| **Other Settings** | Every item |

When you pick another **Item Type**, the tabs change to that type's, without saving first. If they don't, save the item and reload the page.

Each tab is covered with the item types:

{% content-ref url="../post-types/portfolio/creating-a-portfolio-item/" %}
[creating-a-portfolio-item](../post-types/portfolio/creating-a-portfolio-item/)
{% endcontent-ref %}

A portfolio item also has the Kalium sidebar, for its **Layout**, **Header**, **Footer** and **Custom CSS**.

***

### Portfolio Settings, on a page

A page that uses the **Portfolio** template gets one tab, **Portfolio Settings**, with its own tabs: **General Details**, **Grid Settings**, **Layout Type**, **Custom Query** and **Masonry Items**. They set up the project grid that page shows, not an individual project.

{% content-ref url="../post-types/portfolio/creating-a-portfolio-page.md" %}
[creating-a-portfolio-page.md](../post-types/portfolio/creating-a-portfolio-page.md)
{% endcontent-ref %}

***

### Where the other tabs went

The tabs that set up posts and pages are gone from the box. Values saved in them carry over to the new settings where one exists.

| Old tab | Setting | Now |
| --- | --- | --- |
| **Page Options** -> **Header Options** | **Header Position**, **Header Spacing** | **Kalium** sidebar -> **Header**: **Transparent Header**, **Spacing** |
| **Page Options** -> **Header Options** | **Full-width Header**, **Header Styling** | No setting. Give the page a header of its own: see [Custom Headers](../general/header/custom-headers.md). |
| **Page Options** -> **Logo & Menu** | **Custom Logo**, **Custom Logo Width**, **Sticky Header**, **Custom Sticky Logo** | **Kalium** sidebar -> **Header**: **Custom Logo**, **Logo Width**, **Sticky Header**, **Sticky Logo**. TODO(verify): whether a Kalium 4 sticky logo carries over (conflict C1). |
| **Page Options** -> **Logo & Menu** | **Sticky Header Style** | No setting. Give the page a header of its own. |
| **Page Options** -> **Footer Options** | **Footer Visibility** | **Kalium** sidebar -> **Footer**: **Footer** |
| **Page Options** -> **Footer Options** | **Fixed Footer** | No setting |
| **Page Options** -> **Other Options** | **Custom Container Width**, **Container Width**, **Fullwidth container** | **Kalium** sidebar -> **Layout**. **Fullwidth container** is the **Full Width** choice of **Container Width**. |
| **Page Options** -> **Heading Title** | The page's own title and description | No setting. The title is an element of the page's layout. See [Pages](../post-types/pages.md). |
| **Page Options** -> **Breadcrumb** | Every setting | No setting. Add a **Breadcrumb** element to the layout. See [Breadcrumbs](breadcrumbs.md). |
| **Custom CSS** | **Custom Page Style** | **Kalium** sidebar -> **Custom CSS** |
| **Post Settings** | **Featured Image Placing**, **Image Size**, **Show Related Posts** | No setting. Give some posts their own layout with a view of **Blog** -> **Single Page**. See [Views](../builder/views.md). |
| **Video Post Settings** | **Video Resolution**, **Auto Play Video** | **Kalium** sidebar -> **Video** |
| **Audio Post Settings** | **Auto Play Audio** | **Kalium** sidebar -> **Audio** |
| **Post Slider Images** | The gallery images | **Kalium** sidebar -> **Post Gallery**: **Post Slider Images** |

How the update converts what has no setting now, such as a page's own heading or header look, is on [What Changes](../getting-started/migrating-from-kalium-4-to-5/what-changes.md).

{% hint style="info" %}
**For developers:** `add_filter( 'kalium_use_legacy_page_heading', '__return_true' );` brings back the old page heading, with a **Page Heading** tab in the box on posts, pages, portfolio items and products.
{% endhint %}

***

### When the box is missing

<details>

<summary>On a portfolio item</summary>

Check that **ACF Pro** is active, and that the portfolio is on. See [Portfolio](../post-types/portfolio/README.md).

</details>

<details>

<summary>On a page</summary>

The box shows only on a page that uses the **Portfolio** template. For other pages, use the Kalium sidebar.

</details>

<details>

<summary>On a post or a product</summary>

That's expected: the box has no tabs for them. A post's own settings are in the Kalium sidebar.

</details>
