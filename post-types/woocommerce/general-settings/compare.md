---
description: >-
  Let visitors compare products side by side, in a dialog or on a page of your
  own, with a bar that holds the products they marked and a link in the header.
---

# Compare

Kalium has a product comparison of its own, with no plugin. A **Compare** button on product cards and on the product page marks a product, a bar at the bottom of the window holds the marked ones, and a table shows them side by side, with their price, **Add to Cart** and the attributes they share. This page covers turning it on, the Customizer's **Compare** options, the button, the bar, what the table shows, the **Compare Page** and its shortcode, and the header's **Compare** link.

<figure><img src="../../../.gitbook/assets/compare-dialog.png" alt="A dialog titled Compare Products over a store's page: three books side by side, each with its image, a remove button, name, price and Add to cart, then rows for rating, description, availability, author, format and ISBN, with an Only show differences checkbox and a Clear all link above"><figcaption><p>The comparison in its dialog</p></figcaption></figure>

***

### Turn on Compare

Compare is off by default.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Compare**.

To start with, the comparison opens in a dialog and holds up to four products. The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/compare-settings.png" alt="The Shop settings with the Compare switch on, Open In set to Page, Compare Page set to a page named Compare and Maximum Products at 4"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

Turning **Compare** on shows its options:

* **Open In**: where the comparison opens. **Dialog** (the default) opens it over the page the visitor is on, and **Page** on the **Compare Page**.
* **Compare Page**: the page that shows the comparison. **None** by default, and the dialog opens until you pick one. It shows while **Open In** is **Page**.
* **Maximum Products**: how many products a comparison holds, from 2 to 10, 4 by default.

With **Compare** off, the Customizer's **Compare** section asks you to turn it on, the **Compare** elements are grayed out in the builder, and the shortcode shows nothing on the site.

***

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

***

### The Compare button

The **Compare** element shows the button that marks a product. A second click takes the product out. The button's text stays *Compare*, and its icon shows whether the product is marked.

