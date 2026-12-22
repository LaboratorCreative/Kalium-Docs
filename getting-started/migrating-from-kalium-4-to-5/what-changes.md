---
description: What the Kalium 5 upgrade converts from your Kalium 4 site, and what doesn't carry over.
---

# What Changes in Kalium 5

The database upgrade converts your Kalium 4 settings into Kalium 5's builder layouts and settings, so the site keeps its look. This page lists, by area, what you'll find in a new place and what doesn't carry over. To run the upgrade, see [Migrating from Kalium 4 to 5](README.md).

Most Kalium 4 settings stay stored after the upgrade, unread. Templates and cards the upgrade creates carry **(4.x)** in their names, so you can find them.

### Header and Footer

* **Your header becomes the Global Header**, in **Appearance** -> **Customize** -> **Header**, built from rows, columns and elements. There is no switch back to the Kalium 4 header. See [Header](../../general/header/README.md).
* **Menus, buttons, menu triggers and the language switcher carry over**, with the panels the triggers open (fullscreen, off-canvas side and off-canvas top) and the mobile menu. See [Menu Panels](../../general/header/menu-panels.md) and [Mobile Menu](../../general/header/mobile-menu.md).
* **The transparent and sticky header carry over**, with their colors, logos and Display Conditions. Check the conditions: **Day of Month**, **Month** and **Year** rules are dropped. An **Is Not** rule can become two groups joined with **OR**, which together match what it matched before. See [Transparent Header](../../general/header/transparent-header.md) and [Sticky Header](../../general/header/sticky-header.md).
* **A page's own header settings move to the Kalium sidebar's Header panel** in the block editor: Header Position is **Transparent Header** (Over the Content is On, on the pages the transparent header's conditions matched), and Sticky Header, Custom Logo and its width keep their values. A page's own sticky header colors don't carry over. TODO(verify): whether a page's own sticky logo carries over as **Sticky Logo** (conflict C1). See [Kalium Sidebar](../../other/kalium-sidebar.md).
* **A page with its own header styling gets a custom header** with that look, shown on those pages through Display Conditions and named after the page or **Page Header (4.x)**. See [Custom Headers](../../general/header/custom-headers.md).
* **Your footer becomes the Global Footer**, in **Appearance** -> **Customize** -> **Footer**, with its rows, columns, widget areas and Fixed Footer. Its colors move from **Styling** -> **Colors** -> **Footer** to the footer's Style tab. See [Footer](../../general/footer/README.md).
* **Widgets stay where they are.** The Kalium 4 panel widget areas are now named **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)**.

### Blog

* **Blog Page and Post Page are now layouts**, in **Appearance** -> **Customize** -> **Blog** -> **Archive Page** and **Single Page**, built from your Kalium 4 settings. See [Archive Page](../../post-types/blog/archive-page.md) and [Single Page](../../post-types/blog/single-page.md).
* **Your post card becomes the Blog Card (4.x) template**, and related posts use **Related Posts (4.x)**. See [Post Card](../../post-types/blog/post-card.md).
* **Blog Posts blocks, Elementor widgets and WPBakery elements keep their cards** through **Blog Posts (4.x)** templates, one for each distinct setup.
* **A post's own featured image and related posts settings become views** of the single page, shown on those posts through Display Conditions. See [Views](../../builder/views.md).
* **Excerpts outside a blog card are WordPress's 55 words again.** Max Words now applies to the card alone.
* **Posts on Default Thumbnail Size** show the image size set in the Customizer, since that choice is gone.

### Shop (WooCommerce)

