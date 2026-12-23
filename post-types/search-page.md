---
description: >-
  Lay out the search results page and its Search Result Card, choose which post
  types a search lists, and give searches views of their own.
---

# Search Page

When a visitor searches your site, Kalium shows the results in the Search Page layout, each result in a Search Result Card. This page covers the layout and its elements, the card, which post types a search lists, and search views.

<figure><img src="../.gitbook/assets/search-page-overview.png" alt="The Customizer at Search Page: 1 marks Search Layout, 2 the builder docked under the search preview with the Search Title, Search Summary and Posts Loop rows, 3 the Search Results Loop heading with the Search Result Card link, 4 Exclude Post Types"><figcaption><p>Appearance -> Customize -> Search Page</p></figcaption></figure>

***

### Where to find it

Go to **Appearance** -> **Customize** -> **Search Page**. It's the last section in the **Content** group.

The section opens straight into **Search Layout**, with the builder docked under the preview. Click **Show Page in Preview**, the eye icon in the section's title bar, to see a search in the preview, and again to go back to the page you were on. Below the layout sit the link to the **Search Result Card** and **Exclude Post Types**.

***

### Lay out the search page

1. Go to **Appearance** -> **Customize** -> **Search Page**.
2. Click **Templates**.
3. Click a template, and confirm.
4. Change the layout in the builder.
5. Click **Publish**.

| Template | Layout |
| --- | --- |
| **Standard** (default) | **Search Title** and **Search Summary** above, then the results in one column |
| **Sidebar** | The same, with the results beside a **Widget Area** |
| **Grid** | The same as **Standard**, with the results in 3 columns on desktops, 2 on tablets and 1 on phones |
| **Filter**, **Masonry**, **Hero**, **Split Header**, **Side Title** and **Full Width** | The blog's other archive templates, described on [Archive Page](blog/archive-page.md#templates) |

The **Sidebar** template's **Widget Area** is set to **Default**, which on the search page shows the **Blog Archive** widget area. Fill it in **Appearance** -> **Widgets**, or pick another area in the element's **Widget Area** setting.

How the builder works, rows and columns included, is covered in [How the Builder Works](../builder/README.md).

***

### The elements

The search layout offers the archive elements, under the search's own names, and the Core elements, such as **Group**, **Heading**, **Text**, **Search** and **Widget Area**.

#### Search Title

The number of results and the search, for example *3 results for "coffee"*. A visitor can click the search words, type new ones and press Enter to search again.

#### Search Summary

A sentence with the number of results, such as *We have found 3 results with the word you searched.* It shows nothing when the search finds nothing, and **No Posts** speaks instead.

#### Posts Loop

The results, each in the **Search Result Card**. Its settings include **Columns**, **Gap** and **Masonry Layout**. **Gap** starts at 40 here. The loop holds three fixed parts:

* **Query:** **Posts Per Page**, **Offset**, **Order By** and **Order**. Leave **Posts Per Page** empty to follow **Settings** -> **Reading**, or enter -1 to list every result. **Order By** on **Default** keeps WordPress's search order, by relevance.
* **Pagination:** **Numbers** or **Load More**. Hide the element to show the first page of results alone.
* **No Posts:** the message for a search that finds nothing. Leave **Message** empty to show *There is nothing found that matches your search criteria.*

The search page offers no **Taxonomy Filter**, since a search has no taxonomy of its own. The **Filter**, **Side Title** and **Full Width** templates show without theirs here. The archive elements are described in full on [Archive Page](blog/archive-page.md), and every element in [Elements](../builder/elements.md).

***

### The Search Result Card

Each result shows in the **Search Result Card**, built in the sidebar from a template.

1. Go to **Appearance** -> **Customize** -> **Search Page**.
2. Under **Search Results Loop**, click **Search Result Card**.
3. In **Templates**, pick a template.
4. Change its elements.
5. Click **Publish**.

**Templates:** **Dublin** (the default), **Amsterdam**, **Warsaw** and **Budapest**, and the Post Card's other twelve, from **Oslo** to **Riga**, described on [Post Card](blog/post-card.md#the-templates). **User Templates** holds cards of your own.

