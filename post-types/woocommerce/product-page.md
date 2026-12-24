---
description: >-
  Lay out every product page in the builder: the four templates, the sticky
  summary, the product elements and their options, the sidebar and views.
---

# Product Page

**Product Page** lays out each product in the builder. This page covers its four templates and the sticky summary, the product elements and their options, the sidebar, and giving some products a layout of their own with views.

<figure><img src="../../.gitbook/assets/product-page-overview.png" alt="The Product Page section: 1 marks the Product Page Layout card, 2 the builder docked under a product in the preview"><figcaption><p>WooCommerce -> Product Page</p></figcaption></figure>

***

### Open the Product Page

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Click **Product Page**.
3. Change the layout in the dock that opens at the bottom of the screen.
4. Click **Publish**.

The section holds **Product Page Layout**, and its list of views once you add one. Click **Show Page in Preview**, the eye icon in the section's title bar, to see one of your latest products that has gallery images, so a change of the gallery's **Type** shows. How the dock, rows, columns and devices work is covered once, on [How the Builder Works](../../builder/README.md).

The layout prints in place of WooCommerce's `single-product.php`, a child theme's copy included. A template that a plugin supplies from its own folder still loads.

***

### Templates

**Product Page** offers four templates. **Standard** is the default.

| Template | What it holds |
| --- | --- |
| **Standard** | **Notices**, then the **Product Gallery** in half the row and the summary beside it: **Breadcrumb**, **Product Title** with **Product Navigation** beside it, **Product Rating**, **Short Description**, **Product Price**, **Size Guide**, **Add to Cart**, **Wishlist** and **Compare** side by side, **Product Meta**, **Product Share** and a **WooCommerce Hook**. Below, **Product Details**, **Upsells** and **Related Products**, a group each. |
| **Sidebar** | Standard's content in a column three quarters of the row wide, with **Upsells** and **Related Products** three products a row, and a **Widget Area** in the last quarter. On mobile, the widgets go below. |
| **Wide Gallery** | Standard with a wider gallery, seven of the row's twelve columns, showing the images as **Grid 2**. |
| **Accordion** | Standard with **Product Details** inside the summary as **Accordions**, its **Reviews** hidden, and a **Product Reviews** group where Standard has its tabs. |

On mobile, the gallery and the summary stack, the gallery first.

All four also hold the **Size Guide** element, between **Product Price** and **Add to Cart**. It shows nothing on a product without a [size guide](general-settings/size-guide.md).

To apply a template:

1. Open **WooCommerce** -> **Product Page**.
2. Click **Templates**.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