* **On product cards.** Five Grid Product Card templates hold it: **Athens**, **London**, **Paris**, **Prague** and **Vienna**. So do three List Product Card templates: **Lisbon**, **Oslo** and **Tallinn**. You can add it to any other card. See [Product Card](../product-catalog/product-card.md#compare).
* **On touch screens.** The templates that show it on hover on desktop show it all the time on tablets and phones.
* **On the product page.** All four templates hold it, beside the wishlist button after **Add to Cart**. See [Product Page](../product-page.md).

A template saved under **User Templates** keeps the elements it was saved with, so a card you saved in Kalium 4 holds no **Compare** element. Add one to show the button there.

<figure><img src="../../../.gitbook/assets/compare-product-card.png" alt="A product card with the pointer on the Compare button in the corner of its image, beside the wishlist and cart buttons, and Compare shown above it"><figcaption><p>The Compare button on a card</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compare-product-page.png" alt="A product page's summary with Add to wishlist and, beside it, Compare with a check mark under the Add to cart button"><figcaption><p>A marked product on its page</p></figcaption></figure>

Each **Compare** element can pick its own **Icon** and **Added Icon**, in its **Icon** section, and an **Icon** color for **Normal**, **Hover** and **Added**, in **Style** -> **Button**. They show while the element's **Structure** has an icon. When empty, they take the Customizer's.

**Catalog Mode** keeps the button, so visitors can compare the products of a store that doesn't sell online.

***

### The bar

Once a product is marked, a bar shows at the bottom of the window with the marked products' images, each with a remove button, how many there are, such as *3 of 4*, a **Clear all** link, and a **Compare** button that opens the comparison. On phones it leaves the images out.

<figure><img src="../../../.gitbook/assets/compare-bar.png" alt="A store's product list with the compare bar at the bottom: the pictures of three marked books, each with a remove button, then 3 of 4, Clear all and a Compare button; the header's Compare link shows the number 3"><figcaption><p>The bar, with three products marked</p></figcaption></figure>

* **It follows the visitor from page to page.** It stays away from the cart, the checkout, the account, order tracking and a page that shows the comparison.
* **When the comparison is full**, another click adds nothing, and the bar reads *You can compare up to 4 products. Remove one to add another.*

***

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

* **An attribute shows only when every compared product has it**, with **Visible on the product page** checked. Products that share few attributes share few rows.
* **Two attributes match** when both products use the same one from **Products** -> **Attributes**, or both have a custom attribute of the same name. One of each kind doesn't match.
* **A row that no product has a value for is left out.** A product without a value shows a dash.
* **Only show differences**, above the table, hides the rows with the same value for every product. It shows once there is such a row. **Price** and **Add to Cart** stay.

***

### The Compare Page

By default the comparison opens in a dialog, which fills the screen on phones. To show it on a page of its own:

1. Create a page, such as one named *Compare*, and publish it.
2. Go to **Kalium** -> **Settings** -> **Shop**.
3. Set **Open In** to **Page**.
4. Pick the page in **Compare Page**.

The bar's **Compare** button then opens that page, which shows the comparison after its own content.

<figure><img src="../../../.gitbook/assets/compare-page.png" alt="A store's Compare Page with three books side by side and Only show differences checked: the rows left are price, rating, description, ISBN, pages and publication date"><figcaption><p>The Compare Page, showing only the differences</p></figcaption></figure>

* **With nothing marked**, the page reads *There are no products to compare.* with a **Browse products** button to the shop.
* **To place the comparison yourself**, add the `[kalium_compare]` shortcode to the page's content. The page then shows it there, once.

***

### The shortcode

`[kalium_compare]` shows the visitor's comparison wherever shortcodes work, whether **Open In** is **Dialog** or **Page**. It has no attributes. See [Shortcodes](../../../other/shortcodes.md) for where shortcodes work.

***

### The header's Compare link

The header's **Compare** element is a link to the comparison, with the number of marked products on its icon. Its **Opens** decides what a click does: **Comparison** opens the dialog or the **Compare Page**, and **Bar** shows and hides the bar. The header, the footer and the menu panels list it, grayed out until **Compare** is on. No template holds it, so add it where you want it. See [Header Elements](../../../general/header/header-layout/elements.md#compare).

***

### How long a comparison is kept

A comparison is kept in the visitor's browser, for 7 days after its last change. It works the same for guests and customers: it isn't saved to an account, so another device starts empty.

A product that is deleted, no longer published or given a password leaves the comparison.

***

### Caching

Pages that show the Compare button, the bar or the header's link can be cached like any other page. Each prints the same for every visitor, and the browser marks the products, fills in the number and loads the bar. Only the **Compare Page** and pages with the shortcode in their content are kept out of page caches and search engines.

***

### Compare plugins

Kalium doesn't check for a compare plugin. To use one, leave **Compare** off in **Kalium** -> **Settings** -> **Shop**, so products don't show two Compare buttons.

***

### Common questions

<details>

<summary>The Compare element is grayed out in the builder.</summary>

**Compare** is off in **Kalium** -> **Settings** -> **Shop**.

</details>

<details>

<summary>My product cards show no Compare button.</summary>

The card's template holds no **Compare** element: add one. Seven of the Grid templates and two of the List templates don't hold it.

If only phones and tablets miss it, the element's **Visibility** is **Hover** there too, and it shows once the card is touched. Set **Visibility** to **Always** on tablet, and phones follow. See [Visibility](../product-catalog/product-card.md#visibility).

</details>

<details>

<summary>An attribute doesn't show in the comparison.</summary>

One of the products doesn't have it, or has it with **Visible on the product page** unchecked, in **Product data** -> **Attributes**. An attribute typed on one product also doesn't match one picked from **Products** -> **Attributes** on another. If no attribute shows, check that **Attributes** is on in the Customizer's **Rows**.

</details>

<details>

<summary>Only show differences doesn't show.</summary>

Only one product is marked, or no row below **Add to Cart** has the same value for every product.

</details>

<details>

<summary>The dialog opens instead of the Compare Page.</summary>

No **Compare Page** is picked in **Kalium** -> **Settings** -> **Shop**, or the page isn't published.

</details>

<details>

<summary>The Compare Page shows no comparison.</summary>

**Open In** is **Dialog** in **Kalium** -> **Settings** -> **Shop**, or **Compare Page** names another page.

</details>

<details>

<summary>The bar doesn't show.</summary>

No product is marked, or the page is one it stays away from: the cart, the checkout, the account or one that shows the comparison. Elsewhere, the visitor hid it with the header's **Compare** link. It comes back when they click the link again or mark another product.

</details>

<details>

<summary>The header's Compare shows no number.</summary>

Nothing is marked yet, its **Badge** is off, or its **Icon** was cleared while it has a **Label**. The number sits on the icon.

</details>

<details>

<summary>A marked product left the comparison.</summary>

It was deleted, is no longer published or got a password, or 7 days passed since the comparison's last change. A comparison is kept in one browser only.

</details>

{% content-ref url="../product-catalog/product-card.md" %}
[product-card.md](../product-catalog/product-card.md)
{% endcontent-ref %}

{% content-ref url="../../../general/header/header-layout/elements.md" %}
[elements.md](../../../general/header/header-layout/elements.md)
{% endcontent-ref %}
