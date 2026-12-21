---
description: >-
  Broken child themes, settings that vanished, blank pages, and template copies
  that Kalium 5 no longer loads.
---

# Child Theme Problems

This page covers a child theme that shows as broken, settings that vanished when you switched to it, blank pages, and template files in the child theme that Kalium no longer loads.

{% hint style="info" %}
**You may not need a child theme at all.** If all you want is custom PHP, CSS or JavaScript, add a **Snippet** instead. It survives updates on its own and can be switched off without FTP.

A child theme is for overriding **template files**, and most of what Kalium prints is now laid out in the builder instead. Check [Template copies are ignored](#template-copies-are-ignored) before you copy one.
{% endhint %}

{% content-ref url="../other/custom-code.md" %}
[custom-code.md](../other/custom-code.md)
{% endcontent-ref %}

***

### The child theme shows as broken or unstyled

Usually a mismatch between the child theme and the parent theme's folder name.

**Check first:**

1. By FTP, confirm the parent folder is exactly `wp-content/themes/kalium`, not `kalium-5`, `kalium-2` or `kalium (1)`.
2. Open the child theme's `style.css` and confirm its `Template:` line reads exactly `kalium`.

**The fix:** rename the parent folder to `kalium`, and make sure the `Template:` line matches it. Then reactivate the child theme.

The folder name matters beyond the child theme: **Version Control** stays disabled until the parent folder is named `kalium`. See [Version Control](../getting-started/theme-settings/version-control.md).

{% hint style="warning" %}
Uploading a theme twice often produces a folder like `kalium-2`. If you've reinstalled recently, this is the first thing to check.
{% endhint %}

***

### My theme settings vanished when I activated the child theme

{% hint style="success" %}
**Your settings aren't lost.** Customizer settings are stored **per theme**, so switching from parent to child starts with an empty set. The old settings still belong to the parent.
{% endhint %}

**To bring them across:**

1. Activate the child theme.
2. Go to **Appearance** -> **Customize** -> **Manage Options**.
3. Under **Transfer Options**, click **Copy from Parent Theme**.
4. Confirm the prompt. The Customizer reloads with the parent's settings.

Your headers, footers, views and layouts come across too, and so does your Additional CSS. Everything in **Kalium** -> **Settings**, your fonts, template parts and the Kalium sidebar's settings on each post belong to the site, not the theme, so they don't change when you switch.

{% content-ref url="manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](manage-options-in-customizer.md)
{% endcontent-ref %}

***

### Kalium offers the database upgrade again after switching themes

If you switch to the parent or the child theme and its settings are still Kalium 4's, Kalium offers the upgrade to convert them. A theme first customized in Kalium 5 is never offered it.

Run it if you plan to use that theme's settings. If you're about to copy settings across with **Transfer Options** instead, copy them from the theme that's already converted.

{% content-ref url="after-an-update.md" %}
[after-an-update.md](after-an-update.md)
{% endcontent-ref %}

***

### Template copies are ignored

You copied a template into the child theme, and the page doesn't change. Kalium 5 lays out most pages in the builder, and a layout prints in place of the templates it replaced.

**Copies that no longer load:**

* **Kalium 4's header and footer templates:** `templates/header/`, `templates/footer.php`, `templates/mobile-menu.php`, `templates/global/breadcrumb.php` and `templates/global/logo.php`. The header and footer are built in **Appearance** -> **Customize**.
* **The blog's templates:** `templates/blog/`, and `archive.php`, `home.php`, `taxonomy.php`, `single.php`, `singular.php` and `index.php` in the child theme's root. The blog, custom post types and pages print their layouts in their place.
* **The search templates:** `templates/search/`.
* **WooCommerce's shop and product wrappers:** `woocommerce.php`, `archive-product.php`, `taxonomy-product-*.php`, `single-product.php` and `header-shop.php` and `footer-shop.php`, and `woocommerce/archive-product.php`, `woocommerce/single-product.php` and `woocommerce/content-single-product.php`.
* **WooCommerce's store pages**, while that page's **Layout Builder** is on: `woocommerce/cart/cart.php`, `woocommerce/cart/cart-empty.php`, `woocommerce/checkout/form-checkout.php`, `woocommerce/checkout/thankyou.php` and `woocommerce/myaccount/my-account.php`, and a page template the Cart, Checkout or My Account page uses.

**Tools** -> **Site Health** -> **Info** lists the WooCommerce copies under **Kalium Theme**, as **Child theme templates not used**, and the **System Status** card on **Kalium** -> **Home** warns about them.

**Copies that still load:**

* **Kalium's own templates that 5.0 still has**, copied to the same path under the child theme's `templates/` folder, for example `templates/global/pagination.php` or the portfolio's templates.
* **WooCommerce templates that no layout replaces**, such as emails and `woocommerce/myaccount/form-login.php`.
* **A store page's template with its Layout Builder off.** Off, the page shows WooCommerce's own template, the child theme's copy included.
* **WordPress templates more specific than the generic ones**, such as `page.php`, `single-{post-type}.php`, `archive-{post-type}.php` or `taxonomy-{taxonomy}.php`. These win over the layout, so a child theme's `page.php` replaces the page layout on every page.

**The fix:** rebuild what the copy changed in the layout, with the builder's elements. For a store page, you can also turn its **Layout Builder** off to use your copy.

{% content-ref url="../post-types/woocommerce/plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](../post-types/woocommerce/plugins-on-store-pages.md)
{% endcontent-ref %}

***

### A page is blank only on the child theme

Usually an error in the child theme's `functions.php`, or a template file copied from an older version of Kalium.

**Check first:** remove any template file you've copied into the child theme, one at a time. **A parent template that changed between versions breaks when an old copy shadows it**. This is the most common cause, and it appears after an update rather than when you first set the child theme up.

**Then:**

1. Rename the child theme's `functions.php` temporarily to confirm whether it's the cause.
2. Activate the parent theme and clear caches to check the page works there.
3. Reintroduce your customizations one piece at a time.

A child theme function named after one of Kalium's template functions replaces it, since those functions are pluggable. Kalium 5 removed or renamed many 4.x functions, so an override written for 4.x can stop applying without any error.

***

### Keeping a child theme healthy

**Copy as few template files as possible.** Every file you copy is one you'll need to re-check after a Kalium update, because the original may have changed.

**Prefer the builder and Snippets.** Layouts change most pages without a template, and PHP, CSS and JavaScript don't need a child theme: a snippet is checked before it publishes and disabled automatically if it fails.

**Check after each update.** If you've copied template files, look at **Tools** -> **Site Health** -> **Info** and the affected pages after updating Kalium.

{% content-ref url="../getting-started/installation/child-theme.md" %}
[child-theme.md](../getting-started/installation/child-theme.md)
{% endcontent-ref %}
