---
description: Set up WooCommerce with Kalium, and find where each part of the store is customized.
cover: ../../.gitbook/assets/kalium-woocommerce.jpg
coverY: -9.286821705426357
layout:
  width: default
  cover:
    visible: true
    size: full
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# WooCommerce

Kalium's store runs on WooCommerce, the eCommerce plugin for WordPress. This page covers installing WooCommerce, creating and assigning the Shop page, adding products, and where Kalium customizes each part of the store.

### Installing WooCommerce

WooCommerce is a free plugin from the WordPress plugin directory.

1. Go to **Plugins** -> **Add New Plugin** in your WordPress dashboard.
2. Search for "WooCommerce".
3. Click **Install Now** on the WooCommerce card.
4. Click **Activate**.

{% hint style="warning" %}
Screenshot needed: Plugins -> Add New Plugin with "WooCommerce" searched and its Install Now button.
{% endhint %}

### Creating the Shop Page

After you activate WooCommerce, it offers its setup guide. The guide creates the store's pages (Shop, Cart, Checkout and My Account) and sets the currency, payments and shipping. Follow it to set everything up at once.

If you skipped the guide, create and assign the Shop page yourself.

{% stepper %}
{% step %}
### Create the Shop page

1. Go to **Pages** -> **Add New Page**.
2. Name the page "Shop", or another name you prefer.
3. Click **Publish**.

<figure><img src="../../.gitbook/assets/woocommerce-create.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Assign the Shop page

1. Go to **WooCommerce** -> **Settings**.
2. Click the **Products** tab.
3. In **Shop page**, choose the page you created.
4. Click **Save changes**.

<figure><img src="../../.gitbook/assets/woocommerce-assign.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

WooCommerce now shows your products on that page. The Cart, Checkout and My Account pages are assigned the same way, in **WooCommerce** -> **Settings** -> **Advanced**.

### Adding Products

1. Go to **Products** -> **Add New Product**.
2. Enter the product's details:
   * **Product name**: a clear, descriptive name.
   * **Product description**: the full description, in the main content area.
   * **Product data**: below the content area. Set the product type (simple, grouped, external/affiliate or variable), the price, the inventory, the shipping details and more.
   * **Product short description**: a brief description shown beside the product images on the product page.
   * **Product categories** and **Product tags**: help customers find the product.
   * **Product image** and **Product gallery**: the main image and any extra images. The gallery can have [videos](general-settings/product-videos.md) too.
3. Click **Publish**.

For each product type, see WooCommerce's own documentation:

* [Adding a simple product](https://woocommerce.com/document/managing-products/add-product/#adding-a-simple-product)
* [Adding a Grouped product](https://woocommerce.com/document/managing-products/add-product/#adding-a-grouped-product)
* [Adding an external/affiliate product](https://woocommerce.com/document/managing-products/add-product/#adding-an-external-affiliate-product)
* [Adding a variable product](https://woocommerce.com/document/variable-product/)

### Customizing WooCommerce

WooCommerce's own settings, in **WooCommerce** -> **Settings**, run the store: payments, shipping, taxes and emails. How the store looks is set in **Appearance** -> **Customize** -> **WooCommerce**, which lists:

* [**General Settings**](general-settings/README.md): store-wide options, the [Mini Cart](general-settings/mini-cart.md), [Product Badge](general-settings/product-badges.md), [Free Shipping Bar](general-settings/free-shipping-bar.md), [Swatches](general-settings/swatches.md), [Quantity](general-settings/README.md#quantity), [Wishlist](general-settings/wishlist.md), [Compare](general-settings/compare.md), [Size Guide](general-settings/size-guide.md) and [Checkout Steps](general-settings/checkout-steps.md). It also opens WooCommerce's [Product Images](product-images.md), **Checkout** and [Store Notice](store-notice.md).
* [**Product Catalog**](product-catalog/README.md): the shop page, product search and product archives, laid out in **Catalog Layout**, with the [product cards](product-catalog/product-card.md), the [Category Card](product-catalog/category-card.md) and the [Product Filters](product-catalog/product-filters.md).
* [**Product Page**](product-page.md): each product's page, laid out in **Product Page Layout**.
* [**Cart**](cart.md): the **Cart Page**, and the **Empty Cart Page** shown while the cart is empty.
* [**Checkout Page**](checkout.md): the checkout form and the order review.
* [**My Account**](my-account.md): the **Login/Register Page**, the **Account Page** and the **Thank You Page**, the order confirmation shown after checkout.

<figure><img src="../../.gitbook/assets/woocommerce-customizer-sections.png" alt="The Customizer's WooCommerce panel listing General Settings, Product Catalog, Product Page, Cart, Checkout Page and My Account"><figcaption><p>Appearance -> Customize -> WooCommerce</p></figcaption></figure>

Every page in this list except General Settings is a layout you build in the builder, from rows, columns and elements. Each one can have views, so a product category, for example, can have a catalog layout of its own. See [How the Builder Works](../../builder/README.md) and [Views](../../builder/views.md).

The Cart Page, Empty Cart Page, Checkout Page, Login/Register Page, Account Page and Thank You Page each have a **Layout Builder** switch, on by default. Turn it off and WooCommerce prints that page its own way.

The [Buy Now](general-settings/buy-now.md) button is turned on in **Kalium** -> **Settings** -> **Shop**, and styled in the **Product Page** layout. [Product Videos](general-settings/product-videos.md) are turned on there too, and added to each product in its editor.

What other plugins add to the store's pages is covered in [Plugins on Store Pages](plugins-on-store-pages.md).

### Helpful Resources

* [**WooCommerce**](https://woocommerce.com/): news and updates from WooCommerce.
* [**WooCommerce Documentation**](https://docs.woocommerce.com/): guides and videos to get started.
* [**WooCommerce Guided Tour Videos**](https://woocommerce.com/guided-tour-videos/): how-to videos on WooCommerce's features.
* [**WooCommerce Community Forums**](https://wordpress.org/support/plugin/woocommerce/): ask questions and get help from the community.
* [**WooCommerce Built-In Shortcodes**](https://docs.woocommerce.com/document/woocommerce-shortcodes/): the shortcodes WooCommerce offers.
