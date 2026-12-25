---
description: Fix add to cart, the mini cart, store pages and their layouts, columns, filters, the product gallery, swatches, the wishlist, compare, size guides, Buy Now, the checkout and the free shipping bar.
---

# Shop Problems

Every store page is a builder layout in **Appearance** -> **Customize** -> **WooCommerce**, so most problems here come down to what a layout holds or to a switch in **Kalium** -> **Settings** -> **Shop**. Payments, shipping, tax and stock are WooCommerce's own, under **WooCommerce** -> **Settings**.

### Add to Cart is missing or does nothing

1. Check **Catalog Mode** in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Catalog Options**. On, it removes every add to cart button and sends the cart and checkout to the shop page. See [Catalog Options](../post-types/woocommerce/general-settings/catalog-options.md).
2. Check that the layout holds an **Add to Cart** element and that it isn't hidden. The product page needs one, and so does each product card.
3. Open the browser's console. A JavaScript error usually comes from script combining or delaying. See [the four checks](README.md#the-four-checks).

A button that's disabled for logged-out visitors only is a setting of WooCommerce or of a membership plugin.

### The mini cart doesn't open, or opens the wrong way

The header's cart icon is the **Cart** element, and its **Click** setting decides what a click does.

* It goes to the cart page: **Click** is **Goes to the Cart Page**. Set it to **Opens the Mini Cart**.
* It opens as a drawer and you want a popup, or the reverse: set **Type** in **WooCommerce** -> **General Settings** -> **Mini Cart**. For a popup, the Cart element's **Shows On** picks **Click** or **Hover**.
* It doesn't open after a product is added: set **Add to Cart Behavior** to **Show Mini Cart** in the same section. With **Type** on **Popup**, the page also has to show a header **Cart** element for the popup to open under. If the header has none, or hides it on that device, set **Type** to **Drawer**.
* The **Style** options change nothing: **Type** is **Popup**. The **Style** tab styles the drawer only.

See [Mini Cart](../post-types/woocommerce/general-settings/mini-cart.md).

### The cart is missing from the header

1. Check that WooCommerce is active. The **Cart** element needs it.
2. Open the header in **Appearance** -> **Customize** -> **Header** and check that its layout holds a **Cart** element.
3. Check the element's **Hide when Empty**. On, the cart hides until something is in it.

### My Cart, Checkout or My Account page content doesn't show

While a page's **Layout Builder** is on, which it is by default, the page shows its layout in place of its own content. A note under the switch tells you when the page holds content of its own.

Move the content into the layout, for example in a **Text** element, or turn the page's switch off. See [The Layout Builder switch](../post-types/woocommerce/README.md#the-layout-builder-switch).

### The cart or checkout looks like WooCommerce's own

That page's **Layout Builder** is off, so WooCommerce prints the page and the layout is unused. On a site updated from Kalium 4, the upgrade turns the switch off for a Cart or Checkout page that held WooCommerce's block, and for a My Account page without the account shortcode.

Turn **Layout Builder** on to use the layout. See [WooCommerce](../post-types/woocommerce/README.md).

### A plugin's button or field is missing from a store page

Plugins add to WooCommerce's pages through its hooks. In a layout, that output stands beside the element it belonged to and moves with it.

1. If you removed or hid that element, show it again.
2. If the plugin prints where no element stands, add a **WooCommerce Hook** element for its hook.
3. If the plugin only adds to WooCommerce's Cart or Checkout block, turn that page's **Layout Builder** off and keep the block on the page.

A plugin's checkout fields print inside **Billing Details** or **Shipping Details**. When its output shows twice, look in the layout for a **WooCommerce Hook** of the same hook, or a **Section** or **Text** element that shows the same thing.

See [Plugins on Store Pages](../post-types/woocommerce/plugins-on-store-pages.md).

A section placed on a store page that doesn't show is on [Template Part Problems](template-part-problems.md).

### The shop shows the wrong number of columns

**Columns** is a setting of the **Products Loop** element in the **Product Catalog** layout, set per device: 3 on desktop, 2 on tablet and 1 on mobile by default.

1. Open **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog** and click the **Products Loop**.
2. Click the device icon beside **Columns** and set each device.
3. If the shop still shows the old count, click the count you want in the **Columns Switcher**, or test in a private window. A visitor's pick in the switcher wins over **Columns** and is remembered.

