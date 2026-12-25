---
description: Where each Kalium 4 setting is in Kalium 5, what the upgrade converts, and what doesn't carry over.
---

# What Changes in Kalium 5

The database upgrade converts your Kalium 4 settings into Kalium 5's builder layouts and settings, so the site keeps its look. Most Kalium 4 settings stay stored afterward, unread. The templates and cards the upgrade creates carry **(4.x)** in their names, so you can tell them apart. To run the upgrade, see [Migrating from Kalium 4 to 5](README.md).

### Where to do what you did in Kalium 4

| In Kalium 4, you... | In Kalium 5, you... |
| --- | --- |
| Changed the blog in the Blog Page and Post Page options | Change the **Archive Page** and **Single Page** layouts, and the **Post Card**, under **Blog** |
| Gave a page its own header styling | Add a custom header with Display Conditions, or use the page's **Header** panel in the Kalium sidebar for its logo, transparency and stickiness |
| Set a page's container width or CSS in Parameters and Options | Use the page's **Layout** and **Custom CSS** panels in the Kalium sidebar. Portfolio items still use Parameters and Options |
| Changed a Theme Color | Change its color token in **Styling** -> **Style Tokens** |
| Set text sizes in Font Sizes | Set them in **Styling** -> **Typography**, or in the settings of the element they style |
| Copied a template file into a child theme to change it | Change the layout in the builder, or add Custom CSS. Many Kalium 4 template files no longer load |
| Turned on the breadcrumb bar | Add the **Breadcrumb** element to your header |
| Relied on Theme Backups before an update | Back up the site yourself, and use **Version Control** to go back to a version |
| Read the Status tab | Open **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, or the **System Status** card on **Kalium** -> **Dashboard** |
| Wrote CSS for the theme's own class names | Give the element a class in its **CSS Classes** setting. Converted elements keep their Kalium 4 class names |

### Header and footer

* Your header becomes the **Global Header**, in **Appearance** -> **Customize** -> **Header**, built from rows, columns and elements. There is no switch back to the Kalium 4 header. See [Header](../../general/header/README.md).
* Menus, buttons, menu triggers and the language switcher carry over, with the panels the triggers open (fullscreen, off-canvas side and off-canvas top) and the mobile menu. See [Menu Panels](../../general/header/menu-panels.md) and [Mobile Menu](../../general/header/mobile-menu.md).
* The mobile menu's Main Content and Footer Content become two groups. The first has a **Height** of 100%, which keeps the second at the bottom of the menu.
* The transparent and sticky header carry over, with their colors, logos and Display Conditions. Check the conditions: Day of Month, Month and Year rules are dropped, and an **Is Not** rule can become two groups joined with **OR**, which together match what it matched before. See [Transparent Header](../../general/header/transparent-header.md) and [Sticky Header](../../general/header/sticky-header.md).
* A page's own header settings move to the **Header** panel of the Kalium sidebar. [Parameters and Options](#parameters-and-options) below lists each one.
* A page with its own header styling gets a custom header with that look, shown on those pages through Display Conditions and named after the page or **Page Header (4.x)**. See [Custom Headers](../../general/header/custom-headers.md).
* Your footer becomes the **Global Footer**, in **Appearance** -> **Customize** -> **Footer**, with its rows, columns and widget areas. Enable Footer is the **Global Footer**'s own switch, and a fixed footer arrives fixed on all three devices, set in **Enable On**. Its colors, which were under Colors in Styling, are on the footer's **Style** tab. See [Footer](../../general/footer/README.md).
* In a column with **Direction** set to **Stack**, **Horizontal Alignment** now places the elements from side to side and **Vertical Alignment** from top to bottom. In Kalium 4 it was the other way around. The upgrade swaps the two in your footer columns and in the product cards you made, so they look the same.
* Widgets stay where they are. The footer's widget areas are now named **Footer Widget Area 1 (Legacy)** to **Footer Widget Area 6 (Legacy)**, and those of the top and side menus **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)**. A footer or panel that showed widgets has a **Widget Area** element for each area. An area that holds no widgets and shows nowhere is removed. See [Widget Areas](../../general/sidebars/widget-areas.md).

