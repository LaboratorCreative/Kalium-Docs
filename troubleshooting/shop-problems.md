---
description: >-
  Add to cart, the mini cart, store layouts and their Layout Builder switches,
  plugin output, columns, filters, product galleries, swatches, the wishlist, compare,
  size guides, Buy Now and sticky boxes.
---

# Shop Problems

This page covers problems on the store's pages: add to cart, the mini cart, the layouts that print the shop, product, cart, checkout and account pages, plugin output that went missing, columns, the shop's filters, the product gallery and its videos, swatches, the wishlist, compare, size guides, the Buy Now button, and boxes that should stay in view.

Every store page except **General Settings** is a builder layout in **Appearance** -> **Customize** -> **WooCommerce**. Most problems below come down to what a layout holds, or to an element's setting. How layouts work is covered in [How the Builder Works](../builder/README.md).

{% hint style="info" %}
**Payments, shipping, tax and stock are WooCommerce's own settings**, under **WooCommerce** -> **Settings**. Kalium controls how the store looks, not how it processes orders. If something about an order isn't working, check WooCommerce first.
{% endhint %}

***

### Add to Cart is missing or does nothing

**Check first, in order:**

1. **Is Catalog Mode on?** **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Catalog Options** -> **Catalog Mode** turns the store into a catalog with no buying. It removes every add to cart button and form, and sends the cart and checkout pages to the shop page. If it's on, this is the setting working as intended.
2. **Does the layout hold the element?** On a product page, the **Add to Cart** element prints WooCommerce's form. On the shop, each product card needs its own **Add to Cart** element. If you removed or hid one, show it again. See [Product Page](../post-types/woocommerce/product-page.md) and [Product Card](../post-types/woocommerce/product-catalog/product-card.md).
3. **Is there a JavaScript error?** Check your browser console. It's usually script combining or delaying in an optimization plugin.

{% content-ref url="../post-types/woocommerce/product-catalog/README.md" %}
[README.md](../post-types/woocommerce/product-catalog/README.md)
{% endcontent-ref %}

***

### Add to Cart is disabled for logged-out visitors only

This isn't a Kalium setting. Check WooCommerce, and any membership or wholesale plugin, for a "must be logged in to purchase" option.

***

### The mini cart doesn't open, or opens the wrong way

The header's cart icon is the **Cart** element of the header layout. Its **Click** setting decides what a click does:

* **Opens the Mini Cart** opens the mini cart.
* **Goes to the Cart Page** goes to the cart, with no mini cart at all. That's by design.

Whether the mini cart is a drawer or a popup is set once for the store, in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Mini Cart** -> **Type** (**Drawer** or **Popup**). For a popup, the **Cart** element's **Shows On** decides whether it opens on **Click** or on **Hover**.

**The mini cart doesn't open after a product is added.**\
That's **Add to Cart Behavior** in **WooCommerce** -> **General Settings** -> **Mini Cart**. Set it to **Show Mini Cart**.

{% content-ref url="../post-types/woocommerce/general-settings/mini-cart.md" %}
[mini-cart.md](../post-types/woocommerce/general-settings/mini-cart.md)
{% endcontent-ref %}

***

### The cart is missing from the header

1. **Is WooCommerce active?** The **Cart** element needs it.
2. **Does the header layout hold a Cart element?** Open the header in **Appearance** -> **Customize** -> **Header** and check each device. See [Header Layout](../general/header/header-layout/README.md).
3. **Is Hide when Empty on?** The **Cart** element then hides while the cart is empty. Add something to the cart to check.

***

### My Cart, Checkout or My Account page content doesn't show

While a page's **Layout Builder** switch is on, which it is by default, the page shows its layout in place of its own content. Text, a shortcode or a block added to the page doesn't show. A note below **Layout Builder** tells you when the page holds content of its own.

**Either** move that content into the layout, for example in a **Text** element, **or** turn the switch off:

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Open the page, for example **Checkout Page**, or **Cart** -> **Cart Page**.
3. Turn **Layout Builder** off.
4. Click **Publish**.

The Cart Page, Empty Cart Page, Checkout Page, Login/Register Page, Account Page and Thank You Page each have their own switch. The Product Catalog and the Product Page have none.

{% content-ref url="../post-types/woocommerce/cart.md" %}
[cart.md](../post-types/woocommerce/cart.md)
{% endcontent-ref %}

***

### The cart or checkout looks like WooCommerce's own, not the layout

That page's **Layout Builder** switch is off, so WooCommerce prints the page its own way, and the layout, its views and the builder are hidden.

