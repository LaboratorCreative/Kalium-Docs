---
description: >-
  Let visitors save products to a wishlist, show the list on a page, in a
  sidebar or as a carousel, and link to it from the header.
---

# Wishlist

Kalium has a wishlist of its own, with no plugin. A heart on product cards and on the product page saves a product, and the **Wishlist Page** lists the saved ones, each with **Add to Cart**. This page covers turning it on, the Customizer's **Wishlist** options, the wishlist button, the list and its four views, the **Wishlist** block and shortcode, and the header's **Wishlist** link.

<figure><img src="../../../.gitbook/assets/wishlist-page.png" alt="A store's Wishlist Page: four saved books in a table, each with its image, name, price, stock status and a button, a remove button on the row the pointer is on, and a heart with the number 4 beside the cart in the header"><figcaption><p>The Wishlist Page</p></figcaption></figure>

***

### Turn on the wishlist

The wishlist is off by default.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Wishlist**.
3. Pick the **Wishlist Page**, a page of your site that will list the saved products.

The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/wishlist-settings.png" alt="The Shop settings with the Wishlist switch on, Wishlist Page set to a page named Wishlist, Available To set to Everyone and Cookie Lifetime at 30 days"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

Turning **Wishlist** on shows its options:

* **Wishlist Page**: the page that lists the saved products. **None** by default.
* **Available To**: **Everyone** (the default) or **Logged-in Users**. With **Logged-in Users**, guests see no wishlist buttons, and where the list would be they read *Log in to see your wishlist.* with a **Log in** button to the My Account page.
* **Cookie Lifetime**: how many days a guest's wishlist is kept after its last change, from 1 to 365, 30 by default. It shows while **Available To** is **Everyone**.

With **Wishlist** off, the Customizer's **Wishlist** section asks you to turn it on, the wishlist's elements are grayed out in the builder, and the block and the shortcode show nothing on the site.

***

### Whose list it is

* **A guest's list is kept in the browser**, for **Cookie Lifetime** days after its last change.
* **A customer's list is kept in their account**, on every device they log in from. Logging in adds the list they saved as a guest to the account's.
* **A list holds up to 100 products.** Saving one more drops the oldest.
* **A product that is deleted or no longer published leaves the list.**

***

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

***

### The wishlist button

The **Wishlist** element shows the button that saves a product.