### Blog

* Blog Page and Post Page are now layouts, in **Appearance** -> **Customize** -> **Blog** -> **Archive Page** and **Single Page**, built from your Kalium 4 settings. See [Archive Page](../../post-types/blog/archive-page.md) and [Single Page](../../post-types/blog/single-page.md).
* Your post card becomes the **Blog Card (4.x)** template, and related posts use **Related Posts (4.x)**. See [Post Card](../../post-types/blog/post-card.md).
* Blog Posts blocks, Elementor widgets and WPBakery elements keep their cards through **Blog Posts (4.x)** templates, one for each distinct setup.
* A post's own featured image and related posts settings become views of the single page, shown on those posts through Display Conditions. See [Views](../../builder/views.md).
* Excerpts outside a blog card are WordPress's 55 words again. Max Words now applies to the card alone.
* Posts on Default Thumbnail Size show the image size set in the Customizer, since that choice is gone.

### Shop (WooCommerce)

* The Product Catalog, Product Page, Cart, Checkout and My Account are builder layouts, built from your Kalium 4 options, which are gone from the Customizer. See [WooCommerce](../../post-types/woocommerce/README.md).
* Category Box becomes the **Category Card (4.x)** template. Pick another under **Product Catalog** -> **Category Card**. See [Category Card](../../post-types/woocommerce/product-catalog/category-card.md).
* The product card keeps the elements it had. To show swatches, a compare button or a wishlist button on cards, add the **Swatches**, **Compare** and **Wishlist** elements to it. See [Product Card Elements](../../post-types/woocommerce/product-catalog/product-card-elements.md).
* Cart & Checkout's options are settings of the layouts' elements. A sticky order review is the **Cart Totals**' **Position** set to **Sticky** on desktops, and where Multi Steps was on, the upgrade adds the **Checkout Steps** element, shown on desktops and tablets. See [Checkout Steps](../../post-types/woocommerce/general-settings/checkout-steps.md).
* Kalium 4 printed what plugins add before and after a store page's main content, and in WooCommerce's sidebar. The converted layouts have no **WooCommerce Hook** element for those places, so add one if a plugin's output is missing after the upgrade. See [Plugins on Store Pages](../../post-types/woocommerce/plugins-on-store-pages.md).
* Content you added to the Cart, Checkout or My Account page beside the WooCommerce shortcode no longer shows while that page's **Layout Builder** is on. See [Cart](../../post-types/woocommerce/cart.md), [Checkout](../../post-types/woocommerce/checkout.md) and [My Account](../../post-types/woocommerce/my-account.md).
* A Cart or Checkout page built with WooCommerce's blocks keeps them. The upgrade turns **Layout Builder** off for that page, as it does for a page with no WooCommerce shortcode.
* The Product Catalog's Gap goes into each layout's product lists. Lists outside the layouts, such as a `[products]` shortcode's, take it from Additional CSS, in a block marked `/* Kalium 4 Shop Gap */`.
* The Free Shipping Bar's Locations to Show is gone. The upgrade places a **Free Shipping Bar** element in each layout where the bar showed.
* **Swatches** starts off. Kalium 5 can show a variable product's options as buttons, colors and images, and an updated site keeps WooCommerce's dropdowns until you turn on **Swatches** in **Kalium** -> **Settings** -> **Shop**. See [Swatches](../../post-types/woocommerce/general-settings/swatches.md).

### Search page

* The search results are a layout, in **Appearance** -> **Customize** -> **Search Page**. See [Search Page](../../post-types/search-page.md).
* Search Results -> Featured Image is gone. If you changed it, or the blog's Max Words, the results use a **Search Result Card (4.x)** that keeps your image and excerpt length.

### Typography and fonts