**Elements:** **Row**, **Column**, **Group**, **Text** and **Overlay**, and the post elements **Post Image**, **Post Title**, **Post Excerpt**, **Post Type**, **Post Taxonomy**, **Post Date**, **Post Author**, **Comment Count**, **Post Custom Field** and **Read More**. Rows, columns and groups take a **Gap** and a **Background**.

* **Post Type** shows what each result is, such as Page or Product, which helps when a search lists several post types.
* **Post Taxonomy** finds each result's own categories or tags, so a product shows its product categories.
* **Post Image** sets the result's image: **Image Size**, and **Aspect Ratio** per device, on its Content tab, and its rounded corners in **Border Radius** on its Advanced tab.

Building a card, element by element, is covered in [Post Card](blog/post-card.md).

{% hint style="info" %}
On a site upgraded from Kalium 4 whose search results had their own image settings, the card is the user template **Search Result Card (4.x)**, which keeps them.
{% endhint %}

***

### Which post types a search lists

A search lists every post type that WordPress searches, unless you exclude it. Template Parts are never searched, and Media isn't offered, since its items never match a search.

1. Go to **Appearance** -> **Customize** -> **Search Page**.
2. Scroll to **Exclude Post Types**, below the layout.
3. Tick each post type to leave out of the results.
4. Click **Publish**.

* Excluding a post type only keeps it out of search results. Its pages stay on your site.
* Exclude every post type and searches find nothing.
* A search address that names one post type, such as `?s=coffee&post_type=page`, lists that post type alone. If you excluded it, the search lists the post types you didn't exclude.

{% hint style="info" %}
**A search inside a post type's archive isn't the Search Page.** A search limited to a post type that has an archive of its own lists its results in that archive's layout. WooCommerce's product search, for example, shows its results on the **Product Catalog**. See [Product Catalog](woocommerce/product-catalog/README.md).
{% endhint %}

***

### Search views

Like the blog's pages, the search page can have more than one view: **Default Search Page**, and the views you add with **Duplicate** or **Add Search View**. Each has its own layout and card, and Display Conditions that decide where it shows. Since a search view is only checked on search results, a condition such as **User** -> **Logged In** gives one group of visitors their own results page.

{% content-ref url="../builder/views.md" %}
[views.md](../builder/views.md)
{% endcontent-ref %}

{% hint style="info" %}
A copy of **Default Search Page** takes its layout but not its card. The new view's card starts from the default template, **Dublin**, so rebuild it there, or copy a view you added, which carries its card along.
{% endhint %}

***

### Replacing the whole page

A Template Part of type **Page** whose Display Conditions include **General Page** -> **Search Page** replaces the search page, its layout and views included.

{% content-ref url="../template-parts/creating-template-parts/replace-a-page.md" %}
[replace-a-page.md](../template-parts/creating-template-parts/replace-a-page.md)
{% endcontent-ref %}

***

### Adding a search box

Visitors need somewhere to search from. Add a **Search** element to your header, or to any layout.

{% content-ref url="../general/header/header-layout/elements.md" %}
[elements.md](../general/header/header-layout/elements.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>Products don't appear in search results.</summary>

Check that **Products** isn't ticked under **Exclude Post Types**. A search from WooCommerce's own product search shows on the **Product Catalog** instead.

</details>

<details>

<summary>The result images are the wrong shape or size.</summary>

Open the **Search Result Card** and select its **Post Image**. **Aspect Ratio** is per device, so check tablets and phones too. After raising **Image Size**, regenerate your thumbnails.

{% content-ref url="../troubleshooting/image-problems.md" %}
[image-problems.md](../troubleshooting/image-problems.md)
{% endcontent-ref %}

</details>

<details>

<summary>The sidebar on the search page is empty.</summary>

The **Sidebar** template shows the **Blog Archive** widget area. Add widgets to it in **Appearance** -> **Widgets**.

</details>