See [Product Catalog](../post-types/woocommerce/product-catalog/README.md).

### The Columns Switcher doesn't show

The switcher shows on desktop only, and not on a page that lists no products. In its **Views**, tick more than one choice: with one, there's nothing to switch.

### The shop's sidebar is hidden

The **Filters Toggle** shows and hides the layout's **Filters**, or its **Widget Area** where the layout has no Filters.

1. Check the toggle's **Default State**. It sets whether the sidebar starts shown or hidden, and a visitor's own click is remembered.
2. If the sidebar is a **Widget Area**, add widgets to **Shop Archive** in **Appearance** -> **Widgets**. An empty widget area takes no room, and the toggle hides with it.

On tablets and phones the sidebar always opens as a drawer from the toggle.

### The shop's filters don't show, or show no numbers

Kalium's filters are the **Filters** element of the **Product Catalog** layout.

* One filter is missing: a filter shows only where it has something to offer. None of the page's products may have that attribute, brand or rating, or they all cost the same.
* The numbers are missing: turn on **Product Count** in that filter. On a link to a filtered page, the numbers come once you move over the filters.
* Each pick reloads the page: one of WooCommerce's filter widgets or blocks is in the layout too. Use one or the other.
* The shop is slow: bots can request thousands of filter combinations. The filters page has the `robots.txt` lines and the firewall rule.

See [Product Filters](../post-types/woocommerce/product-catalog/product-filters.md).

### Pagination loses my filters

With Kalium's filters and with WooCommerce's filter widgets, the next pages keep the filters. With a filter plugin, that depends on the page addresses the plugin writes. Check its settings, and update it and Kalium.

### The product gallery looks wrong

The **Product Gallery** element's **Type** decides what the gallery shows, and each type has its own options.

1. Open **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page** and click the **Product Gallery**.
2. Check **Type**. **Simple** is a slider without thumbnails.
3. Check **Carousel on Mobile**. On, which is the default, a grid turns into a slider on phones.
4. Check **Mouse/Touch Behavior** for zoom: **Zoom**, **Lightbox** or **None**.

The sizes the gallery loads are WooCommerce's product image sizes. A product that uses Elementor's full width page template shows WooCommerce's own gallery, because Elementor's product widget expects it. See [Product Gallery](../post-types/woocommerce/product-gallery.md).

### A product's video doesn't show

1. Turn on **Product Videos** in **Kalium** -> **Settings** -> **Shop**. It's off by default.
2. Click **Update** on the product. A video is saved with it.
3. Check **Max Items** on the **Product Gallery** element. It counts images and videos together.
4. Check that the video can play: a file has to be in the Media Library, and a YouTube or Vimeo video has to be public and allow embedding.

A product page built with Elementor shows WooCommerce's gallery, without these videos. See [Product Videos](../post-types/woocommerce/general-settings/product-videos.md).

### A shared gallery image or video doesn't show on a product

1. Check that the entry isn't hidden with the eye in the list.
2. Check its **Display Conditions**. For a category's products use **Current Product** -> **Has** -> **Category**. **WooCommerce** -> **Product Category Archive** is the page that lists the category.
3. Check the product. It needs an image or a video of its own, and one it already holds isn't added twice.
4. Check that a YouTube or Vimeo video is public and allows embedding.

**Show on Page**, in an entry's settings, is offered only while the preview shows that image or video. In a gallery without thumbnails, slide to it first. See [Shared Gallery Media](../post-types/woocommerce/general-settings/shared-gallery-media.md).

### Products show dropdowns, not swatches

1. Turn on **Swatches** in **Kalium** -> **Settings** -> **Shop**. A site updated from Kalium 4 starts with it off.
2. Check **Text Attributes** in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Swatches**. **Dropdown** keeps text attributes as dropdowns.
3. If a swatches plugin is active, turn Kalium's **Swatches** off. Kalium doesn't check for one.

A color shows as a button with its name when the value has no color or image, or when its attribute's **Type** isn't **Color / image**, which needs WooCommerce 10.9 or later. Set both in **Products** -> **Attributes**.