* Font Sizes is gone. Body, heading and button sizes move to **Appearance** -> **Customize** -> **Styling** -> **Typography**, sidebar widget sizes to **Sidebars**, and the header, footer, blog, shop and portfolio sizes to the elements and settings they styled. [Where Font Sizes Went](font-sizes.md) lists each one, with the sizes that go into Additional CSS.
* Your fonts are unchanged, and **Kalium** -> **Typography** still manages them. The options for how fonts load moved to **Kalium** -> **Settings** -> **Typography**, where Reload Google Fonts is now **Reinstall Fonts**. See [Fonts](../../typography/fonts/README.md).

### Colors

* Theme Colors become Style Tokens, in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. Your eight colors keep their values, colors you added become tokens named Color 9 and on, and every setting that used a theme color now uses its token. The CSS variables keep their names, `--k-color-1` to `--k-color-8` and `--k-color-9` and on, so your own CSS still matches. See [Style Tokens](../../styling/style-tokens/README.md).
* Your saved palettes are under **Your Palettes**, named Palette 1 and on. Colors and palettes you saved in Kalium 5 before the upgrade ran are kept. Theme color Export and Import are gone: the options export carries the tokens.
* Converted layouts use fixed pixel spacing. Editing a Spacing or Radius token doesn't move them until you pick the token in the field.

### Settings that moved

* Performance moves to **Kalium** -> **Settings** -> **Performance**, with the same option names and your values. **Enqueue style.css** now starts off, and a choice you saved stays. See [Performance](../../other/performance.md).
* The Google Maps API Key moves to **Kalium** -> **Settings** -> **Integrations**. See [Integrations](../../other/integrations.md).
* Theme Backups is gone. Use [Version Control](../theme-settings/version-control.md) to go back to a version. Kalium 4's `kalium-<version>-<date>.zip` backups stay in `wp-content/uploads`, unlisted. Delete them yourself.
* The Status tab is gone. Its report is in **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, and on the **System Status** card of **Kalium** -> **Dashboard**. See [Dashboard](../dashboard.md).
* Sidebar Width, Sidebar Gap, Mobile Position and Visible On are gone from **Sidebars**. A sidebar is now a **Widget Area** element in a column of its page's layout, and the column and its row set all four. The upgrade gives the blog's and the shop's sidebar columns the values you had. See [Sidebars](../../general/sidebars/README.md).
* Full Width Container is the **Full Width** choice of **Container Width**, on the site and on each page that had it on.

### Parameters and Options

On pages and posts, most of this box moved to the Kalium sidebar of the block editor, with your values. Portfolio items keep the box. A page edited in the classic editor, a product among them, keeps its values without a control. See [Kalium Sidebar](../../other/kalium-sidebar.md) and [Header Settings for One Page](../../general/header/in-page-options.md).

| Kalium 4 setting | In Kalium 5 |
| --- | --- |
| Header Position | **Header** panel, **Transparent Header**. Over the Content is **On**, on the pages the transparent header's conditions matched, and Content Below is **Off** |
| Header Spacing | **Header** panel, **Spacing** |
| Sticky Header | **Header** panel, **Sticky Header**. Enable is **On** and Disable is **Off** |
| Custom Logo and Custom Logo Width | **Header** panel, **Custom Logo** and **Logo Width**. Kalium 4 applied the width on desktop only, so tablet and mobile use the site's width |
| Custom Sticky Logo | **Header** panel, **Sticky Logo**. **Sticky Logo Width** is new |
| Header Styling | No setting. The page gets a custom header with that look: see Header and footer above |
| Full-width Header and Sticky Header Style | No setting. A page's own sticky header colors don't carry over |
| Footer Visibility | **Footer** panel, **Footer** |
| Fixed Footer | No setting |
| Custom Container Width, Container Width and Fullwidth container | **Layout** panel. Fullwidth container is the **Full Width** choice of **Container Width** |
| Heading Title | No setting. The upgrade rebuilds the heading: see Page headings below |
| Breadcrumb | No setting. Add a **Breadcrumb** element to the layout |
| Custom Page Style | **Custom CSS** panel |
| Featured Image Placing, Image Size and Show Related Posts | No setting. The upgrade turns them into views of the single page: see Blog above |
| Video Resolution and Auto Play Video | **Video** panel |
| Auto Play Audio | **Audio** panel |
| Post Slider Images | **Post Gallery** panel |

