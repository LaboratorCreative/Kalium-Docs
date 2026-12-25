---
description: Lay out the shop page and every product archive in the builder, with templates, the Products Loop, a sidebar and layouts for single categories.
---

# Product Catalog

The Product Catalog is the layout of every page that lists your products: the shop page, a product search, and the archive of each product category, tag, brand and attribute.

<figure><img src="../../../.gitbook/assets/product-catalog-overview.png" alt="The Product Catalog section: 1 marks the Catalog Layout card, 2 the Cards heading with Grid Product Card, List Product Card and Category Card, 3 the Catalog Mode setting, which is now in General Settings, 4 the builder docked under the shop preview"><figcaption><p>WooCommerce -> Product Catalog</p></figcaption></figure>

### Open the Product Catalog

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**. The section holds:

* **Catalog Layout**, the page's layout. It opens in the dock under the preview.
* **Cards**, with three links: **Grid Product Card**, **List Product Card** and **Category Card**. See [Product Card](product-card.md) and [Category Card](category-card.md).

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the shop page. If the builder is new to you, start with [The Builder](../../../builder/README.md).

**Catalog Mode** and WooCommerce's display and sorting settings apply to the whole catalog and are in [Catalog Options](../general-settings/catalog-options.md).

### Templates

The catalog starts from one of two templates. Both have a heading (**Breadcrumb**, **Page Title** and **Archive Description**), a toolbar (**Results Count** on the left, **Columns Switcher** and **Sorting Dropdown** on the right), then the products (a **WooCommerce Hook**, **Notices** and the **Products Loop**).

| Template | Layout |
| --- | --- |
| **Standard** | The default. The products take the full width. |
| **Sidebar** | Adds a **Filters Toggle** to the toolbar and a **Widget Area** beside the products, in a column a quarter of the row wide. On mobile, the widgets go below. |

To switch, click **Templates** in the dock and pick one. A template replaces the whole layout but leaves the cards as they are. See [Building a Layout](../../../builder/building-a-layout.md).

<figure><img src="../../../.gitbook/assets/product-catalog-templates.png" alt="The dock's Templates tab for the Product Catalog, showing Standard and Sidebar"><figcaption><p>Product Catalog templates</p></figcaption></figure>

### Elements

Besides the Core elements, such as **Breadcrumb**, **Heading**, **Text**, **Group** and **Widget Area**, a catalog layout offers these **Shop** elements:

| Element | What it shows |
| --- | --- |
| **Page Title** | The shop page's title, a category's name or the search made. **Tag** (**Heading 1** by default) and **Color** |
| **Archive Description** | The shop page's content, or the description of the category or tag on show. **Color** |
| **Results Count** | WooCommerce's line that counts the products shown |
| **Sorting Dropdown** | WooCommerce's sorting menu |
| **Columns Switcher** | Buttons that switch the products between a list and a number of columns |
| **Filters** | Lets customers narrow the products. See [Product Filters](product-filters.md) |
| **Active Filters** | What the products are filtered by. It can also go inside **Filters** |
| **Filters Toggle** | A button that shows and hides the layout's **Filters**, or its **Widget Area** |
| **Notices** | WooCommerce's messages, such as a product added to the cart. A layout without it shows them above the layout |
| **Free Shipping Bar** | The progress bar toward free shipping. See [Free Shipping Bar](../general-settings/free-shipping-bar.md) |
| **Product Categories** | The product categories, each in the **Category Card** |
| **Products Loop** | The products, each in a product card |
| **WooCommerce Hook** | What plugins add to one of the catalog's hooks. See [Plugins on Store Pages](../plugins-on-store-pages.md) |

An element that shows nothing takes no room, and it shows nothing where a plugin removes the WooCommerce piece it stands for. The settings every element shares, such as **Margin** and **Visible On**, are on [Element Settings](../../../builder/element-settings.md).

#### Columns Switcher

**Views** sets what the switcher offers: **List**, and **2 Columns** to **6 Columns**. **List**, **3 Columns** and **4 Columns** are ticked by default. **List** shows the products in the **List Product Card**.

The switcher shows on desktop only, and a customer's pick is remembered for their next visit.

#### Filters Toggle

The toggle shows and hides the layout's **Filters**, or its **Widget Area** where the layout has no Filters. With neither, or with a Widget Area that has no widgets, the button doesn't show.

