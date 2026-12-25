---
description: The Sale, Featured, Out of Stock and Backorder badges on your products, their shape and colors, and which one a product shows.
---

# Product Badges

A badge marks a product that's on sale, featured, out of stock or on backorder. It shows on the product's card and on the gallery of its page. Set the badges' look, and which ones show, in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Product Badge**.

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badges-1.jpg" alt=""><figcaption></figcaption></figure>

### Which badge a product shows

A product shows one badge: the first of these that applies to it.

| Order | Badge | Reads |
| --- | --- | --- |
| 1 | **Out of Stock** | *Out of stock* |
| 2 | **Backorder** | *Available on backorder* |
| 3 | **Sale** | *Sale!*, or the discount as a percentage |
| 4 | **Featured** | *Featured* |

A featured product on sale shows *Sale!*, and *Out of stock* once it sells out.

### Badge Style

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badges-layout.jpg" alt="" width="340"><figcaption></figcaption></figure>

* **Normal** (the default): a label. **Outline** draws it as an outline in place of a filled label.
* **Circle**: a round badge, with three options. **Size** (per device) goes from 30 to 200, in pixels or percent. **Radius** starts at 100, a full circle, and lower values square the badge. **Square Size** keeps the badge as tall as it is wide, so longer text such as *Out of stock* doesn't stretch it.
* **Triangle**: fills a corner of the image. It has a **Size** (per device) too.

**Upper Case**, on every style, prints the text in capitals.

<div><figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badge-default.jpg" alt="" width="334"><figcaption><p>Default Badge</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badge-default-outline.jpg" alt="" width="336"><figcaption><p>Outlined Badge</p></figcaption></figure></div>

{% hint style="warning" %}
Screenshot needed: on the shop page, set Badge Style to Circle, then to Triangle, with a product on sale in view. Show: the same product card twice, side by side, cropped to its image with the badge on it. Caption: "Circle and Triangle".
{% endhint %}

### Sale Badge

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badges-percentage.jpg" alt="" width="338"><figcaption></figcaption></figure>

**Show as Percentage** prints how much the sale takes off in place of *Sale!*. A variable product shows the biggest discount among its variations. The badge stays *Sale!* where the discount rounds to 0%, as it can for a grouped product with only one part on sale.

<div><figure><img src="../../../.gitbook/assets/sale-badge-percentage.jpg" alt="" width="72"><figcaption><p>Sale Badge With<br>Percentage  </p></figcaption></figure> <figure><img src="../../../.gitbook/assets/sale-badge (1).jpg" alt="" width="74"><figcaption><p>Default WooCommerce <br>Sale Badge</p></figcaption></figure></div>

### Enabled Badges

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badges-enabled.jpg" alt="" width="334"><figcaption></figcaption></figure>

**Sale**, **Featured**, **Out of Stock** and **Backorder** are all checked to start with. Uncheck one and products skip it for the next badge that applies to them, if any.

### Style

<figure><img src="../../../.gitbook/assets/woocommerce-general-settings-badge-style.jpg" alt="" width="349"><figcaption></figcaption></figure>

On the **Style** tab, each of the four badges has a **Text** and a **Background** color.

### The Sale Badge element

The badge is printed by an element named **Sale Badge**, which shows whichever of the four badges the product has. Product cards hold it as an element of their own, and on the product page it's listed inside **Product Gallery**. To leave badges out of one card or of the gallery, hide the element there.

Each **Sale Badge** element can have its own look:

* **Badge Style**: **Default** follows the Customizer. **Regular** (the Customizer's **Normal**), **Circle** and **Triangle** set a style for this element alone, with its **Outline**, **Size**, **Square Size** and **Border Radius**.
* **Triangle Orientation**, on product cards: **Top Right**, **Top Left**, **Bottom Right** or **Bottom Left**.
* **Corner**, in the gallery: **Top Right** (the default), **Top Left**, **Bottom Left** or **Bottom Right**.
* **Offset** (per device), in the gallery: the badge's distance from its corner, 20px when empty. A **Triangle** has none.

See [Product Card Elements](../product-catalog/product-card-elements.md) for placing the badge on a card, and [Product Gallery](../product-gallery.md) for the gallery.

With the YITH WooCommerce Badge Management plugin active, its badges show in place of Kalium's.

Next, [Swatches](swatches.md) turn a variable product's dropdowns into buttons, colors and images.