On the shop, a card shows swatches only if it holds a **Swatches** element, as eight of the Grid templates do, and only for a product with two or more values of a Color / image attribute. For a text attribute such as Size, pick it in the element's **Attribute**. A card saved in Kalium 4 holds no **Swatches** element. See [Swatches](../post-types/woocommerce/general-settings/swatches.md).

### The wishlist button or the wishlist doesn't show

1. Turn on **Wishlist** in **Kalium** -> **Settings** -> **Shop**. It's off by default.
2. Check **Available To**. On **Logged-in Users**, guests see no wishlist buttons and are asked to log in where the list would be.
3. Check that the layout holds a **Wishlist** element. Eight product card templates and all four Product Page templates do.
4. Check **Catalog Mode**. It hides the wishlist button.
5. Pick a **Wishlist Page** in **Kalium** -> **Settings** -> **Shop**. The list shows on that page, and the header's **Wishlist** element is grayed out until one is picked.

Other things the wishlist does:

| What you see | Why |
| --- | --- |
| The **Wishlist Page** shows no list, or shows YITH's | **Wishlist Page** names another page or none, or the page isn't published |
| **Open Wishlist** removes the product | No **Wishlist Page** is picked |
| The header's **Wishlist** shows no number | Nothing is saved yet, its **Badge** is off, or its **Icon** was cleared. The number sits on the icon |
| A wishlist in the sidebar shows the whole table | Set the block's **View** to **List**, and **Products to Show** to a few |
| A saved product left the list | It was deleted or unpublished, the list passed 100 products, or a guest's **Cookie Lifetime** ran out. A guest's list is kept in one browser |

See [Wishlist](../post-types/woocommerce/general-settings/wishlist.md).

### The Compare button or the comparison doesn't show

1. Turn on **Compare** in **Kalium** -> **Settings** -> **Shop**. It's off by default.
2. Check that the layout holds a **Compare** element. Eight product card templates and all four Product Page templates do. A card saved in Kalium 4 doesn't.
3. If the comparison opens in a dialog and you want your page, set **Open In** to **Page** and pick a published page in **Compare Page**.

Other things the comparison does:

| What you see | Why |
| --- | --- |
| Cards show the button only once touched, on phones and tablets | The element's **Visibility** is **Hover** there. Set it to **Always** on tablet, and phones follow |
| An attribute is missing | A compared product doesn't have it, or has it with **Visible on the product page** unchecked. An attribute typed on one product doesn't match one picked from **Products** -> **Attributes** on another |
| No attribute shows | **Attributes** is off under **Rows** in **General Settings** -> **Compare** |
| **Only show differences** is missing | Only one product is marked, or no row has the same value for every product |
| The **Compare Page** shows no comparison | **Open In** is **Dialog**, or **Compare Page** names another page |
| The compare bar doesn't show | No product is marked, the visitor hid it with the header's **Compare** link, or the page is the cart, the checkout, the account, order tracking or the comparison itself |
| A marked product left the comparison | It was deleted, unpublished or given a password, or 7 days passed since the comparison last changed. It's kept in one browser |
| The header's **Compare** shows no number | Nothing is marked yet, its **Badge** is off, or its **Icon** was cleared |

See [Compare](../post-types/woocommerce/general-settings/compare.md).

### The size guide's link doesn't show

1. Turn on **Size Guide** in **Kalium** -> **Settings** -> **Shop**, and **Template Parts Extension** in **Kalium** -> **Settings** -> **Template Parts**. While **Size Guide** is off, Template Parts lists the guide's location as **Size Guide (Disabled)**.
2. Check that the guide is a published section whose **Location**, under **Placement**, is **Size Guide**.
3. Check its **Display Conditions**. A guide with none shows on every product no other guide matches. For a category's products, use **Current Product** -> **Has** -> **Category**. **WooCommerce** -> **Product Category Archive** is the page that lists the category.
4. Check that the Product Page layout holds the **Size Guide** element, or a **Size Guide** tab in **Product Details**.
5. If **Attribute** is set in **WooCommerce** -> **General Settings** -> **Size Guide**, look for the link beside that attribute's options. A product whose variations don't use the attribute keeps the link where the **Size Guide** element is.

The link shows on the product's own page only, not on cards. When a product shows the wrong guide, several match it and the lowest **Priority** wins: give the guide you want the lowest number. See [Size Guide](../post-types/woocommerce/general-settings/size-guide.md).