* **On product cards.** Five Grid Product Card templates hold it: **Athens**, **London**, **Paris**, **Prague** and **Vienna**. So do three List Product Card templates: **Lisbon**, **Oslo** and **Tallinn**. You can add it to any other card. See [Product Card](../product-catalog/product-card.md#wishlist).
* **On the product page.** All four templates hold it, after **Add to Cart**. See [Product Page](../product-page.md).

<figure><img src="../../../.gitbook/assets/wishlist-product-card.png" alt="A product card with the pointer on the heart in the corner of its image, and Add to wishlist shown above it"><figcaption><p>The wishlist button on a card</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wishlist-product-page.png" alt="A product page's summary with a filled heart and Remove from wishlist under the Add to cart button"><figcaption><p>A saved product on its page</p></figcaption></figure>

Each **Wishlist** element can pick its own **Icon** and **Added Icon**, in its **Icon** section, and an **Icon** color for **Normal**, **Hover** and **Added**, in **Style** -> **Button**. They show while the element's **Structure** has an icon. When empty, they take the Customizer's.

**Catalog Mode** hides every **Wishlist** element.

***

### The Wishlist Page

The page you picked lists the saved products after its own content, the newest first, as a table laid out like the cart's: the product's image, name, price, stock status and **Add to Cart**. A row's remove button shows when you point at the row, as in the cart.

* **A removed product leaves at once**, without a reload.
* **With nothing saved**, the page reads *Your wishlist is empty.* with a **Browse products** button to the shop.
* **To place the list yourself**, add the **Wishlist** block or the `[kalium_wishlist]` shortcode to the page's content. The page then shows the list there, once.
* **Catalog Mode** hides the **Add to Cart** column, and **Hide Prices** the **Price** column.

***

### Views

The list shows in one of four views, wherever the block, the shortcode or the **Wishlist Products** element places it:

| View | What it shows |
| --- | --- |
| **Table** | The table of the **Wishlist Page**, with **Add to Cart** on each row |
| **List** | A short list of image, name and price, made for a sidebar, with a **View wishlist** link below it |
| **Grid** | The store's product cards, in columns |
| **Carousel** | The same cards as slides, with arrows |

* **Grid** and **Carousel** show the **Grid Product Card** of **Default Catalog**, with a remove button on the card's corner.
* **A view that shows fewer products than are saved** ends with a **View wishlist** link and the number saved, such as *View wishlist (7)*.
* **The View wishlist link** shows once a **Wishlist Page** is picked, and not on that page itself.
* **Every list on a page follows a change.** Removing a product, or saving one from a card on the same page, updates the lists without a reload.

<figure><img src="../../../.gitbook/assets/wishlist-view-list.png" alt="A sidebar widget titled Your wishlist with three books, each with its image, name, price and a remove button, and a View wishlist (4) link below"><figcaption><p>The List view in a sidebar, showing three of four saved products</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wishlist-view-carousel.png" alt="Three product cards side by side under the heading Saved in your wishlist, each with a remove button on its corner, and arrows on the first and the last card"><figcaption><p>The Carousel view, three slides at a time</p></figcaption></figure>

***

### The Wishlist block

The **Wishlist** block, in the **Kalium** category of the block editor, shows the list in a page, a sidebar or any other widget area. It's offered while WooCommerce is active, and a page can hold more than one.

Its **Settings** panel:

* **View**: **Table** (the default), **List**, **Grid** or **Carousel**.
* **Columns** (per device), for **Grid**, named **Slides to Show** for **Carousel**: 1 to 6, 4 by default. When unset, a tablet shows up to 2 and a phone 1.
* **Products to Show**: how many of the newest saved products show, up to 24. 0 (the default) shows them all.
* **Title**: a heading above the products.
* **Hide when Empty**: shows nothing until the visitor saves a product. A widget that holds only the block hides with it. Off by default.

<figure><img src="../../../.gitbook/assets/wishlist-block-settings.png" alt="A Wishlist block's Settings panel, with View set to Grid, Columns at 4, Products to Show at 0, an empty Title and Hide when Empty off"><figcaption><p>Wishlist -> Settings</p></figcaption></figure>

In the editor, the block shows the store's newest products as a sample, since your own wishlist is usually empty, and a carousel shows as one row. While **Wishlist** is off, the block says so.

#### Show the wishlist in a sidebar

1. Go to **Appearance** -> **Widgets**.
2. Add the **Wishlist** block to a widget area.
3. Set **View** to **List**, and **Products to Show** to a few, such as 4.
4. Add a **Title**, such as *Your wishlist*.
5. Turn on **Hide when Empty** to show the widget only to visitors who saved a product.

***

### The shortcode

`[kalium_wishlist]` shows the list wherever shortcodes work, with the block's settings as attributes:

| Attribute | Values | Default |
| --- | --- | --- |
| `view` | `table`, `list`, `grid` or `carousel` | `table` |
| `limit` | How many products show, the newest first. `0` shows them all | `0` |
| `columns` | The columns of a grid or the slides of a carousel, `1` to `6`. A tablet shows up to 2 and a phone 1 | `4` |
| `title` | A heading above the products | None |
| `hide_empty` | `yes` shows nothing until the visitor saves a product | `no` |

```
[kalium_wishlist view="grid" limit="4" title="Your wishlist"]
```

See [Shortcodes](../../../other/shortcodes.md) for where shortcodes work.

***

### The Wishlist Products element

**Wishlist Products** shows the list in a builder layout. The **Product Page**, **Cart Page**, **Empty Cart Page** and **Account Page** layouts offer it, and a layout can hold more than one. For example, add it to **Empty Cart Layout** to show a customer's saved products under the empty cart message.

* **Title** and **Hide when Empty**, as on the block.
* **View**: **Grid** by default.
* **Products to Show**: 4 by default.
* **Columns** (per device), for **Grid** and **Carousel**: 4, 2 and 1 by default.

<figure><img src="../../../.gitbook/assets/wishlist-products-empty-cart.png" alt="An empty cart page: the empty cart message and Browse products button, then the heading Saved in your wishlist over four product cards, each with a remove button on its corner"><figcaption><p>Wishlist Products as a grid in Empty Cart Layout</p></figcaption></figure>

In any other layout, a **Text** element holding `[kalium_wishlist]` shows the list.

***

### The header's Wishlist link

The header's **Wishlist** element is a link to the **Wishlist Page**, with the number of saved products on its icon. The header, the footer and the menu panels list it, grayed out until **Wishlist** is on and a **Wishlist Page** is picked. See [Header Elements](../../../general/header/header-layout/elements.md#wishlist).

***

### Caching

Pages that show the wishlist button, the header's link or a list can be cached like any other page. Each prints the same for every guest, and the browser marks the saved products, fills in the number and loads the guest's list. Only the **Wishlist Page** is kept out of page caches and search engines.

***

### How many customers saved a product

While **Wishlist** is on, **Products** -> **All Products** has a **Wishlists** column, and each product's **Publish** box a **Wishlists** count: how many customers saved it. Guests' lists stay in their browsers and aren't counted. **Screen Options** can hide the column.

***

### YITH WooCommerce Wishlist

With the YITH WooCommerce Wishlist plugin active:

* **While Kalium's Wishlist is off**, the product card's **Wishlist** element shows YITH's button, and everything stays YITH's.
* **While it's on**, Kalium's wishlist takes YITH's place. YITH's buttons leave product cards and the product page, and its scripts and styles load only on pages that show one of its shortcodes or blocks. On the **Wishlist Page**, YITH's wishlist shortcode or block shows Kalium's list. Elsewhere, YITH's shortcodes and its own wishlist page keep working.

***

### Common questions

<details>

<summary>The Wishlist element is grayed out in the builder.</summary>

**Wishlist** is off in **Kalium** -> **Settings** -> **Shop**. The header's **Wishlist** also needs a **Wishlist Page** picked there.

</details>

<details>

<summary>The Wishlist Page shows no list.</summary>

**Wishlist Page**, in **Kalium** -> **Settings** -> **Shop**, names another page or none, or the page isn't published.

</details>

<details>

<summary>The Wishlist Page shows YITH's wishlist.</summary>

The page that holds YITH's shortcode isn't the one **Wishlist Page** names in **Kalium** -> **Settings** -> **Shop**. Pick it there, and it shows Kalium's list in place of YITH's.

</details>

<details>

<summary>The header's Wishlist shows no number.</summary>

Nothing is saved yet, its **Badge** is off, or its **Icon** was cleared while it has a **Label**. The number sits on the icon. For a guest, the browser fills the number in a moment after the page shows.

</details>

<details>

<summary>A wishlist in the sidebar shows the whole table.</summary>

Set the block's **View** to **List**, and **Products to Show** to a few.

</details>

<details>

<summary>Guests see no wishlist buttons.</summary>

**Available To** is **Logged-in Users** in **Kalium** -> **Settings** -> **Shop**.

</details>

<details>

<summary>The Wishlist block shows products nobody saved.</summary>

That's its sample in the editor. On the site, the block shows each visitor's own list.

</details>

<details>

<summary>Open Wishlist removes the product instead.</summary>

No **Wishlist Page** is picked in **Kalium** -> **Settings** -> **Shop**.

</details>

<details>

<summary>A saved product left the wishlist.</summary>

It was deleted or is no longer published, the list passed 100 products, or a guest's **Cookie Lifetime** ran out. A guest's list is kept in one browser only.

</details>

{% content-ref url="../product-catalog/product-card.md" %}
[product-card.md](../product-catalog/product-card.md)
{% endcontent-ref %}

{% content-ref url="../../../general/header/header-layout/elements.md" %}
[elements.md](../../../general/header/header-layout/elements.md)
{% endcontent-ref %}
