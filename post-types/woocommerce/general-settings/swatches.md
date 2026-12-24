---
description: >-
  Show a variable product's options as buttons, colors and images, on the
  product page and on product cards.
---

# Swatches

Swatches show a variable product's options as buttons, colors and images in place of WooCommerce's dropdowns. This page covers turning them on, giving an attribute's values colors and images, the Customizer's **Swatches** options, how they work on the product page, and the **Swatches** element for product cards.

<figure><img src="../../../.gitbook/assets/swatches-product-page.png" alt="A product page with the Color attribute as six color swatches, Sage picked with its name beside the label and the gallery showing the sage bag, and the Size attribute as Standard and Large buttons, Large crossed out since Sage in Large is out of stock"><figcaption><p>Color as swatches and Size as buttons</p></figcaption></figure>

***

### Turn on Swatches

Swatches is on by default. A site updated from Kalium 4 starts with it off, so its products keep their dropdowns until you turn it on.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Swatches**.

The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/swatches-settings.png" alt="The Shop settings with the Wishlist, Compare and Size Guide switches off and the Swatches switch on"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

With **Swatches** off, products show WooCommerce's dropdowns, the Customizer's **Swatches** section asks you to turn it on, and the **Swatches** element is grayed out in the builder.

***

### What each attribute shows

An attribute's **Type**, set in **Products** -> **Attributes**, decides how its values show:

| Type | Its values show as |
| --- | --- |
| **Text** | Buttons with the value's name, or WooCommerce's dropdown while **Text Attributes** is **Dropdown** |
| **Color / image** | The value's color, up to four colors split into slices, or its image. A value with none of these shows as a button |

A custom attribute, added on the product itself rather than in **Products** -> **Attributes**, is a Text attribute.

{% hint style="info" %}
The **Color / image** type needs WooCommerce 10.9 or later. On an older version it isn't offered, and every attribute shows buttons.
{% endhint %}

***

### Give values colors and images

{% stepper %}
{% step %}
### Set the attribute's type

1. Go to **Products** -> **Attributes**.
2. Click **Edit** under an attribute, such as Color. For a new attribute, enter its **Name** under **Add new attribute**.
3. Set **Type** to **Color / image**.
4. Click **Update**, or **Add attribute** for a new one.

Each time you click **Update** on a **Color / image** attribute, its values named after a color, such as Red, Navy or Light Blue, get that color. A value that already has a color or an image keeps it. To fill in values you added later, click **Update** again.
{% endstep %}

{% step %}
### Set each value's color or image

1. Click **Configure terms** under the attribute.
2. Click a value to edit it, or fill in a new one on the left.
3. In **Swatch type**, pick **Color** or **Image**.
4. Set the **Color value**, or choose the **Image value**.
5. For a value with more than one color, click **Add color** under **More colors** for each one, up to three. Two colors split the swatch on the diagonal, three into three pie slices and four into quarters, with **Color value** at the top left. To take a color away, click the **×** beside it.
6. Click **Update**, or the add button for a new value.

<figure><img src="../../../.gitbook/assets/swatches-value-edit.png" alt="The edit form of a two-color value: Swatch type set to Color, marked 3, Color value, marked 4, the first of More colors, marked 5, with the Add color button below it, and the Update button, marked 6"><figcaption><p>Editing a value of the Color attribute</p></figcaption></figure>
{% endstep %}

{% step %}
### Use the attribute on a product

Add the attribute to a variable product and use it for its variations, as with any attribute. See WooCommerce's guide to [variable products](https://woocommerce.com/document/variable-product/).
{% endstep %}
{% endstepper %}

***

### Customizer options

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Swatches**.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/swatches-customizer-general.png" alt="The Swatches section's General tab, with Text Attributes set to Buttons and the Variation Images switch off"><figcaption><p>WooCommerce -> General Settings -> Swatches</p></figcaption></figure>

* **Text Attributes**: how the values of a Text attribute show, **Buttons** (the default) or **Dropdown**.
* **Variation Images**: shows each value's variation image as its swatch, on the product's first Color / image attribute. A value whose variations have no image shows its own color or image. A Text attribute keeps its buttons. Off by default.
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/swatches-customizer-style.png" alt="The Swatches section's Style tab, with Shape set to Circle, Size at 30px and Image Size at 50px under Colors & Images, Style set to Solid, Width at 2px, Spacing at 1px and Color under Ring, and the Normal and Selected colors and an empty Border Radius under Buttons"><figcaption><p>WooCommerce -> General Settings -> Swatches -> Style</p></figcaption></figure>

**Colors & Images**

* **Shape**: the outline of colors and images, **Circle** (the default) or **Square**. **Square** takes the theme's border radius.
* **Size**: the size of colors on the product page, 30px by default.
* **Image Size**: the size of images on the product page, 50px by default. An attribute that shows any image uses this size for all its values.

**Ring**, the outline around the chosen color or image