### Template parts

* Parts at a location Kalium 5 removed move to the nearest one, with a Display Condition that keeps them on the same pages:
  * Search Page Start, Search Results Before and Search Page End move to **Main Content Before**, **Loop Before** and **Main Content After** on the search page.
  * Post Start, Post Footer and Post End move to **Title Before**, **Content After** and **Main Content After** on single posts.
* The blog locations are renamed. Blog - Archive is **Post Card**, and Blog - Single is **Single Page**.
* While WooCommerce is active, a part at **Main Content Before** or **Main Content After** gets conditions that keep it off the shop, product categories, product tags and products, which those locations now reach.
* A section at a WooCommerce location is placed in the store's layout as a **Section** element, where it printed before. See [Inserting a Section](../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md) and [Placement](../../template-parts/settings/placement.md).

### Page headings

* A page's own heading (Heading Title) is rebuilt from builder elements, as the first row of the page's or the single post's layout, shown on that page through Display Conditions. See [Pages](../../post-types/pages.md).
* Portfolio items, products, the My Account page and pages on a template of their own get the heading as a section template part instead, named after the page with **Page Heading (4.x)**.
* A posts page's own heading gives the blog archive its title and description.

### Likes

* Likes carry over in the `portfolio` step. Until that step runs, like counts read zero.
* Custom post types can have likes too. Turn **Post Likes** on for one in **Kalium** -> **Settings** -> **Custom Post Types**. See [Post Likes](../../post-types/post-features/post-likes.md).

### Child themes

A child theme's copy of these files no longer loads. Make the change in the builder layout or with Custom CSS instead. See [Child Theme](../installation/child-theme.md).

* Header and footer: `templates/header/`, `templates/footer.php`, `templates/mobile-menu.php`, `templates/global/breadcrumb.php` and `templates/global/logo.php`
* Blog: `archive.php`, `home.php`, `taxonomy.php` and `templates/blog/`
* Search: `search.php` and `templates/search/`
* WooCommerce, on the store pages the builder lays out: `archive-product.php`, `taxonomy-product-*.php`, `woocommerce.php`, `single-product.php`, `content-single-product.php`, `woocommerce/cart/cart.php`, `woocommerce/cart/cart-empty.php`, `woocommerce/checkout/form-checkout.php`, `woocommerce/checkout/thankyou.php` and `woocommerce/myaccount/my-account.php`

**Tools** -> **Site Health** -> **Info** -> **Kalium Theme** lists the WooCommerce templates under **Child theme templates not used**.

### Not carried over

* The breadcrumb bar. General -> Breadcrumb and each page's breadcrumb settings are gone, and so is the WPBakery Breadcrumb element: a page that used it shows the element's `[kalium_breadcrumb]` shortcode as text until you remove it from the page. Add the **Breadcrumb** element to your header to show the trail. See [Breadcrumbs](../../other/breadcrumbs.md).
* Two looks of a Social Icons element. One saved with Icon and Label both off now shows its icons, and a Brand label color follows the icons' color. See [Social Icons](../../other/social-icons.md).

### Requirements

Kalium 5 needs WordPress 6.2 or later. See [Server Requirements](../server-requirements.md).

### For developers

* Converted elements keep Kalium 4's class names, such as `page-heading`, `post-details`, `shop-toolbar` and `cart-wrapper`, so your CSS still matches. New layouts don't carry them. Use an element's **CSS Classes**.
* Icons the theme prints are inline SVG in `.inline-svg-icon`, and the icon font is `kalium-icons` at new code points. The `kalium-icon-*` classes still draw their glyphs.
* Admin notices carry `.kalium-notice` instead of `.laborator-notice`.
* Many Kalium 4 template functions and hooks of the header, blog, search and store are gone, so a child theme that unhooks or overrides them changes nothing.
* Likes are stored in `_kalium_post_likes`. Read them with `kalium_get_post_likes()`.
* The admin addresses of Kalium 3's dashboard no longer redirect to the new screens.
