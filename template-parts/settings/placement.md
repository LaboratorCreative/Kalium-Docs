---
description: Where on the page a Section appears, or when a Snippet runs, with every location Kalium offers.
---

# Placement

This page covers Placement: how to choose a location, every location group Kalium offers, Priority, custom hook names, and how Placement works for Snippets and on store pages.

**Display Conditions decide&#x20;**_**which pages**_**&#x20;a Template Part applies to. Placement decides&#x20;**_**where on those pages**_**&#x20;it goes.** You normally set both.

Placement is available for **Sections** and **Snippets** only. The other types already know where they belong (a Header replaces the header, a Page replaces the page), so they have no Placement setting at all.

***

### Choosing a location

1. Open the settings panel with the **Kalium icon** in the top-right corner.
2. In **Placement**, click **Add New Location**.
3. Click the **Location** field.
4. Choose a location from the list, or type part of its name to filter the list.
5. Optional: change the **Priority** next to it.
6. Publish or update the Template Part.

<figure><img src="../../.gitbook/assets/placement-location-list.png" alt="The Placement panel with the Location list open on its Head, Body and Header groups; Add New Location (1), the new location field (2) and Priority (3) are marked"><figcaption><p>Placement</p></figcaption></figure>

Locations are named for where they sit, and the names follow a pattern once you've seen a few: **Header After** is just below the header, **Loop Card Before** is above each card in a list of posts, **Content Before** in the **Single Page** group is above the text of a single post.

#### Pick a location on your site

While the **Location** field is active, a target icon appears at its right, **Open hook location selector**. Click it to open the **Hook Location Selector**, a full-screen view of your site with every location marked in place.

1. Click the target icon in the **Location** field.
2. Browse to the kind of page you want, by clicking links in the view as you would on your site.
3. Find the marked location and click its **Select** button.