* **The Product Catalog, Product Page, Cart, Checkout and My Account are builder layouts**, built from your Kalium 4 options, which are gone from the Customizer. See [WooCommerce](../../post-types/woocommerce/README.md).
* **Category Box becomes the Category Card (4.x) template.** Pick another under **Product Catalog** -> **Category Card**. See [Category Card](../../post-types/woocommerce/product-catalog/category-card.md).
* **Content you added to the Cart, Checkout or My Account page beside the WooCommerce shortcode no longer shows** while that page's **Layout Builder** is on. See [Cart](../../post-types/woocommerce/cart.md), [Checkout](../../post-types/woocommerce/checkout.md) and [My Account](../../post-types/woocommerce/my-account.md).
* **A Cart or Checkout page built with WooCommerce's blocks keeps them.** The upgrade turns **Layout Builder** off for that page, as it does for a page with no WooCommerce shortcode.
* **The Product Catalog's Gap goes into each layout's product lists.** Lists outside the layouts, such as a `[products]` shortcode's, take it from Additional CSS, in a block marked `/* Kalium 4 Shop Gap */`.
* **The Free Shipping Bar's Locations to Show is gone.** The upgrade places a **Free Shipping Bar** element in each layout where the bar showed.
* **Swatches starts off.** Kalium 5 can show a variable product's options as buttons, colors and images. An updated site keeps WooCommerce's dropdowns until you turn on **Swatches** in **Kalium** -> **Settings** -> **Shop**. See [Swatches](../../post-types/woocommerce/general-settings/swatches.md).

### Search Page

* **The search results are a layout**, in **Appearance** -> **Customize** -> **Search Page**. See [Search Page](../../post-types/search-page.md).
* **Search Results** -> **Featured Image is gone.** If you changed it, or the blog's Max Words, the results use a **Search Result Card (4.x)** that keeps your image and excerpt length.

### Typography (Font Sizes)

* **Font Sizes is gone.** Body, heading and button sizes move to **Appearance** -> **Customize** -> **Styling** -> **Typography**, sidebar widget sizes to **Sidebars**, and the header, footer, blog, shop and portfolio sizes to the elements and settings they styled. See [Typography](../../styling/typography.md).
* **Sizes with no setting left go into Additional CSS**, in a block marked `/* Kalium 4 Font Sizes */`.
* **Sizes now print after Additional CSS.** If your own CSS overrode a Font Sizes size, such as a rule on `h2`, set the size in **Styling** -> **Typography** instead.
* **Fonts are unchanged.** **Kalium** -> **Typography** still manages them. See [Fonts](../../typography/fonts/README.md).

### Colors (Theme Colors become Style Tokens)

* **Theme Colors become Style Tokens**, in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. Your eight colors keep their values, added colors become tokens named Color 9 and on, and every setting that used a theme color now uses its token. See [Style Tokens](../../styling/style-tokens/README.md).
* **Your saved palettes are under Your Palettes**, named Palette 1 and on. Theme color Export and Import are gone; the options export carries the tokens.
* **Converted layouts use fixed pixel spacing.** Editing a Spacing or Radius token doesn't move them until you pick the token in the field.

### Settings Moved

* **Performance** moves to **Kalium** -> **Settings** -> **Performance**, with the same option names and your values. See [Performance](../../other/performance.md).
* **The Google Maps API Key** moves to **Kalium** -> **Settings** -> **Integrations**. See [Integrations](../../other/integrations.md).
* **Theme Backups is gone.** Use [Version Control](../theme-settings/version-control.md) to go back to a version. Kalium 4's `kalium-<version>-<date>.zip` backups stay in `wp-content/uploads`, unlisted; delete them yourself.
* **The Status tab is gone.** Its report is in **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, and the **System Status** card on the Kalium dashboard's Home tab. See [Dashboard](../dashboard.md).
* **Custom Container Width, Video, Audio, Post Slider Images and a page's Custom CSS** move from Parameters and Options to the block editor's Kalium sidebar, with your values. Pages edited in the classic editor, products among them, keep their values without a control. See [Kalium Sidebar](../../other/kalium-sidebar.md).
* **Full Width Container** is the **Full Width** choice of **Container Width**, on the site and on each page that had it on.

### Template Parts

