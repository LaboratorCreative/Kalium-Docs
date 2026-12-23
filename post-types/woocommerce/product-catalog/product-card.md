---
description: >-
  Design the card each product shows in: the Grid and List product cards,
  their templates, the card's elements, Visibility on hover and the Overlay.
---

# Product Card

A product card is how each product looks in a list of products. This page covers the two cards, Grid and List, their templates, making your own, the elements a card can hold, the **Visibility** and **Placement** settings that make parts of a card show on hover, and the Overlay.

<figure><img src="../../../.gitbook/assets/product-card-templates.png" alt="The Grid Product Card section with the Templates and User Templates tabs, and the twelve template tiles from London to Athens with London selected"><figcaption><p>WooCommerce -> Product Catalog -> Grid Product Card</p></figcaption></figure>

***

### Grid and List

The store has two product cards:

* **Grid Product Card** shows each product in the grid: the **Products Loop** when its **View** is **Grid**, and every products list outside the catalog, such as **Related Products**, **Upsells**, **Cross-sells** and WooCommerce's product shortcodes.
* **List Product Card** shows each product one per row: the **Products Loop** when its **View** is **List**, or when a customer picks **List** in the **Columns Switcher**.

Both open from **WooCommerce** -> **Product Catalog**, under the **Cards** heading. The List Product Card's **Show Page in Preview** button, the eye icon in its title bar, shows the shop as a list.

Each catalog view has its own **Grid Product Card** and **List Product Card**, opened from that view's section. Lists outside the catalog use the Grid Product Card of **Default Catalog**. See [Catalog views](README.md#catalog-views).

How many cards sit in a row is the Products Loop's **Columns**, set in the Catalog Layout. See [Products Loop](README.md#products-loop).

***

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
| **Vienna** | The image, showing the second image on hover, with **Add to Cart**, wishlist and compare links on it on hover. Below, the title, price and swatches. |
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

The compare button shows while **Compare** is on in **Kalium** -> **Settings** -> **Shop**, and the wishlist button while **Wishlist** is on there or the YITH WooCommerce Wishlist plugin is active. Both settings are off by default. See [Compare](../general-settings/compare.md) and [Wishlist](../general-settings/wishlist.md).

