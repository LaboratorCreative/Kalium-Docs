---
description: >-
  Show a variable product's options as buttons, colors and images, on the
  product page and on product cards.
---

# Swatches

Swatches show a variable product's options as buttons, colors and images in place of WooCommerce's dropdowns, on the product page and on product cards.

<figure><img src="../../../.gitbook/assets/swatches-product-page.png" alt="A product page with the Color attribute as six color swatches, Sage picked with its name beside the label and the gallery showing the sage bag, and the Size attribute as Standard and Large buttons, Large crossed out since Sage in Large is out of stock"><figcaption><p>Color as swatches and Size as buttons</p></figcaption></figure>

Swatches is on by default. Its switch is in **Kalium** -> **Settings** -> **Shop**: see [Turn shop features on](README.md#turn-shop-features-on). With it off, products show WooCommerce's dropdowns.

### What each attribute shows

An attribute's **Type**, set in **Products** -> **Attributes**, decides how its values show:

| Type | Its values show as |
| --- | --- |
| **Text** | Buttons with the value's name, or WooCommerce's dropdown while **Text Attributes** is **Dropdown** |
| **Color / image** | The value's color, up to four colors split into slices, or its image. A value with none of these shows as a button |

A custom attribute, added on the product itself, is a Text attribute. The **Color / image** type needs WooCommerce 10.9 or later. On an older version every attribute shows buttons.

### Give values colors and images

{% stepper %}
{% step %}
### Set the attribute's type

1. Go to **Products** -> **Attributes**.
2. Click **Edit** under an attribute, such as Color. For a new attribute, enter its **Name** under **Add new attribute**.
3. Set **Type** to **Color / image**.
4. Click **Update**, or **Add attribute** for a new one.

Each time you click **Update** on a **Color / image** attribute, its values named after a color, such as Red, Navy or Light Blue, get that color. A value that already has a color or an image keeps it. To fill in values you added later, click **Update** again.

{% hint style="warning" %}
Screenshot needed: go to Products -> Attributes and click Edit under the Color attribute. Show: the edit form with the Type dropdown open on Color / image, and the Update button. Caption: "Type set to Color / image".
{% endhint %}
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

### Customizer options

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Swatches**.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/swatches-customizer-general.png" alt="The Swatches section's General tab, with Text Attributes set to Buttons and the Variation Images switch off"><figcaption><p>WooCommerce -> General Settings -> Swatches</p></figcaption></figure>

* **Text Attributes**: how the values of a Text attribute show, **Buttons** (the default) or **Dropdown**.
* **Variation Images**: shows each value's variation image as its swatch, on the product's first Color / image attribute. A value whose variations have no image shows its own color or image. Off by default.
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/swatches-customizer-style.png" alt="The Swatches section's Style tab, with Shape set to Circle, Size at 30px and Image Size at 50px under Colors & Images, Style set to Solid, Width at 2px, Spacing at 1px and Color under Ring, and the Normal and Selected colors and an empty Border Radius under Buttons"><figcaption><p>WooCommerce -> General Settings -> Swatches -> Style</p></figcaption></figure>

Under **Colors & Images**:

* **Shape**: **Circle** (the default) or **Square**, which takes the theme's border radius.
* **Size**: the size of colors on the product page, 30px by default.
* **Image Size**: the size of images on the product page, 50px by default. An attribute that shows any image uses this size for all its values.

Under **Ring**, the outline around the chosen color or image:

* **Style**: **Solid** (the default), **Dashed** or **Dotted**.
* **Width**: 2px by default. Product cards use half of it, at least 1px.
* **Spacing**: the space between the swatch and its ring, 1px by default.
* **Color**: follows the text color by default.

Under **Buttons**:

* **Normal** and **Selected**: each with **Text**, **Background** and **Border**.
* **Border Radius**: when empty, it follows your site's buttons, set in **Styling** -> **Buttons**.
{% endtab %}
{% endtabs %}

**Shape**, the **Ring** options and the buttons' **Border Radius** apply to product cards too. A card's swatches take their size from the element's own **Size**.

### On the product page

The **Add to Cart** element shows each attribute of a variable product as a row of swatches under its label. Picking a swatch picks that option, as the dropdown did, and WooCommerce's **Clear** link still resets them.

* A value that doesn't go with the current choices is crossed out, and so is one that's out of stock. A crossed-out value can still be picked: picking it clears the other choices, so the customer chooses again from what fits.
* A Color / image attribute writes the chosen value's name beside its label.
* The gallery follows each pick. Picking a color shows its photo before the other options are picked, once that color's variations share one image.
* Tab reaches each row, and the arrow keys move between its values and pick them.

A product with more than 30 variations crosses nothing out, since WooCommerce doesn't load its variations with the page. Its swatches still pick, and WooCommerce checks the choice once it's complete.

### On product cards

The **Swatches** element shows a product's colors or images on its card. Each one links to the product with that value picked, and pointing at one shows that value's variation image over the card's image.

<figure><img src="../../../.gitbook/assets/swatches-product-card.png" alt="A product card with five color swatches and +1 under the price, the pointer on Terracotta with its name shown above it, and the card's image showing the terracotta bag"><figcaption><p>Pointing at a swatch on a card</p></figcaption></figure>

| Option | What it sets | Default |
| --- | --- | --- |
| **Attribute** | Whose values show: **First Color / Image Attribute**, or one of the store's attributes. A Text attribute shows its values as names | **First Color / Image Attribute** |
| **Limit** | How many values show before a **+N** link to the product | 5 |
| **Changes Image On** | **Hover** or **Click**. With **Click**, the first click shows the value's image and keeps it, and the second opens the product | **Hover** |
| **Size**, on the **Style** tab | The size of the swatches | 20px |

* The element shows the values the product's variations use, in the attribute's own order. A product with fewer than two shows nothing, so the element can stay in a card whatever the product.
* On a phone or tablet, the first tap shows the value's image and the second opens the product, with either setting.
* While **Hide out of stock items from the catalog** is on, in **WooCommerce** -> **Settings** -> **Products** -> **Inventory**, a value whose variations are all out of stock is left out.

Eight Grid Product Card templates hold the element: **Athens**, **Brussels**, **Istanbul**, **London**, **Paris**, **Prague**, **Rome** and **Vienna**. The other four, and the List Product Card's templates, don't, and you can add it to any of them. See [Product Card Elements](../product-catalog/product-card-elements.md) for adding an element to a card.

The shop's filters can show a Color / image attribute as swatches too: see [Product Filters](../product-catalog/product-filters.md).

### Swatch plugins

Kalium doesn't check for another swatches plugin. To use one, turn **Swatches** off in **Kalium** -> **Settings** -> **Shop**, so products show only the plugin's swatches.

Next, give the products that need one a [Size Guide](size-guide.md).
