---
description: Fix a child theme that looks broken, settings that vanished when you activated it, a blank page, and template copies Kalium no longer loads.
---

# Child Theme Problems

A child theme is for overriding template files, and Kalium 5 lays out most pages in the builder, so fewer copies load than before. For custom PHP, CSS or JavaScript you don't need a child theme: see [Adding Custom Code](../other/custom-code.md).

### The child theme shows as broken or unstyled

The child theme's `Template:` line doesn't match the parent theme's folder name. Uploading Kalium twice often leaves a folder such as `kalium-2`.

1. By FTP, check that the parent folder is `wp-content/themes/kalium`.
2. If it isn't, rename it to `kalium`.
3. Open the child theme's `style.css` and check that the `Template:` line reads `kalium`.
4. Activate the child theme again.

The same folder name keeps Version Control available. See [Version Control](../getting-started/theme-settings/version-control.md).

### My settings vanished when I activated the child theme

Customizer settings are stored per theme, so the child theme starts with an empty set. The parent's settings are still there.

1. Activate the child theme.
2. Go to **Appearance** -> **Customize** -> **Manage Options**.
3. Under **Transfer Options**, click **Copy from Parent Theme**.
4. Confirm the prompt. The Customizer reloads with the parent's settings.

Headers, footers, views, layouts and Additional CSS come across too. **Kalium** -> **Settings**, your fonts, template parts and each post's Kalium sidebar settings belong to the site and don't change with the theme. See [Manage Options](../getting-started/manage-options.md).

### Kalium offers the database upgrade again after I switched themes

The theme you switched to still holds Kalium 4 settings, and the upgrade converts each theme's settings separately.

Run it if you plan to use that theme's settings. If you'd rather copy them from the theme that's already converted, use **Transfer Options** instead. See [Problems After Updating](after-an-update.md).

### A template I copied is ignored

A layout prints in place of the templates it replaced, so a copy of one of those changes nothing.

Copies that no longer load:

* Kalium 4's header and footer templates: `templates/header/`, `templates/footer.php`, `templates/mobile-menu.php`, `templates/global/breadcrumb.php` and `templates/global/logo.php`.
* The blog's templates: `templates/blog/`, and `archive.php`, `home.php`, `taxonomy.php`, `single.php`, `singular.php` and `index.php` in the child theme's root.
* The search templates: `templates/search/`.
* WooCommerce's shop and product wrappers: `woocommerce.php`, `header-shop.php`, `footer-shop.php`, `archive-product.php`, `taxonomy-product_*.php`, `taxonomy-pa_*.php`, `single-product.php` and `single-product-*.php` in the root, and `woocommerce/archive-product.php`, `woocommerce/taxonomy-*.php`, `woocommerce/single-product.php` and `woocommerce/content-single-product.php`.
* A store page's templates while its **Layout Builder** is on: `woocommerce/cart/cart.php`, `woocommerce/cart/cart-empty.php`, `woocommerce/checkout/form-checkout.php`, `woocommerce/checkout/thankyou.php` and `woocommerce/myaccount/my-account.php`, and the page template the Cart, Checkout or My Account page uses, `page.php` included.

Copies that still load:

* Kalium's own templates that Kalium 5 still has, at the same path under the child theme's `templates/` folder, such as `templates/global/pagination.php` or the portfolio's templates.
* WooCommerce templates no layout replaces, such as the emails and `woocommerce/myaccount/form-login.php`.
* A store page's templates while its **Layout Builder** is off.
* WordPress templates more specific than the generic ones, such as `page.php`, `single-{post-type}.php`, `archive-{post-type}.php` and `taxonomy-{taxonomy}.php`. These win over the layout, so a child theme's `page.php` replaces the Pages layout, except on a store page whose **Layout Builder** is on.

To fix it:

1. Go to **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** and read **Child theme templates not used**. It lists the WooCommerce copies the layouts replace, and the **System Status** card flags them as **Child theme templates are not used**. Header, footer, blog and search copies aren't listed.
2. Rebuild what the copy changed in the layout, with the builder's elements.
3. For a store page, you can turn its **Layout Builder** off to use your copy instead.

See [WooCommerce](../post-types/woocommerce/README.md).

### A page is blank only with the child theme active

An error in the child theme's `functions.php`, or a template copied from an older Kalium that no longer matches the parent's.

1. Remove the template files you copied, one at a time, and reload after each.
2. Rename the child theme's `functions.php` to check whether it's the cause.
3. Activate the parent theme and clear your caches to confirm the page works there.
4. Put your changes back one piece at a time.

A function in the child theme named after one of Kalium's template functions replaces it. Kalium 5 removed or renamed many of the 4.x ones, so an override written for 4.x can stop applying without an error. See [Child Theme](../getting-started/installation/child-theme.md).