A template replaces the whole layout. See [Templates](../../builder/README.md#templates).

<figure><img src="../../.gitbook/assets/product-page-templates.png" alt="The dock's Templates tab for the Product Page, showing Standard, Sidebar, Wide Gallery and Accordion"><figcaption><p>Product Page templates</p></figcaption></figure>

#### The sticky summary

In all four templates, the summary's column is **Sticky** on desktop and tablet: it stays in view, below a sticky header, while a taller gallery scrolls. On mobile it scrolls with the page.

It's the column's **Position**, on the **Advanced** tab, set per device. To turn it off:

1. In the dock, click the cog on the summary's column.
2. Open the **Advanced** tab.
3. In **Layout**, pick the desktop device and set **Position** to **Default**.
4. Click **Publish**.

**Position Offset**'s top sets the gap below the header. Any element can be sticky. See [Sticky position](../../builder/element-settings.md#sticky-position).

***

### Elements

A product layout offers the Core elements, such as **Breadcrumb**, **Heading**, **Text**, **Group** and **Widget Area**, and these **Shop** elements:

| Element | What it shows |
| --- | --- |
| **Product Gallery** | The product's images and [videos](general-settings/product-videos.md), with its **Sale Badge** |
| **Product Title** | The product's name |
| **Product Navigation** | Links to the previous and next products |
| **Product Rating** | The average rating and a link to the reviews, once the product has a rating |
| **Short Description** | The product's short description |
| **Product Price** | The price |
| **Size Guide** | The link that opens the product's size guide. It shows while **Size Guide** is on in **Kalium** -> **Settings** -> **Shop**, on products that have a guide. See [Size Guide](general-settings/size-guide.md) |
| **Add to Cart** | WooCommerce's form for the product's type: the quantity and button, a variable product's options, a grouped product's list or an external product's link. It also holds the **Buy Now** button, while **Buy Now** is on in **Kalium** -> **Settings** -> **Shop** |
| **Wishlist** | The button that saves the product to the wishlist. It shows while **Wishlist** is on in **Kalium** -> **Settings** -> **Shop**. See [Wishlist](general-settings/wishlist.md) |
| **Compare** | The button that marks the product for comparison. It shows while **Compare** is on in **Kalium** -> **Settings** -> **Shop**. See [Compare](general-settings/compare.md) |
| **Brand** | The product's brands, as logos, names or both |
| **Product Meta** | The SKU, categories, brands and tags |
| **Product Share** | Links that share the product |
| **Product Details** | The description, additional information and reviews, as tabs, accordions or stacked, with a tab for the size guide, Custom Tabs of your own and the tabs plugins add |
| **Product Reviews** | The reviews and the review form, on their own |
| **Upsells** | The product's upsells |
| **Related Products** | Products related to this one |
| **Wishlist Products** | The products the visitor saved to the wishlist. See [Wishlist](general-settings/wishlist.md#the-wishlist-products-element) |
| **Notices** | WooCommerce's messages, such as a product added to the cart |
| **Free Shipping Bar** | The progress bar toward free shipping |
| **WooCommerce Hook** | What plugins add to one of the product's WooCommerce hooks |

Each goes in a layout once, except **Product Navigation**, **Product Share**, **Wishlist Products** and **WooCommerce Hook**.

The Core elements are described on [Elements](../../builder/elements.md). The settings every element shares, such as **Margin**, **Visible On** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

{% hint style="info" %}
An element shows nothing where a plugin removes the WooCommerce output it stands for, so a plugin that hides prices or the add to cart form still does. Every template ends the summary with a **WooCommerce Hook**, so what a plugin adds after the summary's last piece shows there. See [Plugins on Store Pages](plugins-on-store-pages.md).
{% endhint %}

***

### Element options

#### Product Gallery

**Type** decides how the images show, and which of the other options appear. **Thumbnails Bottom** is the default.

| Type | Layout |
| --- | --- |
| **Thumbnails Bottom** | A slider with thumbnails below it |
| **Thumbnails Right** | A slider with thumbnails on its right |
| **Thumbnails Left** | A slider with thumbnails on its left |
| **Grid 1** to **Grid 4** | The images in a grid, each in its own arrangement |
| **Simple** | A slider without thumbnails |
| **Carousel** | Several images side by side, sliding |

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-bottom.jpg" alt="" width="375"><figcaption><p>Thumbnails Bottom</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-left.jpg" alt="" width="375"><figcaption><p>Thumbnails Left</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-thumbnail-right.jpg" alt="" width="375"><figcaption><p>Thumbnails Right</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-1.jpg" alt="" width="375"><figcaption><p>Grid 1</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-2.jpg" alt="" width="375"><figcaption><p>Grid 2</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-3.jpg" alt="" width="375"><figcaption><p>Grid 3</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-grid-4.jpg" alt="" width="375"><figcaption><p>Grid 4</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-gallery-simple.jpg" alt="" width="375"><figcaption><p>Simple</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-gallery-carousel.jpg" alt="" width="375"><figcaption><p>Carousel</p></figcaption></figure></div>

In the **Layout** section:

* **Gap** (per device): the space between images, 30px when empty. Every type but **Simple**.
* **Max Items**: 1 to 6. Empty shows all.
* **Item Max Width** (per device), for **Carousel**: the widest a slide can be. It starts at WooCommerce's **Main image width**.

In the **Thumbnails** section, for the three thumbnails types:

* **Carousel Thumbnails**: on by default. The thumbnails slide.
* **Auto Thumbnails Per View**, for **Thumbnails Right** and **Thumbnails Left**: the thumbnails keep their own height instead of a set number.
* **Thumbnails Per View** (per device): 2 to 6, 4 when empty.

In the **Grid** section, for the grids:

* **Stretch**: the grid reaches the edge of the window.
* **Carousel on Mobile**: on by default. The grid turns into a slider on phones.

In the **Slider** section, for the slider types and a grid on phones:

* **Auto Play**, for the slider types: the seconds each image shows, 5 by default. 0 turns it off.
* **Navigation**: **Arrows** (ticked by default) and **Dots**.
* **Animation**: **Slide** (the default) or **Fade**. Every slider type but **Carousel**.

In the **Content** section:

* **Enlarge Icon**: on by default. Opens the image in a lightbox.
* **Mouse/Touch Behavior**: what the pointer or a tap does on the image. **Zoom** (the default), **Lightbox** or **None**.
* **Video Playback**, for the videos in the gallery: **Player** (the default) waits for a click and plays with sound. **Silent Loop** plays without sound while the video is in view, and a click pauses it. See [Product Videos](general-settings/product-videos.md).

**Sale Badge**, listed inside the gallery, is the product's sale, featured, out of stock or backorder badge. To hide it, click **Hide** in its settings. Its options:

* **Badge Style**: **Default**, **Regular**, **Circle** or **Triangle**. **Default** follows **General Settings** -> **Product Badge**. See [Product Badges](general-settings/product-badges.md).
* **Outline**, **Size**, **Square Size** and **Border Radius**, depending on the style.
* **Corner**: **Top Right** (the default), **Top Left**, **Bottom Left** or **Bottom Right**. It's the main image's corner beside thumbnails, and the whole gallery's otherwise.
* **Offset**: the badge's distance from the corner. A **Triangle** fills its corner instead.

The image sizes come from WooCommerce. See [Product Images](product-images.md).

#### Product Title and Short Description

WooCommerce's own, with no options. The **Typography** of **Product Title**, on the **Advanced** tab, sizes the title.

#### Product Price

The same options as the product card's **Price**: its layout, where the regular price goes, what a sale saves, and their colors and typography. See [Price](product-catalog/product-card.md#price). The **Typography** on the **Advanced** tab sizes the price. It shows nothing while **Hide Prices** is on.

On a variable product, WooCommerce shows the chosen option's price above **Add to Cart**, in its own layout.

#### Product Rating

The average rating, with a link to the reviews. In the **Content** section:

* **Icons**: **Five** (the default), filled up to the average, or **One**.
* **Average**: **None** (the default), **4.5** or **4.5/5**. It's rounded to one decimal.
* **Reviews**: the link's text. **Full** (the default) reads *(2 customer reviews)*, **Short** reads *2 reviews*, **Count** reads *(2)*, and **None** hides the link.
* **Show Without Reviews**: off by default. When on, a product nobody has rated shows empty icons and *No reviews yet*.

On the **Style** tab:

* **Rating**: **Style**, **Stars** (the default) or **Circles**, **Color**, **Empty Color**, **Icon Size** (per device) and **Gap** (per device).
* **Average**: **Typography** and **Color**.
* **Reviews**: **Typography** and **Color**, **Normal** and **Hover**.

**Product Details**' **Reviews** and **Product Reviews** have the same **Style** and **Color** for the ratings they show. Set all three alike for one look across the page.

<div><figure><img src="../../.gitbook/assets/woocommerce-product-rating-stars.jpg" alt=""><figcaption><p>Stars</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-rating-circle.jpg" alt=""><figcaption><p>Circles</p></figcaption></figure></div>

#### Product Navigation

The options of the blog's **Post Navigation**, with these differences:

* **Type** adds **Type 4**: arrows beside the product's title, as in the templates. **Show Info on Hover**, on by default, shows the product an arrow leads to on hover.
* **Title**: **Product Title**, **Previous / Next** or **None**.
* **Subtitle Content**: **Product Price** (the default), **Custom Labels** or **Taxonomy**.
* **Back to Shop**: on by default. It leads to the shop page while **Archive URL** is empty.

See [Post Navigation](../blog/single-page.md#post-navigation) for the rest.

#### Size Guide

The link that opens the product's size guide, in a popup or an off-canvas panel. It shows while **Size Guide** is on in **Kalium** -> **Settings** -> **Shop**, on products that have a guide, in **Catalog Mode** too. [Size Guide](general-settings/size-guide.md) covers making one.

* **Label**: the link's text. When empty, the **Title** in **General Settings** -> **Size Guide**.
* **Icon**: a ruler before the text. On by default.
* **Display**: **Link** (the default) or **Button**. **Size**, **Border**, **Box Shadow** and **Effects** in the **Advanced** tab change the button itself, so a **Width** of 100% makes it fill its row.

With an **Attribute** picked in **General Settings** -> **Size Guide**, the link moves beside that attribute's options, and the element shows nothing on the products that have them.

#### Add to Cart

It shows nothing in **Catalog Mode**. What happens after a product is added is **Add to Cart Behavior**, in [Mini Cart](general-settings/mini-cart.md#add-to-cart-behavior).

Its options are for the **Buy Now** button, which takes the shopper straight to the checkout. It shows while **Buy Now** is on in **Kalium** -> **Settings** -> **Shop**. [Buy Now](general-settings/buy-now.md) covers what it checks out.

* **Buy Now Button**: on by default.
* **Show When**: which products have the button. Every product that can be bought, without a condition.
* **Label**: the button's text. *Buy now* when empty.
* **Layout**: **Inline** (the default), beside **Add to Cart**, or **Stacked**, on a row of its own.
* **Primary Button**: the filled one, **Add to Cart** (the default) or **Buy Now**. The other is outlined.
* On the **Style** tab, the button's **Background**, **Text** and **Border**, for **Normal** and **Hover**.

A variable product's options show as buttons, colors and images while **Swatches** is on in **Kalium** -> **Settings** -> **Shop**. See [Swatches](general-settings/swatches.md).

#### Brand

The same options as the product card's **Brand**: **Show**, **Logo Width**, **Link to Brand** and **Color**. See [Product Card](product-catalog/product-card.md#brand). No template includes it, so add it yourself.

**Product Meta** lists the brands too. Turn off its **Brands** so they don't show twice.

#### Product Meta

Four switches, all on by default: **SKU**, **Categories**, **Brands** and **Tags**. With nothing to show, it takes no room.

#### Product Share

The options of the blog's **Share Buttons**: **Title**, **Style** (**Labels** or **Icons**) and **Networks**. See [Share Buttons](../blog/single-page.md#share-buttons).

#### Product Details

In the **Layout** section:

* **Type**: **Tabs** (the default), **Accordions** or **Stacked**.
* **Collapse All**, for **Accordions**: on by default.
* **Titles**: on by default. Shows each tab's heading inside it.

In the **Tabs** section, for **Tabs**:

* **Style**: **Pills** (the default) or **Underline**.
* **Orientation**: **Horizontal** (the default) or **Vertical**.

The **Style** tab has two sections:

* **Labels**, the tabs or accordion toggles: **Typography**, **Alignment** (for horizontal tabs), **Radius**, then **Normal**, **Hover** and **Active** tabs, each with a **Color**, a **Background** for **Pills**, and a **Border**. **Underline** adds an **Indicator** and a **Line**, and **Accordions** add **Dividers**.
* **Panels**: **Title Typography** for each tab's heading and the reviews' titles, and, for **Stacked**, the **Gap** between panels.

<div><figure><img src="../../.gitbook/assets/woocommerce-product-tabs-pills.jpg" alt="" width="375"><figcaption><p>Tabs, Pills</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-underline.jpg" alt="" width="375"><figcaption><p>Tabs, Underline</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/woocommerce-product-tabs-vertical.jpg" alt="" width="375"><figcaption><p>Tabs, Vertical</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-accordions.jpg" alt="" width="375"><figcaption><p>Accordions</p></figcaption></figure> <figure><img src="../../.gitbook/assets/woocommerce-product-tabs-stacked.jpg" alt="" width="375"><figcaption><p>Stacked</p></figcaption></figure></div>

**The tabs**

The tabs are listed inside **Product Details** in the dock, in the order they print. A new **Product Details** starts with WooCommerce's three, **Description**, **Additional Information** and **Reviews**, in WooCommerce's order.

* **Reorder** a tab by dragging it up or down in the list.
* **Hide** a tab with its eye. A hidden tab keeps its place for when you show it again.
* **Remove** a tab, and add it back with **Add Tab**. **Description**, **Additional Information** and **Reviews** go in once each, and only inside **Product Details**.
* **Title** replaces the tab's label and its heading, WooCommerce's when empty. A title you type can be [translated](../../translation/translating-with-wpml.md#translating-header-footer-and-layout-text). **Reviews** also has a **Layout**, the same as [Product Reviews](#product-reviews), and the **Rating** options. **Additional Information** has a **Layout** of its own, below.
* **Display Conditions**, on the tab's **Advanced** tab, show the tab only where they match, for example on the products of one category. A tab whose conditions don't match isn't printed. See [Show When](../../builder/element-settings.md#show-when).

Tabs that plugins add keep their place among these by the priority the plugin gives them. With the three in WooCommerce's order, they print where WooCommerce would print them.

**Additional Information layouts**

**Layout**, in the settings of the **Additional Information** tab, sets how the product's attributes show:

* **Table** (the default): striped rows.
* **Lines**: the label at the start and the value at the end, with a line under them.
* **Columns**: a small label above each value.
* **Inline**: the label and its value as one line of text.

**Lines** and **Columns** also have **Columns** (per device), 1 to 6. When empty, they follow the space there is: in an accordion beside the gallery **Lines** takes one column, and across the page two.

The tab's **Style** tab has three sections:

* **Rows**: **Row Gap** (per device), **Column Gap** (per device) for **Lines** and **Columns**, the **Stripes** color for **Table**, and the **Dividers** for **Lines**.
* **Labels**: **Typography** and **Color**.
* **Values**: **Typography** and **Color**, and for **Lines** an **Alignment**, **Start** or **End** (the default).

**Size Guide tab**

**Add Tab** also offers **Size Guide**, a tab that opens the product's [size guide](general-settings/size-guide.md) in its popup or panel. The tab that was open stays open. **Accordions** work the same way, and **Stacked**, which has no labels to click, shows the guide's link.

It goes in once, and no template holds it. Its **Title** is the tab's label, the **Title** in **General Settings** -> **Size Guide** when empty. A product without a guide has no such tab.

**Custom Tab**

A **Custom Tab** is a tab of your own, built from elements. Add as many as you need.

1. In the dock, click **Add Tab** under **Product Details**.
2. Pick **Custom Tab**. Its settings open.
3. Enter its **Title**, the tab's label and its panel's heading. Untitled, it reads **Custom Tab**.
4. Add elements inside it, such as a **Text**, an **Image**, a **Section** or a **Row** of columns.
5. Drag it to its place among the tabs.
6. Click **Publish**.

A Custom Tab holds what a **Group** holds and has a Group's settings, such as **Direction** and **Gap**. One with nothing to show prints no tab. Unlike the other tabs, a Custom Tab can be duplicated. With the other four tabs in, **Add Tab** adds a Custom Tab at once.

To show the reviews somewhere else, hide the **Reviews** tab and add a **Product Reviews** element.

#### Product Reviews

The reviews and their form, on a product that takes reviews.

**Layout** is **Standard** (the default), the reviews beside the form, or **List**, which suits a narrow column such as an accordion beside the gallery: one column without avatars, and the form behind an **Add a review** button.

Its **Style** tab has **Titles**, the **Typography** of the reviews' title and the form's, and **Rating**.

#### Upsells and Related Products

Each lists products in the **Grid Product Card** of **Default Catalog**. See [Product Card](product-catalog/product-card.md).

* **View**: **Grid** (the default) or **Carousel**. See [Show products in a carousel](#show-products-in-a-carousel) below.
* **Products to Show**: 1 to 12. **Upsells** shows all when empty, **Related Products** 4 by default.
* **Columns** (per device): 4, 2 and 1 by default.
* **Gap** (per device): 24px when empty.

Both take a **Background**. Their **Typography** sizes the list's heading. Upsells come from the product's **Linked Products** in WooCommerce. Related products are picked by WooCommerce, in random order.

#### Show products in a carousel

With **View** on **Carousel**, the products are slides in one row that visitors swipe, drag or step through. **Columns** sets how many are in view and **Gap** the space between them, on each device.

{% hint style="info" %}
Arrows and pagination show only when there are more products than **Columns**. With 4 columns, set **Products to Show** to 5 or more.
{% endhint %}

The **Content** tab gets a **Carousel** section:

* **Arrows**: on by default.
* **Pagination**: **None** (the default), **Dots**, **Numbers** or **Progress Bar**.
* **Position**: **Over the Slides**, **Beside** or **Below** (the default). Shown while there are arrows or a pagination. **Beside** shows as **Below** on a phone.
* **Show on Hover**, for **Over the Slides**: the arrows and pagination show only while the pointer is over the carousel.
* **Show Part of the Next Slide**: off by default.
* **Move By**: **One Slide** (the default) or **All in View**.
* **Loop**: off by default. The carousel goes on from the first product after the last. With too few products, it rewinds instead.
* **Auto Play**: the seconds each slide shows. Empty or 0, the carousel doesn't move by itself.

The **Style** tab gets a **Carousel** section too: **Arrows and Pagination** and **Arrow Background**, each with a **Normal** and a **Hover** color, and **Arrow Size**, 24px when empty.

***

### The sidebar

The product page's sidebar is a **Widget Area** element in a column of the layout. The **Sidebar** template has one.

* Left on **Default**, it shows the **Single Product** widget area. Fill it under **Appearance** -> **Widgets**.
* Its column's width and place in the row decide where it sits. To show it on the left, drag its column before the content's column.
* A Widget Area without widgets takes no room.

{% content-ref url="../../general/sidebars/widget-areas.md" %}
[widget-areas.md](../../general/sidebars/widget-areas.md)
{% endcontent-ref %}

***

### Product Page views

A view gives some products a layout of their own, for example the products of one category.

1. Open **WooCommerce** -> **Product Page**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title** and click **Duplicate**.
4. Set the view's **Display Conditions**.
5. Change its layout.
6. Click **Publish**.

The section then lists **Default Product Page**, each view with its switch, and **Add Product Page View**. How views are added, ordered and matched is covered on Views:

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### A product inside another page

WooCommerce's `[product_page]` shortcode shows a product inside a page or a post. It shows in **Default Product Page**'s layout, never a view's, at the width of the place it sits in. What plugins add around a product's page, before and after its content and in WooCommerce's sidebar, doesn't show there.

A password protected product shows WordPress's password form in place of the layout.

***

### Related pages

{% content-ref url="product-images.md" %}
[product-images.md](product-images.md)
{% endcontent-ref %}

{% content-ref url="product-catalog/README.md" %}
[README.md](product-catalog/README.md)
{% endcontent-ref %}

{% content-ref url="plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](plugins-on-store-pages.md)
{% endcontent-ref %}