The selector closes and the location is filled in. A marker that already has something attached shows a **Hooks** button with the count, which lists what is there. The selector only marks the locations offered to the part's type, so a Section's selector leaves out the store locations that only Snippets can use (see [Store pages](#store-pages)). **Size Guide** has no marker, since a section there opens from a link and has no spot of its own.

<figure><img src="../../.gitbook/assets/placement-hook-selector.png" alt="The Hook Location Selector over a blog archive, showing the Main Content Before, Loop Before, Loop Card Before, Image Before and Title Before markers, each with a Select button, and a Hooks button on Main Content Before"><figcaption><p>Hook Location Selector</p></figcaption></figure>

{% hint style="info" %}
You can see the same markers on any page of your site, outside the editor: add `?view-theme-hooks=1` to the page's address while logged in as an administrator. The sticky header is switched off while the markers show.
{% endhint %}

***

### Location groups

Kalium offers **99 locations in 19 groups**. A Section sees 79 of them in 18 groups, since 20 store locations are offered to Snippets only. One, **Size Guide**, is offered to Sections only.

| Group | Locations | Where they are |
| --- | --- | --- |
| **Head** | WP Head, WP Body Open, Enqueue Scripts | The document head, the start of the body, and the point where WordPress loads styles and scripts |
| **Body** | Wrapper Before, Wrapper After | Before and after the page wrapper that holds the header, content and footer |
| **Header** | Header Before, Header After | Just above and just below the site header |
| **Footer** | Footer Before, Footer After, Footer Start, Footer End, WP Footer | Around the site footer, inside its start and end, and at the very end of the page |
| **Content** | Main Content Before, Main Content After | Before and after the main content of every page laid out with the builder |
| **Loop** | Loop Before, Loop After, Loop Card Before, Loop Card After | Around a list of posts, and around each card in it |
| **Sidebar** | Sidebar Before, Sidebar After | Before and after the widgets of a sidebar |
| **Post Card** | Image Before, Image After, Title Before | Inside every post card |
| **Single Page** | Featured Image Before, Featured Image After, Title Before, Content Before, Content After | Inside a single post's page |
| **Portfolio - General** | Loop Item Details, Lightbox Item Description | Portfolio item cards and the portfolio lightbox |
| **Portfolio - Single** | Portfolio Item Before, Portfolio Item After, Portfolio Content, Portfolio Gallery Before, Portfolio Gallery After | A single portfolio item, its content and its gallery |
| **Comments** | Comments Before, Comments After, Comments List Before, Comments Text Before, Comments Text After, Comment Fields Before, Comment Fields After, Comment Form Before, Comment Form After | Around the comments, the comment list and the comment form |
| **WooCommerce - General** | Main Content Before, Main Content After | Snippets only. See [Store pages](#store-pages) |
| **WooCommerce - Archive** | Shop Heading Before, Shop Heading After, Loop Before, Loop After, Loop Card Before, Loop Card After | The Product Catalog |
| **WooCommerce - Single** | Product Before, Product After, Product Gallery Before, Product Gallery After, Product Summary, Product Summary After, Product Meta, Product Share, Product Tabs Before, Product Tabs After, Size Guide | A single product. **Size Guide** is for its [size guide](../../post-types/woocommerce/general-settings/size-guide.md) |
| **WooCommerce - Cart** | Cart Before, Cart After, Cart Table Before, Cart Table After, Cart Collaterals Before, Cart Collaterals After, Cart Totals Before, Proceed to Checkout, Cart Empty | The cart page |
| **WooCommerce - Checkout** | Checkout Form Before, Checkout Form After, Billing Details, Shipping Details, Order Notes Before, Order Notes After, Order Review Before, Order Review Total Before, Order Review Total After, Order Review Submit Before, Order Review Submit After | The checkout page |
| **WooCommerce - My Account** | Account Content Before, Account Content After, Navigation Before, Navigation After, Login Form Start, Login Form End, Login Form, Register Form Start, Register Form End, Register Form | The account pages and the login and register forms |
| **Other** | Fullscreen Menu Before, Fullscreen Menu After, Off-Canvas Side Menu Before, Off-Canvas Side Menu After, Off-Canvas Top Menu Before, Off-Canvas Top Menu After | Inside the header's menu panels |

#### Locations in builder layouts

The **Content**, **Loop**, **Post Card** and **Single Page** groups work inside every page Kalium lays out with the builder: pages, the blog, the search page and every custom post type. One location serves all of them, so use Display Conditions to narrow a part to the pages you want.

* **Main Content Before** and **Main Content After** sit around the page's layout. They also print around the Product Catalog, a product and each store page.
* **Loop Before**, **Loop After**, **Loop Card Before** and **Loop Card After** print around a Posts Loop and each of its cards, and around Related Posts and a Blog Posts element. Loop Before and Loop After print only when the list has posts. They don't print in the Product Catalog, which has its own locations.
* **Post Card** locations print inside each post card, the blog's and any custom post type's, where the card holds the matching element.
* **Single Page** locations print in a single post's layout, the blog's and any custom post type's, where it has the matching element. They never print in a product's layout.

To place something on the search page only, use **Main Content Before**, **Main Content After** or **Loop Before** with the **General Page** -> **Search Page** condition.

{% content-ref url="display-conditions.md" %}
[display-conditions.md](display-conditions.md)
{% endcontent-ref %}

#### Footer locations

**Footer Start** and **Footer End** print inside the theme's own footer, so they don't print where a Footer template part replaces it. **Footer Before** and **Footer After** print in either case.

***

### Store pages

The store's pages (Product Catalog, Product Page, Cart Page, Checkout Page and the My Account pages) are laid out with the builder. **To put a section inside a store page's layout, add the builder's Section element to the layout** and choose your section there. A section placed at a store location doesn't reach the parts of the page the layout lays out itself.

{% content-ref url="../creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

That is why 20 store locations are offered to **Snippets only**. A snippet there still runs when the page reaches it.

| Group | Snippets only | Sections and Snippets |
| --- | --- | --- |
| **WooCommerce - General** | Main Content Before, Main Content After | None |
| **WooCommerce - Archive** | Shop Heading Before, Shop Heading After, Loop Before, Loop After | Loop Card Before, Loop Card After |
| **WooCommerce - Single** | Product Before, Product After, Product Gallery Before, Product Gallery After, Product Summary, Product Summary After, Product Share | Product Meta, Product Tabs Before, Product Tabs After |
| **WooCommerce - Cart** | Cart Before, Cart After, Cart Collaterals Before, Cart Collaterals After, Cart Empty | Cart Table Before, Cart Table After, Cart Totals Before, Proceed to Checkout |
| **WooCommerce - Checkout** | Checkout Form Before, Checkout Form After | The other nine |
| **WooCommerce - My Account** | None | All ten |

**Size Guide**, in **WooCommerce - Single**, isn't in the table, since it's offered to sections only. A section there is a product's size guide, and opens from a link on the product's page while **Size Guide** is on in **Kalium** -> **Settings** -> **Shop**. While it's off, the location reads **Size Guide (Disabled)**, and you can still pick it. See [Size Guide](../../post-types/woocommerce/general-settings/size-guide.md).

The other locations offered to sections sit inside an element of the layout, so a section there prints only when the layout holds that element:

* **Loop Card Before** and **Loop Card After**: around each product card in the catalog.
* **Product Meta**: in the **Product Meta** element. **Product Tabs Before** and **Product Tabs After**: in the **Product Details** element.
* **Cart Table Before** and **Cart Table After**: in the **Cart Table**. **Cart Totals Before** and **Proceed to Checkout**: in the **Cart Totals**.
* The checkout's nine: in the **Billing Details**, **Shipping Details** and **Order Review** elements.
* My Account's ten: in the **Account Content** and **Account Navigation** elements, and in the login and register forms of the **Login/Register Form** element.

{% hint style="info" %}
In **WooCommerce - My Account**, **Register Form End** sits between the register form's fields and its button, and **Register Form** sits after the button.
{% endhint %}

A section you placed earlier at one of the 20 snippet-only locations keeps its placement. Its **Location** field shows the stored hook name, such as `woocommerce_before_cart`, and the section prints there only on a store page whose **Layout Builder** switch is off, where WooCommerce prints the page its own way. The Product Catalog and the Product Page have no such switch, so a section at one of their snippet-only locations doesn't print there.

***

### Priority

Each placement has a **Priority** next to it. It only matters when more than one thing is attached to the same location.

**Lower numbers run first.** The default is 10. If your section needs to appear above another section already at that spot, set it to 5. To push it below, set it to 20.

At **Size Guide**, the number decides which guide a product shows: the lowest among those whose conditions match it. A guide without conditions shows only where no other guide matches, whatever its number.

Most of the time you can leave this alone.

***

### More than one placement

Click **Add New Location** again to add another placement. The part appears at each one. This suits something like a promotional bar that belongs both after the header and above the cart table, and you edit it in one place.

All placements share the part's Display Conditions.

***

### Custom hook names

If none of the listed locations is right, open the **Location** field, choose **Enter custom hook name** under **Custom Location**, and type any WordPress action hook. The hook must exist in your theme or a plugin. Plugins add their own hooks, so this is how a Section is placed inside a plugin's output.

This is the one part of Placement that assumes some technical knowledge. If you're not sure what a hook name is, the location list almost certainly has what you need.

***

### Placement for Snippets

For a Snippet, Placement answers _when the code runs_ rather than where content appears:

* **CSS and JavaScript snippets need a placement.** Without one they do not run at all. When you switch a snippet to CSS or JavaScript and it has no placement, Kalium gives it one, which is almost always the right answer: **Enqueue Scripts** for CSS, **WP Footer** for JavaScript.
* **PHP snippets usually should not have one.** Left with no placement, a PHP snippet runs as the theme loads, early enough to add hooks, filters and shortcodes. Give it a placement only when the code needs to output something at a specific spot on the page.

Snippets can use every location but **Size Guide**, the 20 snippet-only store locations included.

{% content-ref url="../creating-template-parts/code-snippets/" %}
[code-snippets](../creating-template-parts/code-snippets/)
{% endcontent-ref %}

***

### When a Section appears in the wrong place

<details>

<summary>Nothing appears at all</summary>

Placement decides _where_, conditions decide _whether_. A Section with a placement but no display conditions is never shown on any page. The exception is **Size Guide**, where it shows on the products no other guide matches.

</details>

<details>

<summary>It doesn't appear on a store page</summary>

Add the builder's **Section** element to the store page's layout instead. See [Store pages](#store-pages).

</details>

<details>

<summary>It doesn't appear on a post, a card or a single page</summary>

Check that the location fits the page. A **Single Page** location does nothing on a product page, and a location inside an element prints only where the layout holds that element.

</details>

<details>

<summary>It shows above something it should be below</summary>

Raise the Priority number.

</details>

Placements are chosen and explained in context in the section walkthrough:

{% content-ref url="../creating-template-parts/creating-a-section/" %}
[creating-a-section](../creating-template-parts/creating-a-section/)
{% endcontent-ref %}
