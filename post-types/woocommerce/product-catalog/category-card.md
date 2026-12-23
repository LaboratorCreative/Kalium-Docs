---
description: >-
  Design the card each product category shows in: the six templates, making
  your own, and the Category Card's elements.
---

# Category Card

The Category Card is how each product category looks wherever the store lists categories. This page covers where the card shows, its six templates, making your own, and the elements a card can hold.

<figure><img src="../../../.gitbook/assets/category-card-section.png" alt="The Category Card section's Templates tab with the six template tiles and Geneva selected, and the shop's categories in the preview"><figcaption><p>WooCommerce -> Product Catalog -> Category Card</p></figcaption></figure>

***

### Where the card shows

Every list of product categories shows a Category Card:

* The catalog's **Product Categories** element, inside the **Products Loop** or on its own. See [Product Categories](README.md#product-categories).
* WooCommerce's `[product_categories]` shortcode.
* WooCommerce's own list of categories on the shop page and of subcategories on a category's page.

Each [catalog view](README.md#catalog-views) has its own Category Card, opened from that view's section. Lists outside the catalog use the card of **Default Catalog**. How many cards sit in a row is the **Columns** of the Products Loop or of the Product Categories element.

Where categories show is up to WooCommerce's **Shop page display** and **Category display**, in **WooCommerce** -> **General Settings** -> **Catalog Options**, unless the Product Categories element's **Show** is **Always**. While the shop shows products only, the preview shows no categories.

A category's image and description are set in **Products** -> **Categories**.

***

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

Geneva, Lyon, Zurich and Seville are built with an **Overlay** whose **Layer** always shows and links to the category, so the whole card is a link.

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

{% hint style="info" %}
A store updated from Kalium 4 keeps the category box it had, saved on the **User Templates** tab as **Category Card (4.x)** and selected. Pick a template to replace it.
{% endhint %}

***

### Edit a template or make your own

The Category Card is edited the way the blog's Post Card is:

* **Edit a template:** click the settings icon beside a template's name, change the card under **Template Layout**, enter a name under **Save Template**, click **Save**, then **Publish**. The copy is added to the **User Templates** tab and becomes the card.
* **Make your own:** on the **User Templates** tab, click **Add**, add elements under **Template Layout**, name the template, click **Save**, then **Publish**.
* **Manage your templates:** each one on **User Templates** has **Duplicate**, **Edit** and **Delete**.

The steps are on Post Card:

{% content-ref url="../../blog/post-card.md" %}
[post-card.md](../../blog/post-card.md)
{% endcontent-ref %}

***

### Elements

The card offers **Group**, with a **Background**, **Text** and **Overlay**, and five elements of its own:

| Element | What it shows |
| --- | --- |
| **Category Image** | The category's image, or WooCommerce's placeholder for a category without one |
| **Category Name** | The category's name, with its **Product Count** |
| **Product Count** | How many products the category holds |
| **Category Description** | The category's description |
| **Category Button** | A button or link to the category |

**Group**, **Text** and **Overlay** are described on [Elements](../../../builder/elements.md#core-elements). The settings every element shares, such as **Margin**, **Padding** and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md). Give a Group a **Background**, padding, border or radius to frame the card.

#### Category Image

* **Image Size**: one of the site's image sizes, listed with their dimensions, or **Custom Image Size** (the default) with a **Custom Size**, `500x290` by default.
* **Link to Category**: on by default.

A category with neither an image nor WooCommerce's placeholder shows no image.

#### Category Name

* **Tag**: **Heading 2** (the default) to **Heading 6**, or **Paragraph**.
* **Link to Category**: on by default.
* **Color** (**Style** tab): **Normal** and **Hover**.

The name always holds a **Product Count**, which shows below the name. You can't remove it, but you can hide it with **Hide** in its settings.

#### Product Count

* **Format**: **12 products** (the default) or **12**.
* **Color** (**Style** tab).

You can also add a Product Count on its own, outside the name. A card holds two at most.

#### Category Description

* **Max. Words**: shortens the description. A shortened description shows as plain text.
* **Color** (**Style** tab).

A category without a description shows nothing.

#### Category Button

The options of the blog's **Read More**:

* **Display Type**: **Button** (the default here) or **Link**.
* **Label**: *View products* when empty.
* **Icon**, and **Icon Alignment** once an icon is set.
* **Color** and, for a **Button**, **Background** (**Style** tab).

***

### The Overlay

In the Category Card, the Layer's **Link** is **Click Through** or **Category**. **Category** links the whole Layer to the category.

To lay the name over the image:

1. Add an **Overlay** to the card.
2. Drag the **Category Image** into its **Content**.
3. Click the **Category Image** and turn off **Link to Category**.
4. Drag the **Category Name** into its **Layer**.
5. Click the cog on **Layer** and set **Link** to **Category**.
6. Click the cog on the **Overlay** and set **Show Layer**.
7. Save the template and click **Publish**.

Every Overlay option is described on [Elements](../../../builder/elements.md#overlay).

{% hint style="info" %}
WooCommerce's hooks around a category in its list, such as `woocommerce_before_subcategory`, don't run in the Category Card. What a plugin prints there doesn't show.
{% endhint %}

***

### Related pages

{% content-ref url="README.md" %}
[README.md](README.md)
{% endcontent-ref %}

{% content-ref url="product-card.md" %}
[product-card.md](product-card.md)
{% endcontent-ref %}
