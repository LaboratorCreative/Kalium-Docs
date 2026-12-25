---
description: >-
  Lay out the search results page and the card each result shows in, and
  choose which post types a search lists.
---

# Search Page

When a visitor searches your site, the results show in the Search Page layout, each one in a Search Result Card. Both are built in **Appearance** -> **Customize** -> **Search Page**, the last section of the **Content** group.

<figure><img src="../.gitbook/assets/search-page-overview.png" alt="The Customizer at Search Page: 1 marks Search Layout, 2 the builder docked under the search preview with the Search Title, Search Summary and Posts Loop rows, 3 the Search Results Loop heading with the Search Result Card link, 4 Exclude Post Types"><figcaption><p>Appearance -> Customize -> Search Page</p></figcaption></figure>

The section opens straight into **Search Layout**, in the dock under the preview. Click **Show Page in Preview** (the eye icon in the section's title bar) to see a search in the preview, and again to go back. Visitors search from a **Search** element, which you add to your header or to any layout. See [Elements](../builder/elements.md).

### The layout

The search page is an archive like the blog's, with the same nine templates and the same elements. [Archive Page](blog/archive-page.md) describes them. The search page differs in these ways:

* It starts from **Standard**: the title and summary above the results, in one column.
* The archive's title and description are named **Search Title** and **Search Summary**.
* **Search Title** shows the number of results and the search, such as *3 results for "coffee"*. A visitor can click the search words, type new ones and press Enter to search again.
* **Search Summary** is a sentence with the number of results, such as *We have found 3 results with the word you searched.* It shows nothing when the search finds nothing.
* The Posts Loop's **Gap** is 40px when empty, and its **No Posts** message reads *There is nothing found that matches your search criteria.*
* The Query's **Order By** on **Default** keeps WordPress's search order, by relevance.
* There is no **Taxonomy Filter**, so the **Filter**, **Side Title** and **Full Width** templates show without theirs.
* A **Widget Area** left on **Default**, as in the **Sidebar** template, shows the **Blog Archive** widget area. Add widgets to it in **Appearance** -> **Widgets**.

To give some searches another layout, add a view. A condition such as **User** -> **Logged In** gives one group of visitors their own results page. See [Views](../builder/views.md).

### The Search Result Card

1. Go to **Appearance** -> **Customize** -> **Search Page**.
2. Under **Search Results Loop**, click **Search Result Card**.
3. On the **Templates** tab, click a template.
4. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: go to Appearance -> Customize -> Search Page and click Search Result Card under Search Results Loop. Show: the card's Templates tab with the sixteen tiles and Dublin selected, and a search's results in the preview. Caption: "Search Page -> Search Result Card".
{% endhint %}

The card is the blog's [Post Card](blog/post-card.md), with the same sixteen templates, elements and card builder. It starts from **Dublin**, a small image beside the title, excerpt and **Read More**. Three elements matter more here than on the blog:

* **Post Type** shows what each result is, such as Page or Product.
* **Post Taxonomy** finds each result's own categories or tags, so a product shows its product categories.
* **Post Image** sets the shape and size of the result images, with **Image Size** and **Aspect Ratio**. **Aspect Ratio** is per device, so check tablets and phones when the images look wrong. Picking another size needs no thumbnail regeneration.

### Which post types a search lists

A search lists every post type WordPress searches, unless you exclude it.

1. Go to **Appearance** -> **Customize** -> **Search Page**.
2. Scroll to **Exclude Post Types**, below the layout.
3. Tick each post type to leave out of the results.
4. Click **Publish**.

An excluded post type keeps its pages on your site. Exclude every post type and searches find nothing. Template Parts are never searched, and Media isn't offered, since its items never match a search.

A search limited to a post type that has an archive of its own shows in that archive's layout. WooCommerce's product search, for example, lists its results on the [Product Catalog](woocommerce/product-catalog/README.md), so products missing from the Search Page may be showing there.

### Replacing the whole page

A Template Part of type **Page** whose Display Conditions include **General Page** -> **Search Page** replaces the search page, its layout and views included. See [Replace a Page](../template-parts/creating-template-parts/replace-a-page.md).