* **Toggle Action**: **Sidebar** (the default) hides and shows them in place. **Off-Canvas** opens them in a drawer. On tablets and phones it's always a drawer.
* **Active Filters Indicator**: a dot on the button while the products are filtered. On by default.
* **Show Text** and **Hide Text**: the button's labels, *Show Filters* and *Hide Filters* when empty.
* **Default State** (for **Sidebar**): **Show Sidebar** (the default) or **Hide Sidebar**. A visitor's own toggle is remembered.
* **Animate Sidebar** (for **Sidebar**): on by default. A masonry grid doesn't animate.
* **Title** (for **Off-Canvas**): the drawer's heading.

{% hint style="warning" %}
Screenshot needed: open the shop page of a store whose catalog uses the Sidebar template. Show: the toolbar row with Results Count, the Filters Toggle button, the Columns Switcher and the Sorting Dropdown, numbered 1 to 4, cropped to the toolbar and the first row of products. Caption: "The catalog's toolbar".
{% endhint %}

### Products Loop

The **Products Loop** lists the products in the **Grid Product Card**, or in the **List Product Card** as a list.

* **View**: **Grid** (the default) or **List**, one product per row.
* **Columns** (per device): 3, 2 and 1 by default.
* **Gap** (per device): 24px when empty.
* **Masonry Layout**, with **Layout Mode**: **Masonry** or **Fit Rows**. A list is never masonry.

WooCommerce's own columns and rows settings aren't in the Customizer: the loop sets the columns, and its **Query** the number of products. A customer's pick in the **Columns Switcher** overrides **View** and the desktop **Columns** for them.

The loop always holds four parts. You can't remove them, but all except the **Query** can be hidden with **Hide** in their settings.

<figure><img src="../../../.gitbook/assets/product-catalog-products-loop.png" alt="The Products Loop in the dock, holding Query, Product Categories, Pagination and No Products"><figcaption><p>Products Loop in the dock</p></figcaption></figure>

#### Query

Which products are listed:

* **Products Per Page**: 12 by default. **-1** shows all.
* **Offset**: the number of products skipped from the start.
* **Order By**: **Default**, **Menu Order**, **Popularity**, **Average Rating**, **Latest**, **Price: Low to High** or **Price: High to Low**. **Default** follows **Default product sorting** in [Catalog Options](../general-settings/catalog-options.md).

**Order By** is the order the shop starts in, and the **Sorting Dropdown** shows it selected. A customer's own pick in the dropdown wins.

#### Product Categories

The product categories, each in the [Category Card](category-card.md), as the first items of the grid. You can also add the element anywhere else in the layout.

* **Show**: **Auto** (the default) follows **Shop page display** and **Category display** in [Catalog Options](../general-settings/catalog-options.md). **Always** shows the categories on the first page of the shop and of each category, never on a search or on filtered products.
* **Columns** and **Gap** (per device): only where the element stands outside a Products Loop. Inside one, the categories take the loop's.

#### Pagination and No Products

**Pagination** shows when the products take more than one page. Its options are the blog's, such as **Type** (**Numbers** or **Load More**) and **Infinite Scroll**. See [Archive Page](../../blog/archive-page.md).

**No Products** shows WooCommerce's message where there is nothing to list.

### Add a sidebar

The shop's sidebar is a column of the layout that holds a **Widget Area**, **Filters** or both. The **Sidebar** template comes with one. To add one to the **Standard** template:

1. Click **Add Row or Group**, then **Row**, and add two columns to the new row.
2. Drag the **WooCommerce Hook**, **Notices** and **Products Loop** from the products' group into the first column, then remove the empty group.
3. Add a **Widget Area** or **Filters** to the second column.
4. Optional: add a **Filters Toggle** to the toolbar row.
5. Click **Publish**.

Left on **Default**, the Widget Area shows the **Shop Archive** widget area, filled under **Appearance** -> **Widgets**. To show the sidebar on the left, drag its column before the products' column. See [Widget Areas](../../../general/sidebars/widget-areas.md).

### A layout for one category

A catalog view is another layout for some of the catalog's pages, with its own **Catalog Layout**, product cards and **Category Card**.

1. Click **Duplicate**, the copy icon in the section's title bar.
2. Enter a **Title** and click **Duplicate**.
3. Set the view's **Display Conditions**. For one product category, pick **WooCommerce** -> **Is** -> **Product Category Archive**, then the category.
4. Change its layout and its cards, and click **Publish**.

The section then lists **Default Catalog**, each view with its switch, and **Add Catalog View**. A copy takes the layout and the cards of the view it's made from. See [Views](../../../builder/views.md).

Next, let customers narrow the products:

{% content-ref url="product-filters.md" %}
[product-filters.md](product-filters.md)
{% endcontent-ref %}
