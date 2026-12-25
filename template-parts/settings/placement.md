---
description: >-
  Where on the page a section prints or a snippet loads: choosing a location,
  Priority, and every location Kalium offers.
---

# Placement

**Placement** sets where on the page a section prints, or where a snippet's code loads. Display Conditions pick the pages, Placement picks the spot. Only sections and snippets have it.

### Choose a location

1. Edit the section and click the Kalium icon at the top right to open its settings.
2. Under **Placement**, click **Add New Location**.
3. Click the **Location** field and pick a location, or type part of its name to filter the list.
4. Save the section.

<figure><img src="../../.gitbook/assets/placement-location-list.png" alt="The Placement panel with the Location list open on its Head, Body and Header groups; Add New Location (1), the new location field (2) and Priority (3) are marked"><figcaption><p>Placement</p></figcaption></figure>

Locations are named for where they sit: **Header After** is just below the header, and **Loop Card Before** is above each card in a list of posts.

* **Priority** (`10` by default) orders the parts that share a location. The lower number prints first, so set `5` to go above a part at `10`.
* **Add New Location** again prints the same part in a second place. Every location shares the part's Display Conditions.
* **Enter custom hook name**, under **Custom Location** in the list, takes the name of any action hook in your theme or a plugin. Use it to print a section inside a plugin's output.

### Pick a location on your site

1. Click the **Location** field, then the target icon at its right (**Open hook location selector**). The **Hook Location Selector** opens your site with every location marked in place.
2. Click through to the kind of page you want, as you would on your site.
3. Click **Select** on the location.

<figure><img src="../../.gitbook/assets/placement-hook-selector.png" alt="The Hook Location Selector over a blog archive, showing the Main Content Before, Loop Before, Loop Card Before, Image Before and Title Before markers, each with a Select button, and a Hooks button on Main Content Before"><figcaption><p>Hook Location Selector</p></figcaption></figure>

A marker with something already attached shows a **Hooks** button that lists what's there. Only the locations the part's type can use are marked.

To see the markers outside the editor, add `?view-theme-hooks=1` to any page's address while you're logged in as an administrator. The sticky header is off while they show.

### Every location

Kalium offers 99 locations in 19 groups.

| Group | Locations | Where they are |
| --- | --- | --- |
| **Head** | WP Head, WP Body Open, Enqueue Scripts | The document head, the start of the body, and the point where WordPress loads styles and scripts |
| **Body** | Wrapper Before, Wrapper After | Around the wrapper that holds the header, content and footer |
| **Header** | Header Before, Header After | Just above and just below the site header |
| **Footer** | Footer Before, Footer After, Footer Start, Footer End, WP Footer | Around the site footer, inside its start and end, and at the very end of the page |
| **Content** | Main Content Before, Main Content After | Around the main content of every page laid out in the Customizer |
| **Loop** | Loop Before, Loop After, Loop Card Before, Loop Card After | Around a list of posts, and around each card in it |
| **Sidebar** | Sidebar Before, Sidebar After | Around the widgets of a sidebar |
| **Post Card** | Image Before, Image After, Title Before | Inside every post card |
| **Single Page** | Featured Image Before, Featured Image After, Title Before, Content Before, Content After | Inside a single post's page |
| **Portfolio - General** | Loop Item Details, Lightbox Item Description | Portfolio item cards and the portfolio lightbox |
| **Portfolio - Single** | Portfolio Item Before, Portfolio Item After, Portfolio Content, Portfolio Gallery Before, Portfolio Gallery After | A single portfolio item, its content and its gallery |
| **Comments** | Comments Before, Comments After, Comments List Before, Comments Text Before, Comments Text After, Comment Fields Before, Comment Fields After, Comment Form Before, Comment Form After | Around the comments, the comment list and the comment form |
| **WooCommerce - General** | Main Content Before, Main Content After | Around the store's pages. Snippets only |
| **WooCommerce - Archive** | Shop Heading Before, Shop Heading After, Loop Before, Loop After, Loop Card Before, Loop Card After | The Product Catalog |
| **WooCommerce - Single** | Product Before, Product After, Product Gallery Before, Product Gallery After, Product Summary, Product Summary After, Product Meta, Product Share, Product Tabs Before, Product Tabs After, Size Guide | A single product |
| **WooCommerce - Cart** | Cart Before, Cart After, Cart Table Before, Cart Table After, Cart Collaterals Before, Cart Collaterals After, Cart Totals Before, Proceed to Checkout, Cart Empty | The cart page |
| **WooCommerce - Checkout** | Checkout Form Before, Checkout Form After, Billing Details, Shipping Details, Order Notes Before, Order Notes After, Order Review Before, Order Review Total Before, Order Review Total After, Order Review Submit Before, Order Review Submit After | The checkout page |
| **WooCommerce - My Account** | Account Content Before, Account Content After, Navigation Before, Navigation After, Login Form Start, Login Form End, Login Form, Register Form Start, Register Form End, Register Form | The account pages and the login and register forms |
| **Other** | Fullscreen Menu Before, Fullscreen Menu After, Off-Canvas Side Menu Before, Off-Canvas Side Menu After, Off-Canvas Top Menu Before, Off-Canvas Top Menu After | Inside the header's menu panels |

