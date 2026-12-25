---
description: Set up WooCommerce with Kalium, find where each part of the store is designed, and learn how the store's pages are laid out.
cover: ../../.gitbook/assets/kalium-woocommerce.jpg
coverY: -9.286821705426357
---

# Overview

Kalium's store runs on WooCommerce. WooCommerce's own settings, in **WooCommerce** -> **Settings**, run the store: payments, shipping, taxes and emails. How the store looks is set in **Appearance** -> **Customize** -> **WooCommerce**.

### Install WooCommerce

1. Go to **Plugins** -> **Add New Plugin**.
2. Search for "WooCommerce".
3. Click **Install Now** on the WooCommerce card, then **Activate**.

{% hint style="warning" %}
Screenshot needed: go to Plugins -> Add New Plugin and search for "WooCommerce". Show: the WooCommerce card with its Install Now button, cropped to the search field and the first row of results. Caption: "Plugins -> Add New Plugin".
{% endhint %}

WooCommerce then offers its setup guide, which creates the Shop, Cart, Checkout and My Account pages and sets the currency, payments and shipping. If you skipped it, create and assign the Shop page yourself:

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

The Cart, Checkout and My Account pages are assigned the same way, in **WooCommerce** -> **Settings** -> **Advanced**.

Products are added in **Products** -> **Add New Product**, in WooCommerce's own editor. It has no Kalium sidebar.

### Design your store

**Appearance** -> **Customize** -> **WooCommerce** lists the store's parts. Work through them in this order:

1. [General Settings](general-settings/README.md): what applies to the whole store, such as the mini cart, product badges and swatches. Set your image sizes in [Product Images](general-settings/product-images.md) first. The same page lists the shop features turned on in **Kalium** -> **Settings** -> **Shop**, such as the wishlist and Buy Now.
2. [Product Catalog](product-catalog/README.md): the shop page and every product archive, with their [filters](product-catalog/product-filters.md), the [Product Card](product-catalog/product-card.md) and the [Category Card](product-catalog/category-card.md).
3. [Product Page](product-page.md): each product's page, with its [gallery](product-gallery.md).
4. [Cart](cart.md): the cart, and the cart while it's empty.
5. [Checkout](checkout.md): the checkout form and the order review.
6. [My Account](my-account.md): the login and register forms, the customer's account, and the order confirmation.

<figure><img src="../../.gitbook/assets/woocommerce-customizer-sections.png" alt="The Customizer's WooCommerce panel listing General Settings, Product Catalog, Product Page, Cart, Checkout Page and My Account"><figcaption><p>Appearance -> Customize -> WooCommerce</p></figcaption></figure>

If a plugin's button or field goes missing from one of these pages, see [Plugins on Store Pages](plugins-on-store-pages.md).

### How the store's pages are laid out

Every page in that list except General Settings is a layout you build in [the builder](../../builder/README.md), from rows, columns and elements. The layout places the pieces. What they do (prices, stock, coupons, payments) is still WooCommerce's.

Each section opens its layout in the dock under the preview. Click **Show Page in Preview**, the eye icon in the section's title bar, to see that page of your store, and try things: nothing reaches your site until you click **Publish**.

#### The Layout Builder switch

Six pages open with a **Layout Builder** switch, on by default: **Cart Page**, **Empty Cart Page**, **Checkout Page**, **Login/Register Page**, **Account Page** and **Thank You Page**. The Product Catalog and the Product Page have no switch.

To hand a page back to WooCommerce:

1. Go to **Appearance** -> **Customize** -> **WooCommerce** and open the page, for example **Cart** -> **Cart Page**.
2. Turn **Layout Builder** off.
3. Click **Publish**.

The page then shows its own content and WooCommerce's own template, and its layout, views and builder are hidden. Each switch works apart from the others.

{% hint style="warning" %}
Screenshot needed: open Appearance -> Customize -> WooCommerce -> Cart -> Cart Page on a site whose Cart page holds WooCommerce's Cart block. Show: the Layout Builder switch and the note below it, cropped to the top of the sidebar. Caption: "The note below Layout Builder".
{% endhint %}

While the switch is on, the layout shows in place of whatever the Cart, Checkout or My Account page itself holds. A note below the switch tells you when that page holds something:

* *This page holds a WooCommerce block. The layout prints in its place, and WooCommerce keeps treating the store as block based in its settings.*
* *This page holds content of its own. The layout prints in its place, so that content does not show.*

The cart and checkout layouts run WooCommerce's classic cart and checkout. To keep WooCommerce's Cart or Checkout block, turn that page's **Layout Builder** off.

#### Adding your own content

To add a message, your returns policy or a banner to a store page, put it in the layout:

* A **Text** or **Heading** element, for a few lines.
* A **Section** element, for content built in the editor. See [Inserting a Section](../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).
* A plugin's shortcode, in a **Text** element.

A Section template part placed at a WooCommerce location that a layout prints, such as **Cart Before** or **Product Summary**, doesn't show while the layout is in use. Use the **Section** element.

#### Views

Every layout takes views, so one product category can have its own catalog, or some products their own page. **Duplicate**, the copy icon in the section's title bar, makes the first one. See [Views](../../builder/views.md).

#### Child theme templates

A layout prints in place of the WooCommerce template for its page, a child theme's copy included: `archive-product.php`, `taxonomy-product-*.php`, `single-product.php`, `cart/cart.php`, `checkout/form-checkout.php` and `myaccount/my-account.php`. **Tools** -> **Site Health** -> **Info** lists such copies under **Kalium Theme**, as **Child theme templates not used**.

To use your copy of a cart, checkout or account template, turn that page's **Layout Builder** off. A template that a plugin loads from its own folder still loads, and a child theme's `myaccount/form-login.php` still shows inside the **Login/Register Form** element.

{% content-ref url="general-settings/README.md" %}
[README.md](general-settings/README.md)
{% endcontent-ref %}
