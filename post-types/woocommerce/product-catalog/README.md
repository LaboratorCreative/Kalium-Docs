---
description: >-
  Lay out the shop page and product archives in the builder: templates,
  elements, the Products Loop, the sidebar and filters, views, and Catalog
  Mode.
---

# Product Catalog

The Product Catalog is the layout of the pages that list your products. This page covers its templates, its elements, how the Products Loop picks and arranges products, the sidebar and its Filters Toggle, catalog views, and **Catalog Mode**.

<figure><img src="../../../.gitbook/assets/product-catalog-overview.png" alt="The Product Catalog section: 1 marks the Catalog Layout card, 2 the Cards heading with Grid Product Card, List Product Card and Category Card, 3 the Catalog Mode setting, which is now in General Settings, 4 the builder docked under the shop preview"><figcaption><p>WooCommerce -> Product Catalog</p></figcaption></figure>

***

### Open the Product Catalog

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Click **Product Catalog**.

The section holds, from top to bottom:

* **Catalog Layout**, the builder for the page. It opens in the dock under the preview.
* **Cards**, a heading with three links: **Grid Product Card**, **List Product Card** and **Category Card**. See [Product Card](product-card.md) and [Category Card](category-card.md).

Once you add a [catalog view](#catalog-views), the section lists the views instead. Click a view to open its layout and its cards.

The settings of the whole catalog, such as **Catalog Mode** and WooCommerce's **Default product sorting**, are in **WooCommerce** -> **General Settings** -> **Catalog Options**. See [Catalog Options](../general-settings/README.md#catalog-options).

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the shop page. Changes reach your site when you click **Publish**. For the dock, rows and columns, see [How the Builder Works](../../../builder/README.md).

#### Which pages it lays out

* The shop page you set in **WooCommerce** -> **Settings** -> **Products**.
* A product search.
* The archive of every product category, tag, brand and attribute.

The layout prints in place of WooCommerce's `archive-product.php` and `taxonomy-product-*.php`, a child theme's copy included. A template that a plugin supplies from its own folder still loads.

{% hint style="info" %}
WooCommerce's own columns and rows settings aren't in the Customizer. The **Products Loop** sets the columns, and its **Query** the number of products per page.
{% endhint %}

***

### Templates

The Product Catalog starts from one of two templates. Both have three parts:

1. A heading, in a group: **Breadcrumb**, **Page Title** and **Archive Description**.
2. A toolbar, in a row: **Results Count** on the left, **Columns Switcher** and **Sorting Dropdown** on the right.
3. The products: a **WooCommerce Hook**, **Notices** and the **Products Loop**, in a group, or in a row beside the sidebar.

| Template | Layout |
| --- | --- |
| **Standard** | The default. The products take the full width. |
| **Sidebar** | Adds a **Filters Toggle** to the toolbar, and puts the products in a row, with a **Widget Area** in a column a quarter of the row wide beside them. On mobile, the widgets go below. |

A part that shows nothing takes no room, so a page without a toolbar has its products right below the heading.

To apply a template:

1. Open **WooCommerce** -> **Product Catalog**.
2. Click **Templates**.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

{% hint style="warning" %}
A template replaces the whole layout. It doesn't change the product cards. See [Templates](../../../builder/README.md#templates).
{% endhint %}

<figure><img src="../../../.gitbook/assets/product-catalog-templates.png" alt="The dock's Templates tab for the Product Catalog, showing Standard and Sidebar"><figcaption><p>Product Catalog templates</p></figcaption></figure>

***

### Elements

A catalog layout offers the Core elements, such as **Breadcrumb**, **Heading**, **Text**, **Group** and **Widget Area**, and these **Shop** elements:

| Element | What it shows |
| --- | --- |
| **Page Title** | The shop page's title, a category's name or the search made |
| **Archive Description** | The shop page's content, or the description of the category or tag on show |
| **Results Count** | WooCommerce's line that counts the products shown |
| **Sorting Dropdown** | WooCommerce's sorting menu |
| **Columns Switcher** | Buttons that switch the products between a list and a number of columns |
| **Filters** | Lets customers narrow the products, with **Choices**, **Price**, **Rating**, **Availability** and **Active Filters** inside. See [Product Filters](product-filters.md) |
| **Active Filters** | What the products are filtered by, each with a cross that removes it. It can also go inside **Filters** |
| **Filters Toggle** | A button that shows and hides the layout's **Filters**, or its **Widget Area** |
| **Notices** | WooCommerce's messages, such as a product added to the cart |
| **Free Shipping Bar** | The progress bar toward free shipping |
| **Product Categories** | The product categories, each in the **Category Card** |
| **Products Loop** | The products, each in a product card. It holds the **Query**, **Product Categories**, **Pagination** and **No Products** |
| **WooCommerce Hook** | What plugins add to one of the catalog's WooCommerce hooks |

The Core elements are described on [Elements](../../../builder/elements.md). The settings every element shares, such as **Margin**, **Visible On** and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md).