A few of these behave in ways their names don't tell you:

* **Content**, **Loop**, **Post Card** and **Single Page** locations serve pages, the blog, the search page and every custom post type at once. Use Display Conditions to narrow a part to one of them. For the search page only, add **General Page** -> **Is** -> **Search Page**.
* **Loop Before** and **Loop After** print only when the list has posts.
* **Post Card** and **Single Page** locations print where the card or the layout holds the matching element.
* **Single Page** locations never print on a product.
* **Footer Start** and **Footer End** sit inside Kalium's own footer, so they don't print where a Footer template part replaces it. **Footer Before** and **Footer After** always print.
* In **WooCommerce - My Account**, **Register Form End** sits between the register form's fields and its button, and **Register Form** comes after the button.

### Store pages

The store's pages are built as layouts, and a layout prints its own elements. To put a section inside one, [insert it with the Section element](../creating-template-parts/creating-a-section/inserting-a-section.md).

For the same reason, 20 store locations are offered to snippets only, and a section's list has 79 locations in 18 groups:

| Group | Snippets only | Sections and snippets |
| --- | --- | --- |
| **WooCommerce - General** | Main Content Before, Main Content After | None |
| **WooCommerce - Archive** | Shop Heading Before, Shop Heading After, Loop Before, Loop After | Loop Card Before, Loop Card After |
| **WooCommerce - Single** | Product Before, Product After, Product Gallery Before, Product Gallery After, Product Summary, Product Summary After, Product Share | Product Meta, Product Tabs Before, Product Tabs After |
| **WooCommerce - Cart** | Cart Before, Cart After, Cart Collaterals Before, Cart Collaterals After, Cart Empty | Cart Table Before, Cart Table After, Cart Totals Before, Proceed to Checkout |
| **WooCommerce - Checkout** | Checkout Form Before, Checkout Form After | The other nine |
| **WooCommerce - My Account** | None | All ten |

The store locations a section can use sit inside an element of the layout, and print only while the layout holds that element:

| Location | Element |
| --- | --- |
| Loop Card Before, Loop Card After | Each product card in the catalog |
| Product Meta | **Product Meta** |
| Product Tabs Before, Product Tabs After | **Product Details** |
| Cart Table Before, Cart Table After | **Cart Table** |
| Cart Totals Before, Proceed to Checkout | **Cart Totals** |
| The checkout's nine | **Billing Details**, **Shipping Details** and **Order Review** |
| My Account's ten | **Account Content**, **Account Navigation** and **Login/Register Form** |

**Size Guide**, in **WooCommerce - Single**, is the one location for sections only. A section placed there becomes a product's [size guide](../../post-types/woocommerce/general-settings/size-guide.md) and opens from a link on the product's page. It has no marker in the selector, and it reads **Size Guide (Disabled)** while the feature is off.

A section whose **Location** field shows a hook name such as `woocommerce_before_cart` sits at a snippets-only location. It prints only on a store page whose **Layout Builder** switch is off.

### Snippets

For a snippet, the location is where its code loads. A CSS or JavaScript snippet needs one, and a PHP snippet usually has none: [Code Snippets](../creating-template-parts/code-snippets/README.md) explains why. Snippets can use every location except **Size Guide**.