On a site updated from Kalium 4, the updater turns a page's switch off where that page didn't hold WooCommerce's classic shortcode: a Cart or Checkout page that held WooCommerce's block or no cart or checkout at all, and a My Account page without the account shortcode. Turn the switch on to use the layout.

{% content-ref url="../post-types/woocommerce/checkout.md" %}
[checkout.md](../post-types/woocommerce/checkout.md)
{% endcontent-ref %}

***

### A plugin's button or field is missing from a store page

Many plugins add to WooCommerce's pages through its hooks. In a layout, that output stands beside the element it sat next to, and moves with it. It goes missing when:

* **You removed or hid that element.** Show it again, or add a **WooCommerce Hook** element for the plugin's hook where the output belongs.
* **The plugin prints where no element stands**, such as before or after the main content, or in WooCommerce's sidebar. Add a **WooCommerce Hook** for that hook.
* **The plugin uses a page template or child theme template** that the layout prints in place of.
* **The plugin adds only to WooCommerce's Cart or Checkout block.** The layouts run WooCommerce's classic cart and checkout. Turn that page's **Layout Builder** off and keep the block on the page.

Plugins on Store Pages covers each case and the fixes in order:

{% content-ref url="../post-types/woocommerce/plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](../post-types/woocommerce/plugins-on-store-pages.md)
{% endcontent-ref %}

***

### A section I placed on a store page doesn't show

A Section template part placed at a WooCommerce location that a layout prints, such as **Cart Before** or **Product Summary**, doesn't show while the layout is in use. Place it with the **Section** element inside the layout instead.

{% content-ref url="../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### The Columns Switcher doesn't show

The **Columns Switcher** is an element of the **Product Catalog** layout, in the toolbar row of both templates.

* **It shows on desktop only.** Tablets and phones use the **Products Loop**'s **Columns** for that device.
* **It shows nothing on a page that lists no products**, such as an empty category.
* **Views** sets the choices it offers. With one choice ticked, there's nothing to switch.

***

### The shop shows the wrong number of columns

**Columns** is a setting of the **Products Loop** element in the **Product Catalog** layout, and it's **per device**: 3 on desktop, 2 on tablet and 1 on mobile by default. Click the device icon beside it and set each value. The desktop count doesn't carry down.

**I changed Columns and the shop still shows the old count.**\
A pick in the **Columns Switcher** overrides **View** and the desktop **Columns**, and it's remembered for that visitor's next visit, yours included. Click the count you want in the switcher, or test in a private browser window.

{% content-ref url="../other/responsive-settings.md" %}
[responsive-settings.md](../other/responsive-settings.md)
{% endcontent-ref %}

***

### The shop's sidebar is hidden

The **Filters Toggle** shows and hides the layout's **Filters**, or its **Widget Area** where it has no Filters.

* **Default State** sets whether the sidebar starts shown or hidden. A visitor's own toggle is remembered.
* On tablets and phones the sidebar always opens as a drawer from the toggle.
* A **Widget Area** without widgets takes no room, and the toggle hides with it. Add widgets to **Shop Archive** under **Appearance** -> **Widgets**.

***

### The shop's filters don't show, or show no numbers

Kalium's filters are the **Filters** element of the **Product Catalog** layout.

1. **Is a single filter missing?** A filter shows only where it has something to offer. None of the page's products may have that attribute, brand or rating, or they all cost the same.
2. **Are the numbers missing?** On a link to a filtered page they come once you move over the filters. **Product Count** also has to be on in that filter.
3. **Does each pick load the page?** One of WooCommerce's filter widgets or blocks is in the layout too. Use one or the other.
4. **Is the shop slow because of bots?** They can request thousands of filter combinations. See [Bots](../post-types/woocommerce/product-catalog/product-filters.md#bots) for the `robots.txt` lines and the firewall rule.

{% content-ref url="../post-types/woocommerce/product-catalog/product-filters.md" %}
[product-filters.md](../post-types/woocommerce/product-catalog/product-filters.md)
{% endcontent-ref %}

***

### The product gallery looks wrong

**Check first:** the **Type** of the **Product Gallery** element, in **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**. Each type shows a different set of options:

* **Simple** is a slider without thumbnails.
* The grids turn into a slider on phones while **Carousel on Mobile** is on, which it is by default.
* Zoom is **Mouse/Touch Behavior**: **Zoom**, **Lightbox** or **None**.

The sizes the gallery loads come from WooCommerce's **Product Images**, not the element. See [Image Problems](image-problems.md).

{% hint style="info" %}
**If a product uses Elementor's full width page template**, Kalium hands the gallery over to WooCommerce's own, because Elementor's product widget expects that markup. This is intended.
{% endhint %}

{% content-ref url="../post-types/woocommerce/product-page.md" %}
[product-page.md](../post-types/woocommerce/product-page.md)
{% endcontent-ref %}

***

### A product's video doesn't show

**Check first, in order:**

1. **Is Product Videos on?** **Kalium** -> **Settings** -> **Shop** -> **Product Videos**. It's off by default.
2. **Was the product updated?** A video is saved with the product, once you click **Update**.
3. **Does Max Items leave it out?** It's an option of the **Product Gallery** element, and counts images and videos together.
4. **Is it still there to play?** A file has to be in the Media Library. A YouTube or Vimeo video has to be public and allow embedding.
5. **Is the product page built with Elementor?** It then shows WooCommerce's gallery, without these videos.

{% content-ref url="../post-types/woocommerce/general-settings/product-videos.md" %}
[product-videos.md](../post-types/woocommerce/general-settings/product-videos.md)
{% endcontent-ref %}

***

### Products show dropdowns, not swatches

**Check first, in order:**

1. **Is Swatches on?** **Kalium** -> **Settings** -> **Shop** -> **Swatches**. A site updated from Kalium 4 starts with it off.
2. **Is Text Attributes set to Dropdown?** **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Swatches**. It applies to Text attributes only.
3. **Is a swatches plugin active?** Kalium doesn't check for one, so turn **Swatches** off to use it.

A color shows as a button with its name when the value has no color or image, or when its attribute's **Type** isn't **Color / image**, which needs WooCommerce 10.9 or later. On the shop, a card shows swatches only if its template holds a **Swatches** element, as eight of the Grid templates do.

{% content-ref url="../post-types/woocommerce/general-settings/swatches.md" %}
[swatches.md](../post-types/woocommerce/general-settings/swatches.md)
{% endcontent-ref %}

***

### The wishlist button or the wishlist doesn't show

**Check first, in order:**

1. **Is Wishlist on?** **Kalium** -> **Settings** -> **Shop** -> **Wishlist**. It's off by default.
2. **Is Available To set to Logged-in Users?** Guests then see no wishlist buttons, and are asked to log in where the list would be.
3. **Does the layout hold a Wishlist element?** Eight product card templates and all four Product Page templates hold one. Add it to any other card or layout.
4. **Is Catalog Mode on?** It hides the wishlist button.
5. **Is a Wishlist Page picked?** The list shows on the page picked in **Kalium** -> **Settings** -> **Shop** -> **Wishlist Page**, and the header's **Wishlist** element is grayed out until one is.

{% content-ref url="../post-types/woocommerce/general-settings/wishlist.md" %}
[wishlist.md](../post-types/woocommerce/general-settings/wishlist.md)
{% endcontent-ref %}

***

### The Compare button or the comparison doesn't show

**Check first, in order:**

1. **Is Compare on?** **Kalium** -> **Settings** -> **Shop** -> **Compare**. It's off by default.
2. **Does the layout hold a Compare element?** Eight product card templates and all four Product Page templates hold one. A card you saved in Kalium 4 doesn't. Add it to any other card or layout.
3. **Does the comparison open in the dialog instead of your page?** Set **Open In** to **Page** in **Kalium** -> **Settings** -> **Shop**, and pick a published page in **Compare Page**.
4. **Is an attribute missing?** An attribute shows only when every compared product has it, with **Visible on the product page** checked.
5. **Is the bar missing?** It stays away from the cart, the checkout, the account and a page that shows the comparison.

{% content-ref url="../post-types/woocommerce/general-settings/compare.md" %}
[compare.md](../post-types/woocommerce/general-settings/compare.md)
{% endcontent-ref %}

***

### The size guide's link doesn't show

**Check first, in order:**

1. **Is Size Guide on?** **Kalium** -> **Settings** -> **Shop** -> **Size Guide**. It's off by default. While it's off, **Template Parts** lists the guide's location as **Size Guide (Disabled)**.
2. **Is the guide published, and placed at Size Guide?** A guide is a section in **Kalium** -> **Template Parts**. Its **Location**, under **Placement**, has to be **Size Guide**.
3. **Does a condition match the product?** A guide without conditions shows on every product no other guide matches. For a category's products, the condition is **Current Post** -> **Has** -> **Term** -> **Product categories**. **WooCommerce** -> **Product Category Archive** matches the page that lists the category, not its products.
4. **Does the layout hold the Size Guide element?** All four Product Page templates do, between **Product Price** and **Add to Cart**. A **Size Guide** tab in **Product Details** opens the guide too.
5. **Is an Attribute picked?** With one set in **WooCommerce** -> **General Settings** -> **Size Guide**, look for the link beside that attribute's options.
6. **Is it the product's own page?** Product cards don't show the link, and neither does a product shown inside another page.
7. **Is Template Parts Extension on?** **Kalium** -> **Settings** -> **Template Parts**. It's on by default.

**A product shows the wrong guide.**\
Several guides match it, and the one with the lowest **Priority**, under **Placement**, shows. Remove the conditions of the guide for the rest, or give the guide you want a lower number than the others.

{% content-ref url="../post-types/woocommerce/general-settings/size-guide.md" %}
[size-guide.md](../post-types/woocommerce/general-settings/size-guide.md)
{% endcontent-ref %}

***

### The Buy Now button doesn't show

**Check first, in order:**

1. **Is Buy Now on?** **Kalium** -> **Settings** -> **Shop** -> **Buy Now**. It's off by default.
2. **Is it on in the layout?** On the product page, the button is part of the **Add to Cart** element. Its **Buy Now Button** has to be on, and its **Show When** has to match the product.
3. **Can the product be bought?** An external product and a product without a price have no button.
4. **Is Catalog Mode on?** It hides the button, along with **Add to Cart**.
5. **Is it missing on product cards?** No template holds the **Buy Now** element, so add it to your card. It leaves out products with options to pick and products out of stock.

**The shopper's cart looks empty, or lost its items, at the checkout.**\
With **Checks Out** set to **Only That Product**, Buy Now sets the cart aside while the shopper pays for the one product. It comes back after the order, or when they leave the checkout. To check out everything together, set **Checks Out** to **The Whole Cart**.

{% content-ref url="../post-types/woocommerce/general-settings/buy-now.md" %}
[buy-now.md](../post-types/woocommerce/general-settings/buy-now.md)
{% endcontent-ref %}

***

### Cart Totals doesn't stay in view while the cart scrolls

**Cart Totals** has no **Sticky** switch of its own. Give the element a **Sticky** position:

1. Open **Appearance** -> **Customize** -> **WooCommerce** -> **Cart** -> **Cart Page**.
2. Click **Cart Totals** to open its settings.
3. Open the **Advanced** tab, then the **Layout** section.
4. Beside **Position**, click the **Desktop** icon.
5. Set **Position** to **Sticky**.
6. Click **Publish**.

**It sticks, but not the way you expect:**

* **It doesn't move at all.** A sticky element moves only inside its column, so the column must be taller than the box, as it is beside the **Cart Table** in the **Standard** template.
* **It sticks on tablets and phones too.** Sticky carries down to smaller devices. Click the tablet icon and set **Position** to **Default**.
* **It sits under the header, or too far below it.** Set the top of **Position Offset**.

The product page's summary column is sticky the same way in all four Product Page templates. Its **Position Offset** sets the gap below the header.

{% content-ref url="../builder/element-settings.md" %}
[element-settings.md](../builder/element-settings.md)
{% endcontent-ref %}

***

### Pagination loses my filters, or shows pages that don't exist

With Kalium's [Product Filters](../post-types/woocommerce/product-catalog/product-filters.md) and WooCommerce's filter widgets, the next pages keep the filters. With a **filter plugin**, it depends on the plugin generating proper page addresses. Check that plugin's own settings, and update both the plugin and Kalium.

The pagination itself is a part of the **Products Loop**, with the blog's options. See [Product Catalog](../post-types/woocommerce/product-catalog/README.md#pagination).

***

### The free shipping bar never appears

All of these must be true:

1. A **free shipping method** is set up in WooCommerce, with a **minimum order amount**.
2. **Free Shipping Bar** is on in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.
3. The page shows a bar: the mini cart drawer shows one by itself, and a store page needs a **Free Shipping Bar** element in its layout. Of the shipped templates, only the Cart Page's **Standard** holds one.

If a customer's shipping address falls in a zone with no free shipping, the bar disappears. That's intended.

{% content-ref url="../post-types/woocommerce/general-settings/free-shipping-bar.md" %}
[free-shipping-bar.md](../post-types/woocommerce/general-settings/free-shipping-bar.md)
{% endcontent-ref %}

***

### My child theme's WooCommerce templates stopped working

A layout prints in place of the templates it lays out, a child theme's copies included. **Tools** -> **Site Health** -> **Info** lists such files under **Kalium Theme**, as **Child theme templates not used**.

{% content-ref url="child-theme-problems.md" %}
[child-theme-problems.md](child-theme-problems.md)
{% endcontent-ref %}

***

### The WooCommerce options are missing from the Customizer

WooCommerce isn't active. **Appearance** -> **Customize** lists **WooCommerce** only while the plugin is active.
