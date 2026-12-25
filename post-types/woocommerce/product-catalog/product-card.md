---
description: Design the card each product shows in, from a template or from your own elements, with parts that show on hover or on some products only.
---

# Product Card

A product card is how each product looks in a list of products. Pick one of seventeen templates, then change it or build your own.

<figure><img src="../../../.gitbook/assets/product-card-templates.png" alt="The Grid Product Card section with the Templates and User Templates tabs, and the twelve template tiles from London to Athens with London selected"><figcaption><p>WooCommerce -> Product Catalog -> Grid Product Card</p></figcaption></figure>

### Grid and List

The store has two product cards:

* **Grid Product Card** shows each product in a grid: the catalog's **Products Loop**, and every products list outside the catalog, such as **Related Products**, **Upsells**, **Cross-sells** and WooCommerce's product shortcodes.
* **List Product Card** shows one product per row: the **Products Loop** when its **View** is **List**, or when a customer picks **List** in the **Columns Switcher**.

How many cards sit in a row is the Products Loop's **Columns**. See [Product Catalog](README.md#products-loop).

### Pick a template

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**.
2. Under **Cards**, click **Grid Product Card** or **List Product Card**.
3. On the **Templates** tab, click a template.
4. Click **Publish**.

The Grid Product Card starts from **London**, the List Product Card from **Lisbon**.

{% tabs %}
{% tab title="Grid templates" %}
| Template | What it shows |
| --- | --- |
| **London** | The image with the wishlist and compare buttons (on hover) and the sale badge on it, then the title, category, price and swatches. On hover, a layer with a shadow appears behind the card, with the description and **Add to Cart**. |
| **Paris** | The image with **Add to Cart** and the wishlist and compare buttons on it on hover, then the title, price, sale badge and swatches. The description shows on hover. |
| **Berlin** | The image with the sale badge, title, price and **Add to Cart** on it on hover. |
| **Madrid** | The image with the title, category and sale badge on its top, and the price and an **Add to Cart** link on its bottom on hover. |
| **Rome** | The image, then the title, price, swatches, sale badge and **Add to Cart**. |
| **Istanbul** | The image, showing the second image on hover, with the sale badge. Below, the title, price and swatches beside an **Add to Cart** link. |
| **Brussels** | The image with the sale badge, then the title and category, the price that turns into an **Add to Cart** link on hover, and the swatches. |
| **Vienna** | The image, showing the second image on hover, with the sale badge, and **Add to Cart**, wishlist and compare links on it on hover. Below, the title, price and swatches. |
| **Stockholm** | The image with the title, category, price and an **Add to Cart** link on it on hover. |
| **Prague** | The image with the wishlist and compare buttons and **Add to Cart** on it on hover, and the sale badge. Below, the title, category, price and swatches. |
| **Copenhagen** | The image with the title on it, and the price that turns into an **Add to Cart** link on hover. |
| **Athens** | The image, showing the second image on hover, with the sale badge, and **Add to Cart** and the wishlist and compare buttons on hover. Below, the title and category beside the price, then the swatches. |
{% endtab %}

{% tab title="List templates" %}
| Template | What it shows |
| --- | --- |
| **Lisbon** | The image with the sale badge and the wishlist and compare buttons (on hover), beside the title, category, description, price, an attribute and **Add to Cart**. |
| **Oslo** | The image beside the title, category, description, price, **Add to Cart** with wishlist and compare links, and the sale badge. |
| **Helsinki** | The image beside the sale badge, title, category, description and **Add to Cart**. |
| **Tallinn** | The sale badge, title, category, description, price and **Add to Cart**, with the image on the right and the wishlist and compare buttons on it (on hover). |
| **Pristina** | The image, showing the second image on hover, beside the title, category, an attribute, the sale badge, and the price that turns into an **Add to Cart** link on hover. |
{% endtab %}
{% endtabs %}

The wishlist, compare and swatches parts show once their feature is on in **Kalium** -> **Settings** -> **Shop**. See [Wishlist](../general-settings/wishlist.md), [Compare](../general-settings/compare.md) and [Swatches](../general-settings/swatches.md).

What shows on hover on desktop shows all the time on tablets and phones. The one exception is the description of **Paris**, which shows once the card is touched.

