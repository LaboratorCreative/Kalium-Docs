---
description: >-
  Add a second button beside Add to Cart that takes the shopper straight to the
  checkout, with that product alone or with the whole cart.
---

# Buy Now

Kalium has a **Buy Now** button of its own, with no plugin. It stands beside **Add to Cart** on the product page and takes the shopper straight to the checkout, with the quantity and the options they picked. This page covers turning it on, what it checks out, the options of the button on the product page, and the **Buy Now** element for product cards.

<figure><img src="../../../.gitbook/assets/buy-now-product-page.png" alt="A book's summary on its product page: the price, then a quantity field, a filled Add to cart button and an outlined Buy now button in one row"><figcaption><p>Buy Now beside Add to Cart</p></figcaption></figure>

***

### Turn on Buy Now

Buy Now is off by default.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Buy Now**.

The button now shows on every product that can be bought. The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/buy-now-settings.png" alt="The Shop settings with the Buy Now switch on and, below it, Checks Out set to Only That Product"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

Turning **Buy Now** on shows one option, **Checks Out**, which sets what the shopper pays for:

* **Only That Product** (the default): the checkout holds that product alone. What was in the cart is set aside, and comes back later. See [Only That Product](#only-that-product).
* **The Whole Cart**: the product joins the cart, and the shopper checks out all of it.

Buy Now has no section in the Customizer. Its look is set on the element that shows it.

***

### The button on the product page

The button is part of the **Add to Cart** element, which all four Product Page templates hold, so there's nothing to add to your layout.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. In the builder, click the **Add to Cart** element.

{% tabs %}
{% tab title="Content" %}
<figure><img src="../../../.gitbook/assets/buy-now-element-content.png" alt="The Add to Cart element's Content tab with the Buy Now section open: Buy Now Button on, Show When with Add Condition, an empty Label, Layout set to Inline and Primary Button set to Add to Cart" width="296"><figcaption><p>Add to Cart -> Content</p></figcaption></figure>

* **Buy Now Button**: on by default. Turn it off to leave the button out of this layout.
* **Show When**: picks the products that have the button, such as one category's. Without a condition, every product that can be bought has it. The conditions are the ones on [Display Conditions](../../../template-parts/settings/display-conditions.md).
* **Label**: the button's text. *Buy now* when empty.
* **Layout**: **Inline** (the default) puts the button beside **Add to Cart**, and **Stacked** on a row of its own below it.
* **Primary Button**: which of the two is filled, **Add to Cart** (the default) or **Buy Now**. The other one is outlined.
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/buy-now-element-style.png" alt="The Add to Cart element's Style tab with the Buy Now section: Background, Text and Border colors for Normal and Hover, all unset" width="296"><figcaption><p>Add to Cart -> Style</p></figcaption></figure>

* **Background**, **Text** and **Border**: the button's colors, for **Normal** and **Hover**. When empty, it takes the site's button colors.
{% endtab %}
{% endtabs %}

<figure><img src="../../../.gitbook/assets/buy-now-stacked.png" alt="The quantity field and a filled Add to cart button in one row, and an outlined Buy now button across the full width below them"><figcaption><p>Layout set to Stacked</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/buy-now-primary.png" alt="The quantity field, an outlined Add to cart button and a filled Buy now button in one row"><figcaption><p>Primary Button set to Buy Now</p></figcaption></figure>

Where the two buttons don't fit beside each other, as on phones, an **Inline** button moves to its own row.

#### Which products have it

* **Simple, variable and grouped products** that can be bought. On a variable product, the shopper picks the options first, as they do for **Add to Cart**.
* **External products** don't have it, since they're bought on another site.
* **Catalog Mode** hides it, along with **Add to Cart**.

***

### Only That Product

With **Checks Out** set to **Only That Product**, a cart the shopper already filled doesn't get in the way, and isn't lost:

* **It's set aside**, with its coupons. A note above the checkout says how many items are waiting, such as *The other items in your cart (2) are saved for later.* Its link, *Add them to this order*, puts them in the same order.
* **It comes back after the order**, on the next page the shopper opens.
* **It also comes back when they leave the checkout** without ordering, by opening another page of the store. The product they didn't order is then gone from the cart. Your terms and privacy policy pages don't count as leaving.

<figure><img src="../../../.gitbook/assets/buy-now-checkout.png" alt="The checkout with one book in the order and, above the form, the note The other items in your cart (2) are saved for later, with the link Add them to this order"><figcaption><p>The checkout after Buy Now, with two more books set aside</p></figcaption></figure>

The note shows on the layout you build in [Checkout](../checkout.md) and with WooCommerce's Checkout block.

***

### Buy Now on product cards

Product cards have a **Buy Now** element of their own. No template includes it, so add it yourself, to a **Grid Product Card** or a **List Product Card**. See [Product Card](../product-catalog/product-card.md#buy-now).

<figure><img src="../../../.gitbook/assets/buy-now-product-card.png" alt="A product card with a book's cover, title, category and price, and a Buy now button with a bolt icon below the price" width="448"><figcaption><p>A Buy Now element below the price</p></figcaption></figure>

It shows on the products a card can sell in one click. A product with options to pick, such as a variable one, and a product that's out of stock have no button there.

***

### Common questions

<details>

<summary>The Buy Now button doesn't show.</summary>

**Buy Now** is off in **Kalium** -> **Settings** -> **Shop**, or **Buy Now Button** is off in the layout's **Add to Cart** element. If only some products miss it, check the element's **Show When**, and whether the product can be bought at all. On product cards, the button shows only where you added the **Buy Now** element.

</details>

<details>

<summary>The Buy Now element is grayed out in the builder.</summary>

**Buy Now** is off in **Kalium** -> **Settings** -> **Shop**.

</details>

<details>

<summary>A click on Buy Now stays on the product page.</summary>

WooCommerce refused the product, for example because there isn't enough stock. Its message on the page says why. The shopper's cart is as it was.

</details>

<details>

<summary>The checkout says "Your cart has changed. Please review your order."</summary>

The cart changed in another tab after the checkout was opened. The order isn't placed, and the checkout shows what's in the cart now. The shopper can check it and place the order again.

</details>

<details>

<summary>Do payment methods, shipping and coupons work the same?</summary>

Yes. The button leads to your store's own checkout, so everything set there applies.

</details>

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}

{% content-ref url="../product-catalog/product-card.md" %}
[product-card.md](../product-catalog/product-card.md)
{% endcontent-ref %}