### The Buy Now button doesn't show

1. Turn on **Buy Now** in **Kalium** -> **Settings** -> **Shop**. It's off by default.
2. On the product page, open the **Add to Cart** element and turn on **Buy Now Button**. Its **Show When** has to match the product.
3. Check the product. An external product and a product without a price have no button, and **Catalog Mode** hides it.
4. On product cards, add the **Buy Now** element. No template holds it, and it leaves out products with options to pick and products out of stock.

When a click on **Buy Now** stays on the product page, WooCommerce refused the product, for example because there isn't enough stock. Its message on the page says why, and the cart is as it was. See [Buy Now](../post-types/woocommerce/general-settings/buy-now.md).

### The cart looks empty at the checkout after Buy Now

With **Checks Out** on **Only That Product**, Buy Now sets the cart aside while the shopper pays for the one product. The cart comes back after the order, or when they leave the checkout. Going **Back** to the checkout opens the one product again, and sets the cart aside again.

To check out everything together, set **Checks Out** to **The Whole Cart**. See [Buy Now](../post-types/woocommerce/general-settings/buy-now.md).

### The checkout says "Your cart has changed. Please review your order."

The checkout was open in one tab while its product was paid for, replaced by another **Buy Now** or added to the whole cart in another tab. No order is placed, and the checkout shows what's in the cart now. The shopper can check it and place the order again.

### The checkout's login link, fields or order review don't show

* The login link and form show only to logged-out visitors, and only while **Enable log-in during checkout** is on in **WooCommerce** -> **Settings** -> **Accounts & Privacy**.
* **Billing Details**, **Shipping Details** and **Order Review** show only inside the **Checkout Form** element. Move them into it.
* **Type** is missing from the Checkout Steps options: **Step Numbers** is off, which hides it.

See [Checkout](../post-types/woocommerce/checkout.md).

### Customers can't register on My Account

Go to **WooCommerce** -> **Settings** -> **Accounts & Privacy** and, under **Account creation**, tick **On "My account" page**.

The image beside the login form is missing on phones because the **Image** template shows it on desktops alone. Change the column's **Visible On**. See [My Account](../post-types/woocommerce/my-account.md).

### Cart Totals doesn't stay in view while the cart scrolls

**Cart Totals** has no sticky switch of its own. Its **Position**, on the **Advanced** tab, has to be **Sticky** on each device you want, and the box sticks only inside a column taller than itself. The steps are on [Cart](../post-types/woocommerce/cart.md#cart-totals).

### The free shipping bar never appears

All three have to be true:

1. WooCommerce has a free shipping method with a minimum order amount.
2. **Free Shipping Bar** is on in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.
3. The page shows a bar. The mini cart drawer shows one by itself, and a store page needs a **Free Shipping Bar** element in its layout. Of the shipped templates, only the Cart Page's **Standard** holds one.

The bar hides when the customer's address is in a zone without free shipping. See [Free Shipping Bar](../post-types/woocommerce/general-settings/free-shipping-bar.md).

### The store notice doesn't show

1. Check that **Enable store notice** is ticked. See [Store Notice](../post-types/woocommerce/general-settings/store-notice.md).
2. Open the site in a private browser window. A notice you dismissed stays hidden in that browser.

The notice doesn't show on the Maintenance Mode page.

### A product on sale shows Out of stock, not Sale!

A product shows one badge, the first that applies of out of stock, backorder, sale and featured. To drop a badge from that order, uncheck it in **General Settings** -> **Product Badge** -> **Enabled Badges**. See [Product Badges](../post-types/woocommerce/general-settings/product-badges.md).

### Products don't show in search results

**Products** is ticked under **Exclude Post Types** in **Appearance** -> **Customize** -> **Search Page**, or the search came from WooCommerce's product search, which lists its results on the Product Catalog. See [Search Page](../post-types/search-page.md).

### My child theme's WooCommerce templates stopped working

A layout prints in place of the templates it lays out, a child theme's copies included. **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** lists them under **Child theme templates not used**. See [Child Theme Problems](child-theme-problems.md).

### The Customizer has no WooCommerce panel

WooCommerce isn't active. **Appearance** -> **Customize** lists **WooCommerce** only while the plugin is.
