---
description: >-
  Let visitors compare products side by side, in a dialog or on a page of your
  own, with a bar that holds the products they marked and a link in the header.
---

# Compare

Visitors mark products with a **Compare** button on product cards and on the product page. A bar at the bottom of the window holds the marked ones, and a table shows them side by side, with their price, **Add to Cart** and the attributes they share. Kalium's comparison needs no plugin.

<figure><img src="../../../.gitbook/assets/compare-dialog.png" alt="A dialog titled Compare Products over a store's page: three books side by side, each with its image, a remove button, name, price and Add to cart, then rows for rating, description, availability, author, format and ISBN, with an Only show differences checkbox and a Clear all link above"><figcaption><p>The comparison in its dialog</p></figcaption></figure>

### Turn on Compare

Turn on **Compare** in **Kalium** -> **Settings** -> **Shop** (see [Turn shop features on](README.md#turn-shop-features-on)). The comparison then opens in a dialog and holds up to four products. Three options under the switch change that:

<figure><img src="../../../.gitbook/assets/compare-settings.png" alt="The Shop settings with the Compare switch on, Open In set to Page, Compare Page set to a page named Compare and Maximum Products at 4"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

* **Open In**: **Dialog** (the default) opens the comparison over the page the visitor is on, and **Page** on the **Compare Page**.
* **Compare Page** (shown while **Open In** is **Page**): the page that shows the comparison. **None** by default, and the dialog opens until you pick one.
* **Maximum Products**: how many products a comparison holds, from 2 to 10, 4 by default.

### Customizer options

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Compare**.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/compare-customizer-general.png" alt="The Compare section's General tab, with Icon as two arrows, Added Icon as a check mark, and Rows with every box checked but SKU"><figcaption><p>WooCommerce -> General Settings -> Compare</p></figcaption></figure>

* **Icon**: the button's icon, two arrows by default. Pick another from the icon packs, or upload your own.
* **Added Icon**: the icon of a marked product, a check mark by default.
* **Rows**: what the table shows below each product's price and **Add to Cart**. Every row but **SKU** is on by default. See [What the comparison shows](#what-the-comparison-shows).
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/compare-customizer-style.png" alt="The Compare section's Style tab, with Color, Added Color, Bar Background and Bar Text, all unset"><figcaption><p>WooCommerce -> General Settings -> Compare -> Style</p></figcaption></figure>

* **Color**: the icon's color. When empty, the icon keeps the button's color.
* **Added Color**: the icon's color on a marked product. When empty, it takes **Color**.
* **Bar Background** and **Bar Text**: the colors of the bar at the bottom of the window. When empty, it takes the site's own.
{% endtab %}
{% endtabs %}

### The Compare button

The **Compare** element is the button that marks a product, and a second click takes the product out. Its text stays *Compare*, and its icon shows whether the product is marked.

All four Product Page templates hold it, beside the wishlist button after **Add to Cart**. So do five Grid Product Card templates (**Athens**, **London**, **Paris**, **Prague** and **Vienna**) and three List Product Card templates (**Lisbon**, **Oslo** and **Tallinn**), and you can add it to any other card. Where a template shows it on hover on a desktop, tablets and phones show it all the time.

<figure><img src="../../../.gitbook/assets/compare-product-card.png" alt="A product card with the pointer on the Compare button in the corner of its image, beside the wishlist and cart buttons, and Compare shown above it"><figcaption><p>The Compare button on a card</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compare-product-page.png" alt="A product page's summary with Add to wishlist and, beside it, Compare with a check mark under the Add to cart button"><figcaption><p>A marked product on its page</p></figcaption></figure>

The element has the options of [the wishlist button](wishlist.md#the-wishlist-button): its structure, its own **Icon** and **Added Icon**, and the colors of a marked product on the **Added** tab. Its tooltip option reads **Tooltip on Add to Compare**.

**Catalog Mode** keeps the button, so visitors can compare the products of a store that doesn't sell online.

### The bar

Once a product is marked, a bar shows at the bottom of the window with the marked products' images, each with a remove button, how many there are, such as *3 of 4*, a **Clear all** link, and a **Compare** button that opens the comparison. On phones it leaves the images out.

<figure><img src="../../../.gitbook/assets/compare-bar.png" alt="A store's product list with the compare bar at the bottom: the pictures of three marked books, each with a remove button, then 3 of 4, Clear all and a Compare button; the header's Compare link shows the number 3"><figcaption><p>The bar, with three products marked</p></figcaption></figure>

The bar follows the visitor from page to page. It stays away from the cart, the checkout, the account, order tracking and a page that shows the comparison, unless the visitor marks a product there.

When the comparison is full, another click adds nothing, and the bar reads *You can compare up to 4 products. Remove one to add another.*

### What the comparison shows

Each marked product has a column with its image, its name and a remove button. The column of labels stays in view while the table scrolls sideways.

| Row | What it shows |
| --- | --- |
| **Price** | The product's price |
| **Add to Cart** | The product's button. A variable product's reads **Select options** and opens the product |
| **Rating** | The stars and the number of reviews |
| **Description** | The first 30 words of the short description |
| **Availability** | **In stock**, **Available on backorder** or **Out of stock** |
| **SKU** | The product's SKU. Off by default |
| **Brand** | The product's brands, each a link to its archive |
| **Attributes** | The weight, the dimensions and the product's attributes, a row each |

**Price** and **Add to Cart** always show, except in **Catalog Mode**, which hides **Add to Cart**, and the price with **Hide Prices**. The other rows are picked in the Customizer's **Rows**.

* An attribute shows only when every compared product has it, with **Visible on the product page** checked. Products that share few attributes share few rows.
* Two attributes match when both products use the same one from **Products** -> **Attributes**, or both have a custom attribute of the same name. One of each kind doesn't match.
* A row that no product has a value for is left out. A product without a value shows a dash.
* **Only show differences**, above the table, hides the rows with the same value for every product. It shows once there is such a row.

### The Compare Page

To show the comparison on a page of its own in place of the dialog:

1. Create a page, such as one named *Compare*, and publish it.
2. Go to **Kalium** -> **Settings** -> **Shop**.
3. Set **Open In** to **Page**.
4. Pick the page in **Compare Page**.

The bar's **Compare** button then opens that page, which shows the comparison after its own content. With nothing marked, it reads *There are no products to compare.* with a **Browse products** button to the shop.

<figure><img src="../../../.gitbook/assets/compare-page.png" alt="A store's Compare Page with three books side by side and Only show differences checked: the rows left are price, rating, description, ISBN, pages and publication date"><figcaption><p>The Compare Page, showing only the differences</p></figcaption></figure>

The `[kalium_compare]` shortcode shows the visitor's comparison wherever [shortcodes](../../../other/shortcodes.md) work, whichever **Open In** you chose. It has no attributes. In the Compare Page's own content, it sets where on the page the comparison goes.

### The header's Compare link

The header's **Compare** element links to the comparison, with the number of marked products on its icon. Its **Opens** decides what a click does: **Comparison** opens the dialog or the **Compare Page**, and **Bar** shows and hides the bar. No template holds it, so add it where you want it. Its other options are on [Header Elements](../../../general/header/header-layout/elements.md).

### What else to know

* A comparison is kept in the visitor's browser for 7 days after its last change, for guests and customers alike. It isn't saved to an account, so another device starts empty.
* A product that's deleted, no longer published or given a password leaves the comparison.
* Pages with the Compare button, the bar or the header's link can be cached like any other page: the browser fills in each visitor's marked products. Only the **Compare Page** and pages with the shortcode in their content are kept out of page caches and search engines.
* Kalium doesn't check for a compare plugin. To use one, leave **Compare** off, so products don't show two Compare buttons.

Next, [Buy Now](buy-now.md) adds a button that skips the cart.