The catalog has no **Taxonomy Filter**. To let customers filter the products, add **Filters** (see [Product Filters](product-filters.md)). WooCommerce's own filter widgets work too, in the sidebar's widget area.

{% hint style="info" %}
An element shows nothing where a plugin removes the WooCommerce output it stands for. For example, a plugin that removes the result count also hides **Results Count**. What plugins add to the page, and the **WooCommerce Hook** element, are covered on [Plugins on Store Pages](../plugins-on-store-pages.md).
{% endhint %}

#### Page Title and Archive Description

* **Page Title**: **Tag**, **Heading 1** by default, and **Color** on the **Style** tab.
* **Archive Description**: **Color** on the **Style** tab.

#### Results Count and Sorting Dropdown

Both are WooCommerce's own and have no options. The order the dropdown starts on is the **Query**'s **Order By** (see [Choose which products are listed](#choose-which-products-are-listed)).

#### Columns Switcher

**Views** sets what the switcher offers: **List**, and **2 Columns** to **6 Columns**. **List**, **3 Columns** and **4 Columns** are ticked by default. **List** shows the products in the [List Product Card](product-card.md).

* The switcher shows on desktop only.
* A customer's pick is remembered for their next visit.
* It shows nothing on a page that lists no products.

#### Filters Toggle

It shows and hides the layout's **Filters**, or its **Widget Area** where it has no Filters.

* **Toggle Action**: **Sidebar** (the default) hides and shows them in place. **Off-Canvas** opens them in a drawer. On tablets and phones it's always a drawer.
* **Active Filters Indicator**: on by default. A dot marks the button while the products are filtered.
* **Show Text** and **Hide Text**: the button's labels, *Show Filters* and *Hide Filters* when empty.
* **Sidebar** section, for **Sidebar**:
  * **Default State**: **Show Sidebar** (the default) or **Hide Sidebar**.
  * **Animate Sidebar**: on by default. A masonry products grid doesn't animate.
* **Off-Canvas** section: **Title**, the drawer's heading.

The button shows only where the layout holds **Filters**, or a **Widget Area** with widgets in it.

#### Notices and Free Shipping Bar

**Notices** has no options. A layout without it still shows WooCommerce's messages, above the layout.

**Free Shipping Bar** has no options. It shows while **General Settings** -> **Free Shipping Bar** is on and a free shipping method with a minimum amount applies. See [Free Shipping Bar](../general-settings/free-shipping-bar.md).

***

### Products Loop

The **Products Loop** lists the products in the **Grid Product Card**, or in the **List Product Card** for the list view.

In the **Layout** section:

* **View**: **Grid** (the default) or **List**. **List** shows one product per row.
* **Columns** (per device): 3, 2 and 1 by default.
* **Gap** (per device): the space between the products, 24px when empty.
* **Masonry Layout**, with **Layout Mode**: **Masonry** or **Fit Rows**. A list is never masonry.

A pick in the **Columns Switcher** overrides **View** and the desktop **Columns** for that customer.

The loop always holds four parts. You can't remove them, but you can hide all except the **Query** with **Hide** in their settings:

* **Query** decides which products are listed.
* **Product Categories** shows categories as the first items of the grid.
* **Pagination** links to the next pages.
* **No Products** shows WooCommerce's message where there is nothing to list.

<figure><img src="../../../.gitbook/assets/product-catalog-products-loop.png" alt="The Products Loop in the dock, holding Query, Product Categories, Pagination and No Products"><figcaption><p>Products Loop in the dock</p></figcaption></figure>

#### Choose which products are listed

Open the **Products Loop** in the dock and click **Query**.

* **Products Per Page**, under **Products**: 12 by default. **-1** shows all.
* **Offset**: the number of products skipped from the start.
* **Order By**, under **Order**: **Default**, **Menu Order**, **Popularity**, **Average Rating**, **Latest**, **Price: Low to High** or **Price: High to Low**. **Default** follows WooCommerce's **Default product sorting**, in **General Settings** -> **Catalog Options**.

**Order By** is the order the shop starts in, and the **Sorting Dropdown** shows it selected. A customer's own pick in the dropdown still wins.

#### Product Categories

**Product Categories** shows product categories, each in the [Category Card](category-card.md). It's a part of the Products Loop, and you can also add it anywhere else in the layout.

* **Show**: **Auto** (the default) follows WooCommerce's **Shop page display** and **Category display**, in **General Settings** -> **Catalog Options**. **Always** shows them on the first page of the shop and of each category, never on a search or on filtered products.
* **Columns** (per device) and **Gap** (per device): only where the element stands outside a Products Loop. Inside one, the categories take the loop's columns and gap.

#### Pagination

Pagination shows only when the products take more than one page. Its options are the blog's: **Type** (**Numbers** or **Load More**), **Display Type**, **Infinite Scroll**, **Loading Effect**, **Alignment**, and the **Numbers** and **Load More Button** sections on the **Style** tab. See [Pagination](../../blog/archive-page.md#pagination) on the blog's Archive Page.

***

### The sidebar and the Filters Toggle

The shop's sidebar is a column of the layout that holds a **Widget Area**, [**Filters**](product-filters.md) or both. The **Sidebar** template has one with a **Widget Area**.

* Left on **Default**, the Widget Area shows the **Shop Archive** widget area. Fill it under **Appearance** -> **Widgets**.
* Its column's width and place in the row decide where it sits. To show it on the left, drag its column before the products' column. See [Move an element](../../../builder/README.md#move-an-element).
* A Widget Area without widgets takes no room, and the **Filters Toggle** beside it hides too.

To add a sidebar to the **Standard** template, whose products sit in a group:

1. Open **WooCommerce** -> **Product Catalog**.
2. Click **Add Row or Group**, then **Row**, and add two columns to the new row.
3. Drag the **WooCommerce Hook**, **Notices** and **Products Loop** from the products' group into the first column, then remove the empty group.
4. Add a **Widget Area**, or **Filters**, to the second column.
5. Optional: add a **Filters Toggle** to the toolbar row.
6. Click **Publish**.

Or apply the **Sidebar** template, which replaces the whole layout.

{% content-ref url="../../../general/sidebars/widget-areas.md" %}
[widget-areas.md](../../../general/sidebars/widget-areas.md)
{% endcontent-ref %}

***

### Catalog Mode

**Catalog Mode** turns the store into a catalog: customers can view products and their images, but can't add them to the cart or check out.

1. Open **WooCommerce** -> **General Settings** -> **Catalog Options**.
2. Turn on **Catalog Mode**.
3. Optional: turn on **Hide Prices**.
4. Click **Publish**.

While it's on:

* The add to cart buttons and forms are gone, from the product cards and the product page alike, and the [Buy Now](../general-settings/buy-now.md) button with them.
* The cart and checkout pages send visitors to the shop page.
* With **Hide Prices** on, no product shows a price anywhere on the site.

**Hide Prices** shows only while **Catalog Mode** is on.

***

### Catalog views

A catalog view is another layout for some of the catalog's pages, for example one product category. Each view has its own **Catalog Layout**, **Grid Product Card**, **List Product Card** and **Category Card**, and shows where its **Display Conditions** match.

1. Open **WooCommerce** -> **Product Catalog**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title** and click **Duplicate**.
4. Set the view's **Display Conditions**. For one product category, pick **WooCommerce** -> **Is** -> **Product Category Archive**, then the category. With none chosen, it matches every product category.
5. Change its layout and its cards.
6. Click **Publish**.

The section then lists **Default Catalog**, each view with its switch, and **Add Catalog View**.

The [Catalog Options](../general-settings/README.md#catalog-options) apply to every view. Two of them can be overridden for one view, in its layout:

* **Default product sorting**, with **Order By** in the **Products Loop**'s **Query**. See [Choose which products are listed](#choose-which-products-are-listed).
* **Shop page display** and **Category display**, with **Show** set to **Always** in **Product Categories**. See [Product Categories](#product-categories).

{% hint style="info" %}
A copy takes the layout and the cards you published in the view it's made from. In a view made with **Add Catalog View**, the List Product Card and the Category Card are the ones of **Default Catalog** until you change them there.
{% endhint %}

How views are added, ordered and matched is covered on Views:

{% content-ref url="../../../builder/views.md" %}
[views.md](../../../builder/views.md)
{% endcontent-ref %}

***

### Related pages

{% content-ref url="product-card.md" %}
[product-card.md](product-card.md)
{% endcontent-ref %}

{% content-ref url="category-card.md" %}
[category-card.md](category-card.md)
{% endcontent-ref %}

{% content-ref url="product-filters.md" %}
[product-filters.md](product-filters.md)
{% endcontent-ref %}

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}

{% content-ref url="../plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](../plugins-on-store-pages.md)
{% endcontent-ref %}