* **Style**: **Solid** (the default), **Dashed** or **Dotted**.
* **Width**: 2px by default. Product cards use half of it, at least 1px.
* **Spacing**: the space between the swatch and its ring, 1px by default.
* **Color**: follows the text color by default.

**Buttons**

* **Normal** and **Selected**: the colors of buttons, each with **Text**, **Background** and **Border**.
* **Border Radius**: how round the corners of buttons are. Left empty, it follows your site's buttons, set in **Styling -> Buttons**.
{% endtab %}
{% endtabs %}

**Shape**, the **Ring** options and the buttons' **Border Radius** apply to product cards too. A card's swatches take their size from the element's **Size**.

***

### On the product page

The **Add to Cart** element shows each attribute of a variable product as a row of swatches under its label. Picking a swatch picks that option, as the dropdown did, and WooCommerce's **Clear** link, on its own line under the options, still resets them.

* **Values that don't go with the current choices are crossed out**, and can still be picked. Picking one clears the other choices, so the customer chooses again from what fits.
* **Out of stock values are crossed out the same way.** WooCommerce shows its out of stock message once the choice is complete.
* **A Color / image attribute writes the chosen value's name beside its label**, and the name of the value under the pointer.
* **The gallery follows each pick.** Picking a value, such as a color, shows its photo before the other options are picked, once that value's variations share one image.
* **Keyboard**: Tab reaches each row, and the arrow keys move between its values and pick them.

{% hint style="info" %}
A product with more than 30 variations marks nothing as crossed out, since WooCommerce doesn't load its variations with the page. Its swatches still pick, and WooCommerce checks the choice once it's complete.
{% endhint %}

***

### On product cards

The **Swatches** element shows a product's colors or images on its card. Each one links to the product with that value picked.

* It shows the values the product's variations use of its first Color / image attribute, in the attribute's own order.
* A product with fewer than two such values shows nothing, so the element can stay in a card whatever the product.
* Past **Limit**, a **+N** link leads to the product.
* Pointing at a swatch, or reaching it with the keyboard, shows that value's variation image over the card's image, and a click opens the product. With **Changes Image On** set to **Click**, pointing changes nothing: the first click shows the value's image and keeps it, and the second opens the product.
* On a phone or tablet, the first tap shows the value's image and the second opens the product, with either setting. After that first tap or click, the card's other links, such as its image and title, also open the product with that value picked.
* While **Hide out of stock items from the catalog** is on, in **WooCommerce** -> **Settings** -> **Products** -> **Inventory**, a value whose variations are all out of stock is left out.

<figure><img src="../../../.gitbook/assets/swatches-product-card.png" alt="A product card with five color swatches and +1 under the price, the pointer on Terracotta with its name shown above it, and the card's image showing the terracotta bag"><figcaption><p>Pointing at a swatch on a card</p></figcaption></figure>

Eight Grid Product Card templates hold the element: **Athens**, **Brussels**, **Istanbul**, **London**, **Paris**, **Prague**, **Rome** and **Vienna**. **Berlin**, **Copenhagen**, **Madrid** and **Stockholm** lay their content over the image, and the List Product Card's templates beside it, so none of them holds it. You can add it to any card, as any other element.

A template saved under **User Templates** keeps the elements it was saved with, so a card you saved in Kalium 4 holds no **Swatches** element. Add one to show swatches there.

The element's options:

* **Attribute**: **First Color / Image Attribute** (the default), or one of the store's attributes. A Text attribute shows its values as names.
* **Limit**: how many values show before **+N**, 5 by default.
* **Changes Image On**: **Hover** (the default) or **Click**, what shows a value's variation image on the card. Hover becomes a tap on mobile.
* **Size**, on the **Style** tab: the size of the swatches, 20px by default.

See [Product Card](../product-catalog/product-card.md#swatches) for how to edit a card.

***

### In the shop's filters

The shop's filters can show a Color / image attribute as swatches too. In the **Filters** element, set the **Show As** of its **Choices** to **Swatches**. See [Product Filters](../product-catalog/product-filters.md#choices).

***

### Swatch plugins

Kalium doesn't check for another swatches plugin. To use one, turn **Swatches** off in **Kalium** -> **Settings** -> **Shop**, so products show only the plugin's swatches.

***

### Common questions

<details>

<summary>A product still shows dropdowns.</summary>

**Swatches** is off in **Kalium** -> **Settings** -> **Shop**, as it is after an update from Kalium 4, or **Text Attributes** is **Dropdown** and the product's attributes are Text ones.

</details>

<details>

<summary>A color shows as a button with its name.</summary>

The value has no color or image, or its attribute's **Type** is **Text**. Set them in **Products** -> **Attributes**, as described in [Give values colors and images](#give-values-colors-and-images).

</details>

<details>

<summary>The shop shows no swatches.</summary>

The card's template holds no **Swatches** element: add one. Or the product has fewer than two values of a Color / image attribute. For a Text attribute such as Size, pick it in the element's **Attribute**.

</details>

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}

{% content-ref url="../product-catalog/product-card.md" %}
[product-card.md](../product-catalog/product-card.md)
{% endcontent-ref %}
