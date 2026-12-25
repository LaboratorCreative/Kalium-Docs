---
description: Design the card each product category shows in, from one of six templates or from your own elements.
---

# Category Card

The Category Card is how each product category looks wherever the store lists categories.

<figure><img src="../../../.gitbook/assets/category-card-section.png" alt="The Category Card section's Templates tab with the six template tiles and Geneva selected, and the shop's categories in the preview"><figcaption><p>WooCommerce -> Product Catalog -> Category Card</p></figcaption></figure>

### Where the card shows

* The catalog's **Product Categories** element, inside the **Products Loop** or on its own. See [Product Catalog](README.md#product-categories).
* WooCommerce's `[product_categories]` shortcode.
* WooCommerce's own list of categories on the shop page and of subcategories on a category's page.

Whether the shop and its category pages list categories is set in [Catalog Options](../general-settings/catalog-options.md). While the shop shows products only, the preview shows no categories. A category's image and description are set in **Products** -> **Categories**.

How many cards sit in a row is the **Columns** of the Products Loop or of the Product Categories element. A catalog view has a Category Card of its own, and lists outside the catalog use the card of **Default Catalog**.

The shortcode's `columns`, 4 if you leave it out, sets the cards in a row on desktops. With more than two, tablets and phones take the **Columns** of **Default Catalog**.

### Pick a template

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**.
2. Under **Cards**, click **Category Card**.
3. On the **Templates** tab, click a template.
4. Click **Publish**.

The card starts from **Geneva**.

| Template | What it shows |
| --- | --- |
| **Geneva** | The name and product count over the image, at the bottom left. |
| **Lyon** | The name and product count over the image, centered. |
| **Zurich** | The name and product count over the image, at the top left. |
| **Bergen** | The image, with the name and product count below it. |
| **Malmo** | The image, with the name and product count below it, centered. |
| **Seville** | The name and product count over the image, centered on a filled, rounded box. |

In Geneva, Lyon, Zurich and Seville the whole card is a link to the category.

{% tabs %}

{% tab title="Geneva" %}
<figure><img src="../../../.gitbook/assets/category-card-geneva.png" alt="Three shop categories in the Geneva template, the name and product count over the image, at the bottom left"><figcaption><p>Geneva</p></figcaption></figure>
{% endtab %}

{% tab title="Lyon" %}
<figure><img src="../../../.gitbook/assets/category-card-lyon.png" alt="Three shop categories in the Lyon template, the name and product count over the image, centered"><figcaption><p>Lyon</p></figcaption></figure>
{% endtab %}

{% tab title="Zurich" %}
<figure><img src="../../../.gitbook/assets/category-card-zurich.png" alt="Three shop categories in the Zurich template, the name and product count over the image, at the top left"><figcaption><p>Zurich</p></figcaption></figure>
{% endtab %}

{% tab title="Bergen" %}
<figure><img src="../../../.gitbook/assets/category-card-bergen.png" alt="Three shop categories in the Bergen template, the name and product count below the image"><figcaption><p>Bergen</p></figcaption></figure>
{% endtab %}

{% tab title="Malmo" %}
<figure><img src="../../../.gitbook/assets/category-card-malmo.png" alt="Three shop categories in the Malmo template, the name and product count below the image, centered"><figcaption><p>Malmo</p></figcaption></figure>
{% endtab %}

{% tab title="Seville" %}
<figure><img src="../../../.gitbook/assets/category-card-seville.png" alt="Three shop categories in the Seville template, the name and product count centered on a box over the image"><figcaption><p>Seville</p></figcaption></figure>
{% endtab %}

{% endtabs %}

To change a template or build your own, click the settings icon beside its name, or **Add** on the **User Templates** tab. See [Building a Layout](../../../builder/building-a-layout.md).

### Elements

The card offers **Group**, **Text** and **Overlay**, and five elements of its own. Give a Group a **Background**, padding, border or radius to frame the card.

| Element | What it shows | Options |
| --- | --- | --- |
| **Category Image** | The category's image, or WooCommerce's placeholder for a category without one | **Image Size**: one of the site's image sizes, or **Custom Image Size** (the default) with a **Custom Size**, `500x290` by default. **Link to Category**, on by default |
| **Category Name** | The category's name, with a **Product Count** below it | **Tag**: **Heading 2** (the default) to **Heading 6**, or **Paragraph**. **Link to Category**, on by default. **Color**: **Normal** and **Hover** |
| **Product Count** | How many products the category holds | **Format**: **12 products** (the default) or **12**. **Color** |
| **Category Description** | The category's description | **Max. Words**, which shortens it to plain text. **Color** |
| **Category Button** | A button or link to the category | **Display Type**: **Button** (the default) or **Link**. **Label**, *View products* when empty. **Icon**, with **Icon Alignment**. **Color**, and **Background** for a button |

The name's own **Product Count** can't be removed, but you can hide it with **Hide** in its settings. A second one can stand on its own elsewhere in the card.

The settings every element shares are on [Element Settings](../../../builder/element-settings.md).

### Lay the name over the image

1. Add an **Overlay** to the card.
2. Drag the **Category Image** into its **Content**.
3. Click the **Category Image** and turn off **Link to Category**.
4. Drag the **Category Name** into its **Layer**.
5. Click the cog on **Layer** and set **Link** to **Category**, which links the whole Layer to the category.
6. Click the cog on the **Overlay** and set **Show Layer**.
7. Save the template and click **Publish**.

The Overlay's other options are the blog card's. See [Post Card](../../blog/post-card.md).

What plugins add around a category in WooCommerce's own list doesn't show in the Category Card.

Next, lay out the page of a single product:

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}
