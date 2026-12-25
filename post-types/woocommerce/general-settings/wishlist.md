---
description: >-
  Let visitors save products to a wishlist, show the list on a page, in a
  sidebar or as a carousel, and link to it from the header.
---

# Wishlist

Visitors save products with a heart on product cards and on the product page, and find them again on the **Wishlist Page**, each with **Add to Cart**. Kalium's wishlist needs no plugin.

<figure><img src="../../../.gitbook/assets/wishlist-page.png" alt="A store's Wishlist Page: four saved books in a table, each with its image, name, price, stock status and a button, a remove button on the row the pointer is on, and a heart with the number 4 beside the cart in the header"><figcaption><p>The Wishlist Page</p></figcaption></figure>

### Turn on the wishlist

Turn on **Wishlist** in **Kalium** -> **Settings** -> **Shop** (see [Turn shop features on](README.md#turn-shop-features-on)), then set the options that show under it:

<figure><img src="../../../.gitbook/assets/wishlist-settings.png" alt="The Shop settings with the Wishlist switch on, Wishlist Page set to a page named Wishlist, Available To set to Everyone and Cookie Lifetime at 30 days"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

* **Wishlist Page**: a page of your site that will list the saved products. **None** by default, so create a page and pick it here.
* **Available To**: **Everyone** (the default) or **Logged-in Users**. With **Logged-in Users**, guests see no wishlist buttons, and where the list would be they read *Log in to see your wishlist.* with a **Log in** button.
* **Cookie Lifetime** (shown while **Available To** is **Everyone**): how many days a guest's wishlist is kept after its last change, from 1 to 365, 30 by default.

A guest's list is kept in their browser. A customer's is kept in their account, on every device they log in from, and logging in adds the list they saved as a guest. A list holds up to 100 products: saving one more drops the oldest. A product that's deleted or no longer published leaves the list.

### Customizer options

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Wishlist**.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/wishlist-customizer-general.png" alt="The Wishlist section's General tab, with Icon as a heart outline, Added Icon as a filled heart and When Already Added set to Remove"><figcaption><p>WooCommerce -> General Settings -> Wishlist</p></figcaption></figure>

* **Icon**: the button's icon, a heart outline by default. Pick another from the icon packs, or upload your own.
* **Added Icon**: the icon of a saved product, a filled heart by default.
* **When Already Added**: what a click on a saved product's button does. **Remove** (the default) takes the product out of the wishlist. **Open Wishlist** goes to the **Wishlist Page**, and removes the product while no page is picked.
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/wishlist-customizer-style.png" alt="The Wishlist section's Style tab, with Color and Added Color, both unset"><figcaption><p>WooCommerce -> General Settings -> Wishlist -> Style</p></figcaption></figure>

* **Color**: the icon's color. When empty, the icon keeps the button's color.
* **Added Color**: the icon's color on a saved product. When empty, it takes **Color**.
{% endtab %}
{% endtabs %}

### The wishlist button

The **Wishlist** element is the button that saves a product. All four Product Page templates hold it, after **Add to Cart**. So do five Grid Product Card templates (**Athens**, **London**, **Paris**, **Prague** and **Vienna**) and three List Product Card templates (**Lisbon**, **Oslo** and **Tallinn**), and you can add it to any other card.

<figure><img src="../../../.gitbook/assets/wishlist-product-card.png" alt="A product card with the pointer on the heart in the corner of its image, and Add to wishlist shown above it"><figcaption><p>The wishlist button on a card</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wishlist-product-page.png" alt="A product page's summary with a filled heart and Remove from wishlist under the Add to cart button"><figcaption><p>A saved product on its page</p></figcaption></figure>

The element's options are the same on a card and on the product page:

| Where | Option | What it sets |
| --- | --- | --- |
| **Structure** | **Display Type** | **Button** or **Link**. The product page's starts as a **Link** |
| | **Structure** | **Icon and Text**, **Icon Only** or **Text Only** |
| **Icon** | **Icon** and **Added Icon** | This button's own icons. When empty, the Customizer's. They show while **Structure** has an icon |
| **Tooltip**, on cards | **Tooltip on Hover**, **Tooltip on Add to Wishlist** and **Tooltip Placement** | A tooltip for an **Icon Only** button, at the **Top**, **Bottom**, **Left** or **Right** |
| **Style** -> **Button** | **Normal**, **Hover** and **Added** | The **Background** (of a **Button**), **Text** and **Icon** colors, the last tab for a saved product. An empty **Icon** color takes the Customizer's |
| | **Border Radius** and **Full Width Button** | For a **Button** |

On a card, the button also has **Visibility**, which can show it on hover only, and **Placement**, which can put it on a corner of the image. Every card button has those two: see [Product Card Elements](../product-catalog/product-card-elements.md).

**Catalog Mode** hides every **Wishlist** element.

### The Wishlist Page

The page you picked lists the saved products after its own content, the newest first, in a table laid out like the cart's. A removed product leaves at once, without a reload.

* With nothing saved, the page reads *Your wishlist is empty.* with a **Browse products** button to the shop.
* To place the list yourself, add the **Wishlist** block or the `[kalium_wishlist]` shortcode to the page's content. The page then shows the list there, once.
* **Catalog Mode** hides the **Add to Cart** column, and **Hide Prices** the **Price** column.

### Show the wishlist elsewhere

Three things show the list outside the Wishlist Page, with the same settings:

* The **Wishlist** block, in the **Kalium** category of the block editor, for a page, a sidebar or any other widget area.
* The `[kalium_wishlist]` shortcode, wherever [shortcodes](../../../other/shortcodes.md) work.
* The **Wishlist Products** element, in the **Product Page**, **Cart Page**, **Empty Cart Page** and **Account Page** layouts.

| Setting | Shortcode attribute | What it sets | Default |
| --- | --- | --- | --- |
| **View** | `view` | **Table**, **List**, **Grid** or **Carousel** (`table`, `list`, `grid`, `carousel`) | **Table**. The element's is **Grid** |
| **Products to Show** | `limit` | How many of the newest saved products show. 0 shows them all | 0. The element's is 4 |
| **Columns** (per device), named **Slides to Show** for a carousel | `columns` | The columns of a grid or the slides of a carousel, 1 to 6 | 4, with up to 2 on a tablet and 1 on a phone |
| **Title** | `title` | A heading above the products | None |
| **Hide when Empty** | `hide_empty="yes"` | Shows nothing until the visitor saves a product. A widget that holds only the block hides with it | Off |

```
[kalium_wishlist view="grid" limit="4" title="Your wishlist"]
```

The four views:

| View | What it shows |
| --- | --- |
| **Table** | The table of the **Wishlist Page**, with **Add to Cart** on each row |
| **List** | A short list of image, name and price, made for a sidebar |
| **Grid** | The **Grid Product Card** of **Default Catalog**, in columns, with a remove button on each card's corner |
| **Carousel** | The same cards as slides, with arrows |

A view that shows fewer products than are saved ends with a **View wishlist** link and the number saved, such as *View wishlist (7)*. Every list on a page follows a change: removing a product, or saving one from a card on the same page, updates the lists without a reload.

<figure><img src="../../../.gitbook/assets/wishlist-view-list.png" alt="A sidebar widget titled Your wishlist with three books, each with its image, name, price and a remove button, and a View wishlist (4) link below"><figcaption><p>The List view in a sidebar, showing three of four saved products</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wishlist-view-carousel.png" alt="Three product cards side by side under the heading Saved in your wishlist, each with a remove button on its corner, and arrows on the first and the last card"><figcaption><p>The Carousel view, three slides at a time</p></figcaption></figure>

#### In a sidebar

1. Go to **Appearance** -> **Widgets**.
2. Add the **Wishlist** block to a widget area.
3. Set **View** to **List**, and **Products to Show** to a few, such as 4.
4. Add a **Title**, such as *Your wishlist*.
5. Turn on **Hide when Empty** to show the widget only to visitors who saved a product.

<figure><img src="../../../.gitbook/assets/wishlist-block-settings.png" alt="A Wishlist block's Settings panel, with View set to Grid, Columns at 4, Products to Show at 0, an empty Title and Hide when Empty off"><figcaption><p>Wishlist -> Settings</p></figcaption></figure>

In the editor, the block shows the store's newest products as a sample, since your own wishlist is usually empty.

#### In a store layout

Add **Wishlist Products** to a layout that offers it. In **Empty Cart Page**, for example, it shows a customer's saved products under the empty cart message. In any other layout, a **Text** element holding `[kalium_wishlist]` shows the list.

<figure><img src="../../../.gitbook/assets/wishlist-products-empty-cart.png" alt="An empty cart page: the empty cart message and Browse products button, then the heading Saved in your wishlist over four product cards, each with a remove button on its corner"><figcaption><p>Wishlist Products as a grid in Empty Cart Layout</p></figcaption></figure>

### The header's Wishlist link

The header's **Wishlist** element links to the **Wishlist Page**, with the number of saved products on its icon. It's grayed out until **Wishlist** is on and a **Wishlist Page** is picked. Its options are on [Header Elements](../../../general/header/header-layout/elements.md).

### What else to know

* Pages with the wishlist button, the header's link or a list can be cached like any other page: the browser fills in each visitor's saved products. Only the **Wishlist Page** is kept out of page caches and search engines.
* While **Wishlist** is on, **Products** -> **All Products** has a **Wishlists** column, and each product's **Publish** box a **Wishlists** count: how many customers saved it. Guests' lists aren't counted.

### YITH WooCommerce Wishlist

With the YITH WooCommerce Wishlist plugin active, which wishlist shows depends on Kalium's switch:

* While **Wishlist** is off, everything stays YITH's. The product card's **Wishlist** element shows a button that saves to YITH's list, with the labels set in YITH's settings and Kalium's heart icons. It has no **Icon** section and no **Added** tab. On the product page, YITH prints its own button.
* While **Wishlist** is on, Kalium's wishlist takes YITH's place. YITH's buttons leave product cards and the product page, and its scripts and styles load only on pages that show one of its shortcodes or blocks. On the **Wishlist Page**, YITH's wishlist shortcode or block shows Kalium's list. Elsewhere, YITH's shortcodes and its own wishlist page keep working.

Next, [Compare](compare.md) lets visitors put products side by side.