* **Parts at a location Kalium 5 removed move to the nearest one**, with a Display Condition that keeps them on the same pages:
  * Search Page Start, Search Results Before and Search Page End move to **Main Content Before**, **Loop Before** and **Main Content After** on the search page.
  * Post Start, Post Footer and Post End move to **Title Before**, **Content After** and **Main Content After** on single posts.
* **The blog locations are renamed.** Blog - Archive is **Post Card**, and Blog - Single is **Single Page**.
* **A part at Main Content Before or After** gets conditions, while WooCommerce is active, that keep it off the shop, product categories, product tags and products, which those locations now reach.
* **A section at a WooCommerce location** is placed in the store's layout as a **Section** element, where it printed before. See [Placing a Section with the Builder](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md) and [Placement](../../template-parts/settings/placement.md).

### Page Headings

* **A page's own heading (Heading Title) is rebuilt from builder elements**, as the first row of the page's or the single post's layout, shown on that page through Display Conditions. See [Pages](../../post-types/pages.md).
* **Portfolio items, products, the My Account page and pages on a template of their own** get the heading as a section template part instead, named after the page with **Page Heading (4.x)**.
* **A posts page's own heading** gives the blog archive its title and description.

### Likes

* **Likes carry over** in the `portfolio` step. Until that step runs, like counts read zero.
* **Custom post types can have likes too.** Turn **Post Likes** on for one in **Kalium** -> **Settings** -> **Custom Post Types**. See [Post Likes](../../post-types/custom-post-types/post-likes.md).

### Child Themes

A child theme's copy of these files no longer loads. Make the change in the builder layout or with Custom CSS instead. See [Child Theme](../installation/child-theme.md).

* **Header and footer:** `templates/header/`, `templates/footer.php`, `templates/mobile-menu.php`, `templates/global/breadcrumb.php` and `templates/global/logo.php`
* **Blog:** `archive.php`, `home.php`, `taxonomy.php` and `templates/blog/`
* **Search:** `search.php` and `templates/search/`
* **WooCommerce**, on the store pages the builder lays out: `archive-product.php`, `taxonomy-product-*.php`, `woocommerce.php`, `single-product.php`, `content-single-product.php`, `woocommerce/cart/cart.php`, `woocommerce/cart/cart-empty.php`, `woocommerce/checkout/form-checkout.php`, `woocommerce/checkout/thankyou.php` and `woocommerce/myaccount/my-account.php`

**Tools** -> **Site Health** -> **Info** -> **Kalium Theme** lists the WooCommerce templates under **Child theme templates not used**.

### Not Carried Over

* **The breadcrumb bar.** **General** -> **Breadcrumb** and each page's breadcrumb settings are gone. Add the **Breadcrumb** element to your header to show the trail. The WPBakery Breadcrumb element is gone too. See [Breadcrumbs](../../other/breadcrumbs.md).
* **A page's own full-width header and fixed footer settings** have no replacement.
* **Font Sizes in imports.** A Kalium 4 **Transfer Fonts** string imports without its Font Sizes.

### For Developers

* **Converted elements keep Kalium 4's class names**, such as `page-heading`, `post-details`, `shop-toolbar` and `cart-wrapper`, so your CSS still matches. New layouts don't carry them; use an element's **CSS Classes**.
* **Icons the theme prints are inline SVG** in `.inline-svg-icon`, and the icon font is `kalium-icons` at new code points. The `kalium-icon-*` classes still draw their glyphs.
* **Admin notices** carry `.kalium-notice` instead of `.laborator-notice`.
* **Many Kalium 4 template functions and hooks** of the header, blog, search and store are gone, so a child theme that unhooks or overrides them changes nothing.
* **The legacy Heading Title module** comes back with `add_filter( 'kalium_use_legacy_page_heading', '__return_true' );`.
* **Likes** are stored in `_kalium_post_likes`; read them with `kalium_get_post_likes()`.