The swatches show on a variable product with two or more colors or images. See [Swatches](../general-settings/swatches.md#on-product-cards).

What shows on hover on desktop shows all the time on tablets and phones. The one exception is the description of **Paris**, which shows once the card is touched.

<figure><img src="../../../.gitbook/assets/product-card-hover.png" alt="The shop's first three products in the default Grid Product Card, London, with the first card hovered: a layer with a shadow behind it shows the description and the Select options button"><figcaption><p>Grid Product Card, London, on hover</p></figcaption></figure>

***

### Edit a template or make your own

The product cards are edited the way the blog's Post Card is:

* **Edit a template:** click the settings icon beside a template's name, change the card under **Template Layout**, enter a name under **Save Template**, click **Save**, then **Publish**. The copy is added to the **User Templates** tab and becomes the card. The built-in template stays as it was.
* **Make your own:** on the **User Templates** tab, click **Add**, add elements under **Template Layout**, name the template, click **Save**, then **Publish**.
* **Manage your templates:** each one on **User Templates** has **Duplicate**, **Edit** and **Delete**.

The steps, with the prompts you see along the way, are on Post Card:

{% content-ref url="../../blog/post-card.md" %}
[post-card.md](../../blog/post-card.md)
{% endcontent-ref %}

Changes to a template reach your site when you click **Publish**.

***

### How a card is built

A card is a list of elements, from top to bottom. To put elements side by side, use a **Row** with **Columns**, or a **Group** with its **Direction** set to **Row**. Elements can also sit inside the **Image**, the **Hover Block** and **Swap on Hover**.

| Element | What it shows |
| --- | --- |
| **Row** and **Column** | Columns side by side |
| **Group** | Elements together, in a stack or a row |
| **Text** | Free text. **Grid Product Card** only |
| **Overlay** | One part of the card laid over another (see [The Overlay](#the-overlay)) |
| **Image** | The product's image, a second image on hover, or a gallery of its images. It can hold other elements, which sit on the image |
| **Title** | The product's name |
| **Price** | The product's price |
| **Add to Cart** | The add to cart button or link |
| **Buy Now** | A button or link that takes the shopper straight to the checkout with the product. It's grayed out until **Buy Now** is on in **Kalium** -> **Settings** -> **Shop** |
| **Sale Badge** | The product's badge |
| **Description** | The product's short description |
| **Category** | The product's categories or tags |
| **Brand** | The product's brands, as logos, names or both |
| **Attribute** | One of the product's attributes |
| **Wishlist** | An add to wishlist button or link. It's grayed out until **Wishlist** is on in **Kalium** -> **Settings** -> **Shop**, or the YITH WooCommerce Wishlist plugin is active |
| **Compare** | A button or link that marks the product for comparison. It's grayed out until **Compare** is on in **Kalium** -> **Settings** -> **Shop** |
| **Swatches** | The product's colors or images, each a link to the product with that value picked |
| **Swap on Hover** | Two elements, the second taking the first's place on hover |
| **Hover Block** | Elements with a layer that appears behind them on hover |

The settings every element shares, such as **Margin**, **Padding** and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md). **Group**, **Text** and **Overlay** are described on [Elements](../../../builder/elements.md#core-elements).

***

### Card elements

The options below are the main ones each element has today.

#### Image

* **Gallery Type**: **Featured Image**, **Second Image on Hover** or **Product Gallery**.
* **Gallery Settings** section, for **Product Gallery**: **Max. Images**, 5 by default, **Navigation Type** (**Slider** or **Hover**) and **Gallery Pagination**.
* **Slider** section, while **Navigation Type** is **Slider**: **Navigation Arrows**, **Effect** (**Slide** or **Fade**) and **Loop**.
* **Link to Product**: on by default.
* On the **Style** tab, the look of the gallery's arrows and pagination.

The image is WooCommerce's **Thumbnail** size. See [Product Images](../product-images.md).

#### Title

* **HTML Tag**: **H1** to **H4**, or **Span**. **H3** by default.
* **Link to Product**: on by default.
* **Apply Link Style**: shown while **Link to Product** is on. The title's link takes your site's link style, from **Styling** -> **Links**. Off by default.

#### Price

* **Layout**: **Inline** (the default) or **Stacked**, which puts the regular price and the savings on their own line.
* **Price Range**: for products whose options differ in price. **Full Range** (the default) shows the lowest and highest price, and **From Lowest** shows *From €38*.
* **On Sale** section:
  * **Regular Price**: **After** (the default) or **Before** the sale price, or **Hidden**.
  * **Savings**: **None** (the default), **Percentage**, such as *-30%*, or **Amount**, such as *Save €56*. When a variable product's options are reduced differently, the amount reads *Save up to €56*.
  * **Savings Style**: **Badge** (the default) or **Text**.
* On the **Style** tab:
  * **Price**: **Color**, **Sale Price**, the color of a price on sale, and **Gap** (per device), the space between the parts, 8px when empty.
  * **Regular Price**: **Typography** and **Color**.
  * **Savings**: **Typography** and **Color**, and for a badge **Background** and **Border Radius**.

A variable product that shows a price range has no regular price on sale, but it can show its **Savings**.

It shows nothing while **Hide Prices** is on. See [Catalog Mode](README.md#catalog-mode).

#### Add to Cart

* **Display Type**: **Button** or **Link**. For a button, **Size**, **Border**, **Box Shadow** and **Effects** in the **Advanced** tab change the button itself, so a **Width** of 100% makes it fill its row.
* **Structure**: **Icon and Text**, **Icon Only** or **Text Only**.
* **Tooltip** section, for **Icon Only**: **Tooltip on Hover**, **Tooltip on Add to Cart** and **Tooltip Placement**.
* **Full Width Button**, and the button's colors and **Border Radius**.

It shows nothing in **Catalog Mode**.

#### Buy Now

The same options as **Add to Cart**, for the Buy Now button, with its own **Label**, *Buy now* when empty, and its own **Icon**, a bolt. No template includes the element, so add it yourself.

It shows on the products a card can sell in one click, so not on a variable product or one that's out of stock, and not in **Catalog Mode**. See [Buy Now](../general-settings/buy-now.md).

#### Sale Badge

**Badge Style**: **Default**, **Regular**, **Circle** or **Triangle**. **Default** follows **General Settings** -> **Product Badge**. The other styles add the size, outline and shape options of that style. See [Product Badges](../general-settings/product-badges.md).

#### Description

* **Max. Words**, and **Read More**, the text added where it's cut.
* **Max. Lines**, 3 by default, with a **Style** of **Fade Out** or **Button**.

#### Category

* **Taxonomy**: **Categories** or **Tags**.
* **Separator**, **Text Before** and **Text After**.

#### Brand

The brands come from **Products** -> **Brands**, and the logo is the brand's **Thumbnail** there.

* **Show**: **Logo** (the default), **Name** or **Logo and Name**. A brand without a logo shows its name.
* **Logo Width** (per device): 100px when empty.
* **Link to Brand**: links to the brand's archive. On by default.
* On the **Style** tab, **Color**: **Normal** and **Hover**. It shows with **Name** or **Logo and Name**.

A product with several brands shows them all, and a product without a brand shows nothing. No template includes the element, so add it yourself.

#### Attribute

* **Product Attribute**: one of the store's attributes, or **Custom Attribute** by name.
* **Show Label**: on by default.

#### Wishlist

The same options as **Add to Cart**, for the wishlist button. With Kalium's wishlist on, it also picks its own **Icon** and **Added Icon**, and an **Added** tab colors a saved product's button. See [Wishlist](../general-settings/wishlist.md).

#### Compare

The same options as **Add to Cart**, for the compare button, with its own **Icon** and **Added Icon**, and an **Added** tab that colors a marked product's button. It also shows in **Catalog Mode**. See [Compare](../general-settings/compare.md).

#### Swatches

* **Attribute**: **First Color / Image Attribute** (the default), or one of the store's attributes.
* **Limit**: how many values show before a **+N** link, 5 by default.
* **Changes Image On**: **Hover** (the default) or **Click**, what shows a value's variation image on the card. Hover becomes a tap on mobile.
* On the **Style** tab, **Size**: the size of the swatches, 20px by default.

It's grayed out while **Swatches** is off in **Kalium** -> **Settings** -> **Shop**. What it shows, and how it previews a value's image, is on [Swatches](../general-settings/swatches.md#on-product-cards).

#### Swap on Hover

Holds two of **Title**, **Category**, **Brand**, **Price**, **Add to Cart** and **Attribute**. The first shows, and the second takes its place on hover.

* **Swap On**: **Product Hover** (anywhere on the card) or **Element Hover** (on the element itself).
* **Swap Animation**: **Swap** or **Fade**.

#### Hover Block

Holds the elements you put in it. On hover, a layer appears behind them, reaching a little past their edges. A card holds one, at its top level. In the **Layer Container** section of the **Style** tab: **Background Color** (white by default), **Box Shadow**, **Spacing**, **Border Radius** and **Animation** (**None**, **Fade** or **Slide and Scale**, **Fade** by default).

TODO(verify): recheck every product card element label after the theme's WooCommerce builder options pass (family 7).

***

### Visibility and Placement

The elements of a product card, its rows, columns and groups included, have two settings that other cards don't.

#### Visibility

On the **Advanced** tab, the **Visibility** section:

* **Visibility** (per device): **Always**, **Hover** or **Hidden**. **Hover** shows the element only while the pointer is over the card. **Hidden** hides it on that device.
* **Hover Animation**, for **Hover**: **None**, **Fade**, **Fade Up**, **Fade Down**, **Fade Left**, **Fade Right**, **Scale Up**, **Scale Down**, **Slide Up**, **Slide Down**, **Slide Left** or **Slide Right**.
* **Animation Duration**, for **Hover**: **Slow**, **Normal** (the default) or **Fast**.
* **Animation Delay**, for **Hover**: in milliseconds.

Set **Hover** on desktop and **Always** on tablet, as most templates do, so phones and tablets, which have no pointer, show the element.

To show **Add to Cart** only on hover:

1. Open the card's template under **Template Layout**.
2. Click **Add to Cart**.
3. Open the **Advanced** tab.
4. In **Visibility**, pick the desktop device and choose **Hover**.
5. Pick the tablet device and choose **Always**.
6. Optional: choose a **Hover Animation**.
7. Save the template and click **Publish**.

<figure><img src="../../../.gitbook/assets/product-card-visibility.png" alt="The Advanced tab of the Add to Cart element in a product card, with the Visibility section open: 1 marks Hover, picked for desktop, 2 Hover Animation, which appears once Hover is picked"><figcaption><p>Add to Cart element, Advanced tab, Visibility</p></figcaption></figure>

#### Placement

An element inside the **Image** has **Placement** in its **Content** section: **Auto**, **Top Left**, **Top Right**, **Bottom Left** or **Bottom Right**. It sets the corner of the image the element sits in. An element whose **Position** is **Absolute** or **Relative** ignores it.

***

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

Pick **Total Sales** or **Rating** first. **At Least** is listed after that.

Every condition is described on [Display Conditions](../../../template-parts/settings/display-conditions.md#condition-groups).

***

### The Overlay

**Overlay** lays a **Layer** over its **Content**: usually the **Image** in **Content**, and the title, price or **Add to Cart** in **Layer**. The Layer can show on hover, always, or until hover, and the image under it can zoom, blur or turn gray. Its **Link** is **Click Through** or **Post**, which links the whole Layer to the product.

To build one:

1. Add an **Overlay** to the card.
2. Drag the **Image** into its **Content**.
3. Drag the elements to show over it into its **Layer**.
4. Click the cog on the **Overlay** and set **Show Layer**, **Hover On** and **Animation**.
5. Click the cog on **Layer** to set its **Link**, **Position** and **Background**.

Every Overlay option is described here:

{% content-ref url="../../../builder/elements.md" %}
[elements.md](../../../builder/elements.md)
{% endcontent-ref %}

***

### Related pages

{% content-ref url="README.md" %}
[README.md](README.md)
{% endcontent-ref %}

{% content-ref url="category-card.md" %}
[category-card.md](category-card.md)
{% endcontent-ref %}