<figure><img src="../../../.gitbook/assets/product-card-hover.png" alt="The shop's first three products in the default Grid Product Card, London, with the first card hovered: a layer with a shadow behind it shows the description and the Select options button"><figcaption><p>Grid Product Card, London, on hover</p></figcaption></figure>

### Change a template or build your own

Click the settings icon beside a template's name to change it. Your version is saved on the **User Templates** tab, where **Add** starts an empty card, and the built-in template stays as it was. The steps are on [Building a Layout](../../../builder/building-a-layout.md).

A card is a list of elements, from top to bottom. To put elements side by side, use a **Row** with **Columns**, or a **Group** with its **Direction** set to **Row**. Elements can also sit inside the **Image**, a **Hover Block** and **Swap on Hover**. Every element and its options are on [Product Card Elements](product-card-elements.md).

{% hint style="warning" %}
Screenshot needed: open WooCommerce -> Product Catalog -> Grid Product Card and click the settings icon beside London. Show: the card's tree under Template Layout, with the Image open to show the elements on it, then Title, Category, Price and Swatches, cropped to the sidebar. Caption: "The London card under Template Layout".
{% endhint %}

### Show an element on hover

The elements of a product card, its rows, columns and groups included, have a **Visibility** setting other cards don't. To show **Add to Cart** only while the pointer is over the card:

1. Open the card's template under **Template Layout**.
2. Click **Add to Cart**.
3. Open the **Advanced** tab.
4. In **Visibility**, pick the desktop device and choose **Hover**.
5. Pick the tablet device and choose **Always**, so tablets and phones, which have no pointer, show the button.
6. Optional: choose a **Hover Animation**.
7. Save the template and click **Publish**.

<figure><img src="../../../.gitbook/assets/product-card-visibility.png" alt="The Advanced tab of the Add to Cart element in a product card, with the Visibility section open: 1 marks Hover, picked for desktop, 2 Hover Animation, which appears once Hover is picked"><figcaption><p>Add to Cart element, Advanced tab, Visibility</p></figcaption></figure>

The options of **Visibility**, and **Placement**, which sets the corner of the image an element sits in, are on [Product Card Elements](product-card-elements.md#visibility-and-placement).

### Show an element on some products only

An element can show by its product's stock, price, category, rating and more. For example, to write *Only a few left* on products low in stock:

1. Open a **Grid Product Card** template under **Template Layout**. The List Product Card has no **Text**.
2. Add a **Text** and type *Only a few left*.
3. Open its **Advanced** tab, then **Display Conditions**.
4. Under **Show When**, click **Add Condition**.
5. Pick **Current Product**, **Is** and **Low in Stock**.
6. Save the template and click **Publish**.

More to try:

| To show | Condition |
| --- | --- |
| *Sold out* | **Current Product** -> **Is** -> **Out of Stock** |
| *New* | **Current Product** -> **Is** -> **Published in the Last** -> 14 days |
| *Bestseller* | **Current Product** -> **At Least** -> **Total Sales** -> 100 |
| *Top rated* | **Current Product** -> **At Least** -> **Rating** -> 4.5 |

Pick **Total Sales** or **Rating** first. **At Least** is listed after that. Every condition is on [Display Conditions](../../../builder/display-conditions.md).

### Lay elements over the image

**Overlay** lays a **Layer** over its **Content**: usually the **Image** in **Content**, and the title, price or **Add to Cart** in **Layer**.

1. Add an **Overlay** to the card.
2. Drag the **Image** into its **Content**.
3. Drag the elements to show over it into its **Layer**.
4. Click the cog on the **Overlay** and set **Show Layer**, **Hover On** and **Animation**.
5. Click the cog on **Layer** to set its **Link**, **Position** and **Background**. A **Link** of **Post** links the whole Layer to the product.

The Overlay's options are the blog card's. See [Post Card](../../blog/post-card.md).

### Use the card on other pages

**Related Products**, **Upsells** and **Cross-sells** show the Grid Product Card of **Default Catalog**. In the block editor, a **Product Card** block inside WooCommerce's **Product Collection** shows it on any page. See [The WordPress Block Editor](../../../other/page-builders/block-editor.md).

A catalog view has cards of its own, opened from that view's section.

{% content-ref url="product-card-elements.md" %}
[product-card-elements.md](product-card-elements.md)
{% endcontent-ref %}
