---
description: Every element of the Product Page layout and its options, from the title and price to Product Details, its tabs and the product lists.
---

# Product Page Elements

The elements a [Product Page](product-page.md) layout offers besides the Core ones, and the options each has. The settings every element shares, such as **Margin**, **Visible On** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

| Element | What it shows |
| --- | --- |
| **Product Gallery** | The product's images and videos, with its **Sale Badge**. See [Product Gallery](product-gallery.md) |
| **Product Title** | The product's name. The **Typography** on its **Advanced** tab sizes it |
| [**Product Navigation**](#product-navigation) | Links to the previous and next products |
| [**Product Rating**](#product-rating) | The average rating and a link to the reviews, once the product has a rating |
| **Short Description** | The product's short description |
| **Product Description** | The product's full description, outside the tabs |
| [**Product Price**](#product-price) | The price |
| **Size Guide** | The link that opens the product's size guide. See [Size Guide](general-settings/size-guide.md) |
| [**Add to Cart**](#add-to-cart) | WooCommerce's form for the product's type: the quantity and button, a variable product's options, a grouped product's list or an external product's link. It also holds the **Buy Now** button |
| [**Sticky Add to Cart**](#sticky-add-to-cart) | A bar with the product and its button, once the page's own button has scrolled out of view |
| **Wishlist** | The button that saves the product to the wishlist. See [Wishlist](general-settings/wishlist.md) |
| **Compare** | The button that marks the product for comparison. See [Compare](general-settings/compare.md) |
| [**Brand**](#brand) | The product's brands, as logos, names or both |
| [**Product Meta**](#product-meta-and-product-share) | The SKU, categories, brands and tags |
| [**Product Share**](#product-meta-and-product-share) | Links that share the product |
| [**Product Details**](#product-details) | The description, additional information and reviews, as tabs, accordions or stacked |
| [**Product Attributes**](#product-attributes) | The product's attributes, weight and dimensions, outside the tabs |
| [**Product Reviews**](#product-reviews) | The reviews and the review form, on their own |
| [**Upsells**](#upsells-and-related-products) | The product's upsells |
| [**Related Products**](#upsells-and-related-products) | Products related to this one |
| **Wishlist Products** | The products the visitor saved to the wishlist. See [Wishlist](general-settings/wishlist.md) |
| **Notices** | WooCommerce's messages, such as a product added to the cart |
| **Free Shipping Bar** | The progress bar toward free shipping. See [Free Shipping Bar](general-settings/free-shipping-bar.md) |
| **WooCommerce Hook** | What plugins add to one of the product's hooks. See [Plugins on Store Pages](plugins-on-store-pages.md) |

Each goes in a layout once, except **Wishlist Products** and **WooCommerce Hook**. **Size Guide**, **Wishlist**, **Compare** and the **Buy Now** button show once their feature is on in **Kalium** -> **Settings** -> **Shop**. No template holds **Sticky Add to Cart**, **Brand**, **Product Description**, **Product Attributes** or **Wishlist Products**.

An element shows nothing where a plugin removes the WooCommerce piece it stands for, so a plugin that hides prices or the add to cart form still does.

### Product Navigation

The options of the blog's **Post Navigation** (see [Single Page](../blog/single-page.md)), with these differences:

* **Type** adds **Type 4**: arrows beside the product's title, as in the templates. **Show Info on Hover**, on by default, shows the product an arrow leads to.
* **Title**: **Product Title**, **Previous / Next** or **None**.
* **Subtitle Content**: **Product Price** (the default), **Custom Labels** or **Taxonomy**.
* **Back to Shop**: on by default. It leads to the shop page while **Archive URL** is empty.

### Product Rating

In the **Content** section:

* **Icons**: **Five** (the default), filled up to the average, or **One**.
* **Average**: **None** (the default), **4.5** or **4.5/5**. It's rounded to one decimal.
* **Reviews**: the link's text. **Full** (the default) reads *(2 customer reviews)*, **Short** reads *2 reviews*, **Count** reads *(2)*, and **None** hides the link.
* **Show Without Reviews**: a product nobody has rated shows empty icons and *No reviews yet*. Off by default.

On the **Style** tab:

* **Rating**: **Style**, **Stars** (the default) or **Circles**, **Color**, **Empty Color**, **Icon Size** (per device) and **Gap** (per device).
* **Average**: **Typography** and **Color**.
* **Reviews**: **Typography** and **Color**, **Normal** and **Hover**.

<div><figure><img src="../../.gitbook/assets/woocommerce-product-rating-stars.jpg" alt=""><figcaption><p>Stars</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-rating-circle.jpg" alt=""><figcaption><p>Circles</p></figcaption></figure></div>

The **Reviews** tab of **Product Details** and **Product Reviews** have the same **Style** and **Color** for the ratings they show. Set all three alike for one look across the page.

### Product Price

The options of the product card's **Price**: its layout, where the regular price goes, what a sale saves, and their colors and typography. See [Product Card Elements](product-catalog/product-card-elements.md#price). The **Typography** on the **Advanced** tab sizes the price.

On a variable product, WooCommerce shows the chosen option's price above **Add to Cart**, in its own layout.

### Add to Cart

The element's own options are all for the **Buy Now** button. See [Buy Now](general-settings/buy-now.md).

* The quantity field's look is set in [General Settings](general-settings/README.md).
* A variable product's options show as buttons, colors and images while **Swatches** is on. See [Swatches](general-settings/swatches.md).
* What happens after a product is added is **Add to Cart Behavior**, in [Mini Cart](general-settings/mini-cart.md).
* In **Catalog Mode** the element shows nothing. See [Catalog Options](general-settings/catalog-options.md).

### Sticky Add to Cart

A bar that shows the product and one button once the page's own **Add to Cart** button has scrolled out of view at the top. Add the element anywhere in the layout: it takes no room there, and the bar stands at the edge of the screen.

In the **Content** section:

* **Look** (per device): **Bar** (the default), as wide as the screen, or **Card**, which floats over the page.
* **Position** (per device): **Bottom** (the default) or **Top**, below a sticky header.
* **Image**: the product's image. On by default.

On the **Style** tab, **Background** colors the bar, and its text turns dark or light to stay readable. The **Advanced** tab has its **Border**, **Box Shadow** and **Typography**. To show the bar on phones only, set the element's **Visible On**.

The bar follows the form on the page:

* It shows the options chosen, their price and image, and the quantity.
* Its button does what the page's own button does. While an option is missing, it reads *Select options* and leads to the first one.
* When WooCommerce can't add the product, for example because too few are in stock, the bar says why.
* At the bottom it hides as the footer comes into view.
* A product without an **Add to Cart** button has no bar, for example one that is out of stock or has no price.

In the Customizer the bar shows from the start, so you can select and style it.

<figure><img src="../../.gitbook/assets/sticky-add-to-cart-bar.png" alt="The bar with the product, its price and Add to cart at the bottom of a product page, on desktop and on a phone"><figcaption><p>The bar on desktop and on a phone</p></figcaption></figure>

### Brand

The options of the product card's **Brand**: **Show**, **Logo Width**, **Link to Brand** and **Color**. See [Product Card Elements](product-catalog/product-card-elements.md#brand).

**Product Meta** lists the brands too. Turn off its **Brands** so they don't show twice.

### Product Meta and Product Share

**Product Meta** has four switches, all on by default: **SKU**, **Categories**, **Brands** and **Tags**.

**Product Share** has the options of the blog's **Share Buttons**: **Title**, **Style** (**Labels** or **Icons**) and **Networks**. See [Single Page](../blog/single-page.md).

### Product Details

In the **Layout** section:

* **Type**: **Tabs** (the default), **Accordions** or **Stacked**.
* **Collapse All** (for **Accordions**): on by default.
* **Titles**: shows each tab's heading inside it. On by default.

In the **Tabs** section, for **Tabs**:

* **Style**: **Pills** (the default) or **Underline**.
* **Orientation**: **Horizontal** (the default) or **Vertical**.

The **Style** tab has two sections:

* **Labels**, the tabs or accordion toggles: **Typography**, **Alignment** (for horizontal tabs), **Radius**, then **Normal**, **Hover** and **Active** tabs, each with a **Color**, a **Background** for **Pills**, and a **Border**. **Underline** adds an **Indicator** and a **Line**, and **Accordions** add **Dividers**.
* **Panels**: **Title Typography** for each tab's heading and the reviews' titles, and, for **Stacked**, the **Gap** between panels.

<div><figure><img src="../../.gitbook/assets/woocommerce-product-tabs-pills.jpg" alt="" width="375"><figcaption><p>Tabs, Pills</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-underline.jpg" alt="" width="375"><figcaption><p>Tabs, Underline</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-tabs-vertical.jpg" alt="" width="375"><figcaption><p>Tabs, Vertical</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-accordions.jpg" alt="" width="375"><figcaption><p>Accordions</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-stacked.jpg" alt="" width="375"><figcaption><p>Stacked</p></figcaption></figure></div>

#### The tabs

The tabs are listed inside **Product Details** in the dock, in the order they print. A new **Product Details** starts with WooCommerce's three: **Description**, **Additional Information** and **Reviews**.

* Drag a tab up or down to reorder it.
* Hide a tab with its eye. It keeps its place for when you show it again.
* Remove a tab, and add it back with **Add Tab**. Each of WooCommerce's three goes in once.
* **Add Tab** also offers **Size Guide**, a tab that opens the product's size guide. See [Size Guide](general-settings/size-guide.md).
* **Title** replaces the tab's label and its heading, WooCommerce's when empty. A title you type can be translated. See [Translating Builder Text](../../translation/translating-builder-text.md).
* **Display Conditions**, on the tab's **Advanced** tab, show the tab only where they match, for example on the products of one category. See [Display Conditions](../../builder/display-conditions.md).

**Reviews** also has the **Layout** of [Product Reviews](#product-reviews) and the **Rating** options. Tabs that plugins add keep their place among these by the priority the plugin gives them.

#### Additional Information

**Layout**, in the settings of the **Additional Information** tab, sets how the product's attributes show:

* **Table** (the default): striped rows.
* **Lines**: the label at the start and the value at the end, with a line under them.
* **Columns**: a small label above each value.
* **Inline**: the label and its value as one line of text.

**Lines** and **Columns** also have **Columns** (per device), 1 to 6. When empty, they follow the space there is.

The tab's **Style** tab has three sections:

* **Rows**: **Row Gap** (per device), **Column Gap** (per device) for **Lines** and **Columns**, the **Stripes** color for **Table**, and the **Dividers** for **Lines**.
* **Labels**: **Typography** and **Color**.
* **Values**: **Typography** and **Color**, and for **Lines** an **Alignment**, **Start** or **End** (the default).

{% hint style="warning" %}
Screenshot needed: open a product with five or more attributes and set the Additional Information tab's Layout to each choice in turn. Show: the tab's panel only, one capture per layout (Table, Lines, Columns, Inline), to be placed as four tabs. Caption: the layout's name.
{% endhint %}

#### Custom Tab

A **Custom Tab** is a tab of your own, built from elements. Add as many as you need.

1. In the dock, click **Add Tab** under **Product Details**.
2. Pick **Custom Tab**. Its settings open.
3. Enter its **Title**, the tab's label and its panel's heading.
4. Add elements inside it, such as a **Text**, an **Image**, a **Section** or a **Row** of columns.
5. Drag it to its place among the tabs.
6. Click **Publish**.

A Custom Tab holds what a **Group** holds and has a Group's settings, such as **Direction** and **Gap**. One with nothing to show prints no tab. It's the one tab you can duplicate.

{% hint style="warning" %}
Screenshot needed: open WooCommerce -> Product Page and add a Custom Tab titled "Shipping" holding a Text element. Show: the dock with Product Details open and the Custom Tab among the tabs, and the tab selected on the product in the preview. Caption: "A Custom Tab built from elements".
{% endhint %}

### Product Attributes

The product's attributes, weight and dimensions, for a page that shows them outside **Product Details**. It has the **Layout** and the **Style** options of the [Additional Information](#additional-information) tab.

**Product Description** does the same for the description and has no options of its own. To build a page without tabs, hide or remove the two tabs and add these two elements where you want them.

### Product Reviews

The reviews and their form, on a product that takes reviews. To show the reviews outside **Product Details**, hide its **Reviews** tab and add this element.

**Layout** is **Standard** (the default), the reviews beside the form, or **List**, which suits a narrow column such as an accordion beside the gallery: one column without avatars, and the form behind an **Add a review** button.

Its **Style** tab has **Titles**, the **Typography** of the reviews' title and the form's, and **Rating**.

### Upsells and Related Products

Each lists products in the **Grid Product Card** of **Default Catalog**. See [Product Card](product-catalog/product-card.md).

* **View**: **Grid** (the default) or **Carousel**.
* **Products to Show**: 1 to 12. **Upsells** shows all when empty, **Related Products** 4 by default.
* **Columns** (per device): 4, 2 and 1 by default.
* **Gap** (per device): 24px when empty.

Both take a **Background**, and their **Typography** sizes the list's heading. Upsells come from the product's **Linked Products** in WooCommerce. Related products are picked by WooCommerce, in random order.

#### Carousel

With **View** on **Carousel**, the products are slides in one row that visitors swipe, drag or step through. **Columns** sets how many are in view. Arrows and pagination show only when there are more products than **Columns**: with 4 columns, set **Products to Show** to 5 or more.

The **Content** tab gets a **Carousel** section:

* **Arrows**: on by default.
* **Pagination**: **None** (the default), **Dots**, **Numbers** or **Progress Bar**.
* **Position**: **Over the Slides**, **Beside** or **Below** (the default). **Beside** shows as **Below** on a phone.
* **Show on Hover** (for **Over the Slides**): the arrows and pagination show only while the pointer is over the carousel.
* **Show Part of the Next Slide**: off by default.
* **Move By**: **One Slide** (the default) or **All in View**.
* **Loop**: the carousel goes on from the first product after the last. Off by default.
* **Auto Play**: the seconds each slide shows. Empty or 0, the carousel doesn't move by itself.

The **Style** tab gets one too: **Arrows and Pagination** and **Arrow Background**, each with a **Normal** and a **Hover** color, and **Arrow Size**, 24px when empty.

The cart's **Cross-sells** element has the same **View** and carousel options.
