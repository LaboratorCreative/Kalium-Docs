---
description: Every element a product card can hold and its options, with the Visibility and Placement settings only product cards have.
---

# Product Card Elements

The elements of the **Grid Product Card** and the **List Product Card**, and the options each has. To build a card from them, see [Product Card](product-card.md). The settings every element shares, such as **Margin**, **Padding** and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md).

| Element | What it shows |
| --- | --- |
| **Row** and **Column** | Columns side by side |
| **Group** | Elements together, in a stack or a row |
| **Text** | Free text |
| **Overlay** | One part of the card laid over another. See [Post Card](../../blog/post-card.md) |
| [**Image**](#image) | The product's image, a second image on hover, or a gallery of its images. Other elements can sit on it |
| [**Title**](#title) | The product's name |
| [**Price**](#price) | The product's price |
| [**Rating**](#rating) | The product's average rating, once it has one |
| [**Add to Cart**](#add-to-cart) | The add to cart button or link |
| **Buy Now** | A button or link that takes the shopper straight to the checkout. See [Buy Now](../general-settings/buy-now.md) |
| **Sale Badge** | The product's badge: sale, featured, out of stock or backorder. See [Product Badges](../general-settings/product-badges.md) |
| [**Description**](#description) | The product's short description |
| [**Category**](#category) | The product's categories or tags |
| [**Brand**](#brand) | The product's brands, as logos, names or both |
| [**Attribute**](#attribute) | One of the product's attributes |
| **Wishlist** | An add to wishlist button or link. See [Wishlist](../general-settings/wishlist.md) |
| **Compare** | A button or link that marks the product for comparison. See [Compare](../general-settings/compare.md) |
| **Swatches** | The product's colors or images, each a link to the product with that value picked. See [Swatches](../general-settings/swatches.md) |
| [**Swap on Hover**](#swap-on-hover) | Two elements, the second taking the first's place on hover |
| [**Hover Block**](#hover-block) | Elements with a layer that appears behind them on hover |

**Buy Now**, **Wishlist**, **Compare** and **Swatches** are grayed out until their feature is on in **Kalium** -> **Settings** -> **Shop**. No template holds **Buy Now**, **Brand** or **Rating**, so add them yourself.

### Image

* **Gallery Type**: **Featured Image**, **Second Image on Hover** or **Product Gallery**.
* **Gallery Settings** (for **Product Gallery**): **Max. Images**, 5 by default, **Navigation Type** (**Slider** or **Hover**) and **Gallery Pagination**.
* **Slider** (while **Navigation Type** is **Slider**): **Navigation Arrows**, **Effect** (**Slide** or **Fade**) and **Loop**.
* **Link to Product**: on by default.
* **Style** tab: the look of the gallery's arrows and pagination.

The image is WooCommerce's **Thumbnail** size. See [Product Images](../general-settings/product-images.md).

### Title

* **HTML Tag**: **H1** to **H4**, or **Span**. **H3** by default.
* **Link to Product**: on by default.
* **Apply Link Style** (shown while **Link to Product** is on): the title takes your site's link style, from **Styling** -> **Links**. Off by default.

### Price

* **Layout**: **Inline** (the default) or **Stacked**, which puts the regular price and the savings on their own line.
* **Price Range**, for products whose options differ in price: **Full Range** (the default) shows the lowest and highest price, **From Lowest** shows *From €38*.
* **Regular Price**: **After** (the default) or **Before** the sale price, or **Hidden**.
* **Savings**: **None** (the default), **Percentage**, such as *-30%*, or **Amount**, such as *Save €56*. When a variable product's options are reduced differently, the amount reads *Save up to €56*.
* **Savings Style**: **Badge** (the default) or **Text**.
* **Style** tab:
  * **Price**: **Color**, **Sale Price** (the color of a price on sale) and **Gap** (per device), 8px when empty.
  * **Regular Price**: **Typography** and **Color**.
  * **Savings**: **Typography** and **Color**, and for a badge **Background** and **Border Radius**.

A variable product that shows a price range has no regular price on sale, but it can show its **Savings**. The element shows nothing while **Hide Prices** is on in [Catalog Options](../general-settings/catalog-options.md).

A card can hold two, such as one beside the title on desktops and one below it on phones. Set the **Visibility** of each to **Hidden** on the devices where the other shows.

### Rating

The options of the product page's **Product Rating**: the icons, the average, the reviews link and their look. See [Product Page Elements](../product-page-elements.md#product-rating). Two things differ on a card:

* **Reviews** starts on **None**. With another choice, the link opens the reviews on the product's page.
* A card can hold two, as with **Price**.

A product nobody has rated shows nothing, unless **Show Without Reviews** is on.

### Add to Cart

* **Display Type**: **Button** or **Link**. For a button, **Size**, **Border**, **Box Shadow** and **Effects** on the **Advanced** tab change the button itself, so a **Width** of 100% makes it fill its row.
* **Structure**: **Icon and Text**, **Icon Only** or **Text Only**.
* **Tooltip on Hover**, **Tooltip on Add to Cart** and **Tooltip Placement** (for **Icon Only**).
* **Full Width Button**, and the button's colors and **Border Radius**.
* **Add to Cart Icon**, in the **Icon** section: a plus, a bag, a cart or a basket, or **Custom** with **Upload SVG Icon** and **Icon Size**.

It shows nothing in **Catalog Mode**.

### Description

* **Max. Words**, and **Read More**, the text added where it's cut.
* **Max. Lines**, 3 by default, with a **Style** of **Fade Out** or **Button**.

### Category

* **Taxonomy**: **Categories** or **Tags**.
* **Separator**, **Text Before** and **Text After**.

### Brand

The brands come from **Products** -> **Brands**, and the logo is the brand's **Thumbnail** there.

* **Show**: **Logo** (the default), **Name** or **Logo and Name**. A brand without a logo shows its name.
* **Logo Width** (per device): 100px when empty.
* **Link to Brand**: links to the brand's archive. On by default.
* **Color** (**Style** tab, for **Name** or **Logo and Name**): **Normal** and **Hover**.

A product with several brands shows them all.

### Attribute

* **Product Attribute**: one of the store's attributes, or **Custom Attribute** by name.
* **Show Label**: on by default.

### Swap on Hover

Holds two of **Title**, **Category**, **Brand**, **Price**, **Add to Cart** and **Attribute**. The first shows, and the second takes its place on hover.

* **Swap On**: **Product Hover** (anywhere on the card) or **Element Hover** (on the element itself).
* **Swap Animation**: **Swap** or **Fade**.

### Hover Block

Holds the elements you put in it. On hover, a layer appears behind them, reaching a little past their edges. A card holds one, at its top level.

* **Style** tab, **Layer Container**: **Background Color** (white by default) and **Box Shadow**, with **Offset X**, **Offset Y**, **Blur Radius** and **Spread Radius**.
* **Advanced** tab, **Layout**: **Spacing**, **Border Radius** and **Animation** (**None**, **Fade** or **Slide and Scale**, **Fade** by default).

### Visibility and Placement

**Visibility**, on the **Advanced** tab of every element of a product card:

* **Visibility** (per device): **Always**, **Hover** or **Hidden**. **Hover** shows the element only while the pointer is over the card.
* **Hover Animation** (for **Hover**): **None**, **Fade**, **Fade Up**, **Fade Down**, **Fade Left**, **Fade Right**, **Scale Up**, **Scale Down**, **Slide Up**, **Slide Down**, **Slide Left** or **Slide Right**.
* **Animation Duration** (for **Hover**): **Slow**, **Normal** (the default) or **Fast**.
* **Animation Delay** (for **Hover**): in milliseconds.

**Placement**, in the **Content** section of an element inside the **Image**: **Auto**, **Top Left**, **Top Right**, **Bottom Left** or **Bottom Right**, the corner of the image the element sits in. An element whose **Position** is **Absolute** or **Relative** ignores it.
