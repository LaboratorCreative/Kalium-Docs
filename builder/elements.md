---
description: >-
  Every builder element by its group in the add list, where each one is
  offered, and the options of the Core elements.
---

# Elements

This page lists the elements you can add in the builder, grouped as the add list groups them, and notes where each one is offered. The Core elements, the ones most builders share, are described here with their own options. The other elements belong to one kind of layout and are described on that layout's page.

The settings every element shares, such as spacing, **Sticky**, **Effects** and **Show When**, are on [Element Settings](element-settings.md).

<figure><img src="../.gitbook/assets/elements-archive-add-list.png" alt="The add list open in the blog archive layout's dock, with the search field and the Core and Archive groups"><figcaption><p>The add list</p></figcaption></figure>

***

### The add list

The add list groups its elements in this order: **Core**, **Site**, **Post**, **Archive**, **Shop** and **Social**, and shows only the elements you can place where you clicked. [How the Builder Works](README.md#add-an-element) covers adding an element.

An element that can't be used yet is grayed out with a warning icon. Hover the icon to see why, for example "Template Parts is not enabled." on **Section**.

| Group | What it holds |
| --- | --- |
| **Core** | Rows, columns and the general elements most builders share |
| **Site** | The header's own elements: **Logo**, **Menu**, **Menu Trigger** and **Language Switcher** |
| **Post** | Elements that show a post: its image, title, date, content and more |
| **Archive** | Elements of an archive page: its title, description, posts and filter |
| **Shop** | WooCommerce elements, in the store's layouts and cards and in the header |
| **Social** | The networks in **Social Icons** and **Share Networks** |

***

### Where the Core elements are offered

| Element | Page layouts | Header, footer and menu panels | Post cards | Product cards | Category Card |
| --- | --- | --- | --- | --- | --- |
| Group | Yes | Yes | Yes | Yes | Yes |
| Overlay | No | No | Yes | Yes | Yes |
| Heading | Yes | Yes | No | No | No |
| Text | Yes | Yes | Yes | Grid only | Yes |
| Button | Yes | Yes | No | No | No |
| Image | Yes | Yes | No | No | No |
| Breadcrumb | Yes | Yes | No | No | No |
| Social Icons | Yes | Yes | No | No | No |
| Search | Yes | Yes | No | No | No |
| Section | Yes | Yes | No | No | No |
| Widget Area | Yes | Footer and panels | No | No | No |
| Date | Yes | Yes | No | No | No |

* **Page layouts** are the layouts of Pages, the blog, custom post types, the search page and the store: Product Catalog, Product Page, Cart Page, Empty Cart Page, Checkout Page, Login/Register Page, Account Page and Thank You Page.
* **Menu panels** are the mobile menu, the fullscreen menu and the two off-canvas menus.
* **Post cards** are the blog's Post Card, the Search Result Card and each custom post type's card. **Product cards** are the Grid and List product cards.

**Row** and **Column** are Core elements too. See [How the Builder Works](README.md).

***

### Core elements

#### Group

**Group** holds elements directly, where a row needs a column for each. It takes any element but a column.

In the **Content** section:

* **Direction** (per device): **Default**, **Stack** or **Row**.
* **Horizontal Alignment** (per device): **Default**, **Left**, **Center**, **Right**, **Space Between** or **Space Around**.
* **Vertical Alignment** (per device): **Default**, **Top**, **Center**, **Bottom** or **Stretch**.
* **Gap** (per device): the space between the elements inside.
* **Order** (per device): the group's place among the elements beside it, from **-1** (first) to **10** (last).

Rows and columns have **Direction**, the two alignments and **Order** too. See [How the Builder Works](README.md).

* **In the header, the footer and the menu panels**, a group starts laid out like the column it sits in, and **Gap** shows from the start.
* **In the cards and page layouts**, its elements stack until you set a **Direction**, and **Gap** shows once **Direction** is **Stack** or **Row**.
* **In Row direction**, its elements wrap onto the next line when they run out of room.
* **Between a page layout's rows**, a group stands in place of a row with a single column. It lays out its elements as a column does, so in **Row** direction they stay on one line, and it has a row's **Container Width** and **Text**, **Headings** and **Links** colors. See [Row settings](README.md#row-settings).
* **Background** (per device), on the **Style** tab, is offered in the post cards, the Category Card, the page layouts, the header, the footer and the menu panels. In the product cards, a group takes the cards' **Visibility** and **Placement** instead.

An empty group reads *Click to add an element*.

#### Overlay

**Overlay** lays a **Layer** over its **Content**. Both are fixed parts of the Overlay that you fill with any of the card's elements, usually the image in **Content** and a title or a date in **Layer**. It's offered in every post card, both product cards and the Category Card.

On the Overlay, in the **Layer** section:

* **Show Layer**: **On Hover**, **Always** or **Until Hover**.
* **Hover On**: **Overlay** or **Card**. With **Card**, the card reacts to the pointer anywhere on it.
* **Animation**: how the Layer appears: **None**, **Fade**, or a fade, scale or slide in a direction, such as **Fade Up** or **Slide Left**. It shows for **On Hover** and **Until Hover**.
* **Duration**: the time the hover change takes, on the **Base** duration token by default.
* **Stagger**: the Layer's elements enter one after another.
* **Content Effect**: **None**, **Zoom In**, **Zoom Out**, **Grayscale** or **Blur**, applied to the Content's image on hover. It works on an always-shown Layer too.

On the **Layer**:

* **Link**: **Click Through** or **Post** (**Category** in the Category Card). **Click Through** lets clicks reach the Content beneath, usually the image's link. **Post** links the whole Layer, text included. A link or button inside the Layer keeps its own click either way.
* **Position** (per device): where the Layer's elements sit, from **Top Left** to **Bottom Right**, **Center** by default.
* **Inset** (per device): the Layer's distance from the Content's edges.
* **Padding** (per device) and **Gap** (per device).
* **Color**: **Normal** and **Hover**, for the text on the Layer.
* **Background**: starts as the theme's dark overlay tint.

Things to know:

* **On touch screens**, the first tap shows the Layer and the second follows the link. Keyboard focus shows it too.
* **Visitors who ask for reduced motion** see every animation as a fade.
* **A post without an image** shows the Layer in the image's place, so the card keeps its text.
* **The Layer's Effects** have no Hover tab. A **Transform** adds to the Overlay's **Animation**, and a **Backdrop Filter** blurs the image under the Layer.

#### Heading

A title, optionally linked.

* **Text**: *Heading* by default. An emptied field prints nothing.
* **Tag**: **Heading 2** to **Heading 6**, or **Paragraph**. **Heading 4** by default.
* **Link**: a URL. The heading's text links to it when set.
* **Color** (**Style** tab): **Normal** and **Hover**.

In the builder, a Heading is named by its text.

#### Text

Free text.

* **Content**: the text. HTML and shortcodes are supported.
* **Auto Paragraphs**: turns line breaks into paragraphs.
* **Color** (**Style** tab).
* **Apply Link Style** (**Style** tab): the links in the text take the site's link style. See [Link Styles](../styling/link-styles.md).

#### Button

The theme's button.

* **Label**: the button's text. Empty, it reads *Button*.
* **Link** and **Open in New Tab**. **Open in New Tab** shows once a link is set.
* **Fill** (**Style** tab, **Button** section): **Solid** or **Outline**. An outline button draws its border and text in the **Background** color.
* **Size**: **Small**, **Default**, **Large** or **Extra large**. **Default** takes the size of the place it sits in, so it's small in a header's top row.
* **Background** and **Text**: **Normal**, **Hover** and **Active** colors. **Text** shows for a **Solid** fill.
* **Icon** section: **Icon**, then **Icon Alignment** (**Before the Label** or **After the Label**), **Icon Size** and **Icon Gap**, which show once an icon is picked.

**Icon** opens the icon picker: a search field, **Suggested** and **Recently used** icons, the icon packs, **Custom** for an SVG from your Media Library, and **No icon**.

In a header row, the **Style** tab adds **Sticky Header** and **Transparent Header** sections while that header's sticky or transparent header is on. **Breadcrumb**, **Social Icons** and **Search** do the same.

#### Image

An image from the Media Library.

* **Image**: **Select Image** to pick one.
* **Image Size**: one of the site's image sizes, **Large** by default, or **Custom** with a **Custom Size** such as `600x400`.
* **Alignment** (per device): **Left**, **Center** or **Right**.

#### Breadcrumb

The trail of links from the home page to the current page.

* **Home**: starts the trail with the home page. **Home Label** replaces its text.
* **Current Page**: ends the trail with the current page.
* **Separator**: the character between links, `/` by default.
* **Trail** section (**Style** tab): **Link Color**, **Current Page Color**, **Separator Color**, **Gap** and **Apply Link Style**.

It also takes a **Background**. See [Breadcrumbs](../other/breadcrumbs.md).

#### Social Icons

One of the social icons groups you add in **Appearance** -> **Customize** -> **General** -> **Social Icons**.

* **Group**: which group it shows.
* **Display**: what each network shows, **Icon**, **Label** or **Both**.
* **Links** section: **Open in New Tab** (on by default) and **Nofollow**.
* **Icons** section (**Style** tab): **Gap**, and **Icon Size** while the icon shows.
* **Color** section: **Color** and **Label Color**, each with a **Normal** and a **Hover** color, and **Brand Color** for each network's own color in the states you pick.
* **Shape** section, while the icon shows: **Shape** (**None**, **Circle** or **Square**), **Radius** for a **Square**, and **Padding**, **Fill** (**Solid** or **Outline**), **Shape Color** and **Brand Color** for a shaped icon.

A group without icons prints nothing. See [Social Icons](../other/social-icons.md).

#### Search

A search form.

* **Display**: **Field** keeps the search field visible. **Icon** shows it on click.
* **Placeholder**: the text in the empty field.
* **Field** section (**Content** tab):
  * **Show Icon**: the icon inside the field, for **Field**.
  * **Field Position**: **Before the Icon** or **After the Icon**. For **Icon**, the side the field opens on. For **Field** with **Show Icon** on, the side the text stands on.
* **Field** section (**Style** tab): **Field Width**, **Padding**, **Background**, **Text**, **Placeholder Color**, **Border Width**, **Border Color**, **Radius** and **Shadow**.
* **Icon** section (**Style** tab): **Icon**, **Icon Size**, **Icon Gap** (the space between the icon and the text) and **Icon Color**. Its icon picker has no **No icon**.

#### Section

A Section template part, printed in place. **Template Parts Extension** must be on in **Kalium** -> **Settings** -> **Template Parts**. See [Template Parts](../getting-started/theme-settings/template-parts.md).

* **Section**: which section it prints. **None** by default, which prints nothing.
* **Respect Its Conditions**: the section's own Display Conditions decide where it shows. Off by default, so the section shows wherever the element does.
* **Use Its Container**: wraps the section in its own container, with its tag, classes and device visibility. On by default.

In the builder, a Section element is named by the section it shows. This is the way to place a section inside the store's layouts:

{% content-ref url="../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

#### Widget Area

The widgets of one of the site's widget areas.

* **Widget Area**: which widget area it shows. **Default** is the page layout's own widget area. Headers, footers and menu panels have none, so pick one there.
* **Widgets Per Row** (per device): 1 to 6.
* **Sidebar Style**, in page layouts only: styles the widgets as set in **Sidebars**. On by default.

In the builder, a Widget Area is named by the area it shows. See [Widget Areas](../general/sidebars/widget-areas.md).

#### Date

Today's date.

* **Date or Time Format**: a PHP date format, such as `F j, Y`. Empty, it uses the site's date format from **Settings** -> **General**.
* **Color** (**Style** tab).

***

### Site elements

These four are offered in the header, the footer and the menu panels. **Menu Trigger** isn't offered in the footer or in a menu panel.

* **Logo**: the site's logo image, title and tagline.
* **Menu**: a navigation menu. See [Menu](../general/header/header-layout/menu.md).
* **Menu Trigger**: the toggle bars that open a menu panel.
* **Language Switcher**: links to the current page in each of the site's languages. See [Adding a Language Switcher](../translation/adding-a-language-switcher.md).

They're described here:

{% content-ref url="../general/header/header-layout/elements.md" %}
[elements.md](../general/header/header-layout/elements.md)
{% endcontent-ref %}

***

### Post elements

These show a post: each post in a card, or the page's own post in a single layout.

| Element | What it shows | Offered in |
| --- | --- | --- |
| Post Image | The featured image. Its three parts, **Placeholder**, **Hover Layer** and **Post Format Icon**, start hidden. A post type with **Featured Video** or **Featured Slider** on adds that part, shown by default | Cards and single layouts |
| Post Title | The title | Cards, single layouts, and the Cart, Checkout and My Account layouts |
| Post Excerpt | The excerpt | Cards and single layouts |
| Post Date | The date | Cards and single layouts |
| Post Author | The author | Cards and single layouts |
| Post Taxonomy | The post's terms in a taxonomy, such as its categories | Cards and single layouts |
| Post Custom Field | The value of one custom field | Cards and single layouts |
| Comment Count | The number of comments, linked to them | Cards and single layouts |
| Post Type | The name of the post's type, such as Page or Product | Cards and single layouts |
| Read More | A link or button to the post | Cards |
| Like Button | The like button and its count, while **Post Likes** is on for the post type | Cards and single layouts |
| Post Content | The full content | Single layouts |
| Post Comments | The comments, without the form | Single layouts |
| Comment Form | The form to comment | Single layouts |
| Share Buttons | Links that share the post | Single layouts |
| Author Info | The author's avatar, name, role and biography | Single layouts |
| Post Navigation | Links to the previous and next post | Single layouts |
| Related Posts | Posts that share the post's terms, each in a post card | Single layouts |

Each goes in a card or layout once, except **Post Taxonomy** and **Post Custom Field**. Single layouts are those of Pages, blog posts and custom post types.

* [Post Card](../post-types/blog/post-card.md)
* [Single Page](../post-types/blog/single-page.md)
* [Post Likes](../post-types/custom-post-types/post-likes.md)
* [Featured Video](../post-types/custom-post-types/featured-video.md) and [Featured Slider](../post-types/custom-post-types/featured-slider.md)

***

### Archive elements

These are offered in the archive layouts of the blog, custom post types and the search page.

* **Archive Title**: the archive's name, such as the category's. The search page calls it **Search Title**.
* **Archive Description**: the description of the post type or term the archive lists. The search page calls it **Search Summary**.
* **Posts Loop**: the archive's posts, each in the post card. It holds three fixed parts: **Query**, **Pagination** and **No Posts**.
* **Taxonomy Filter**: the terms of one of the archive's taxonomies, as links that narrow its posts. It's offered where the post type has a taxonomy to filter by.

See [Archive Page](../post-types/blog/archive-page.md), [Taxonomy Filter](../post-types/blog/taxonomy-filter.md) and [Search Page](../post-types/search-page.md).

***

### Shop elements

The WooCommerce elements are listed by the layout that offers them. Their options are described on each layout's page. The store's page layouts also offer the Core elements. The product cards also offer Row, Column, Group, Text (Grid only) and Overlay, and the Category Card Group, Text and Overlay.

{% tabs %}
{% tab title="Header, footer and panels" %}
**In the header, footer and menu panels:** My Account, Cart Totals, Cart, Wishlist and Compare. They're grayed out while WooCommerce isn't active, **Wishlist** until Kalium's wishlist is on and has its page, and **Compare** until **Compare** is on in **Kalium** -> **Settings** -> **Shop**. See [Header Elements](../general/header/header-layout/elements.md).
{% endtab %}

{% tab title="Product cards" %}
**Grid and List product cards:** Title, Image, Price, Add to Cart, Buy Now, Sale Badge, Description, Category, Brand, Attribute, Wishlist, Compare, Swatches, Swap on Hover and Hover Block. **Wishlist** is grayed out until **Wishlist** is on in **Kalium** -> **Settings** -> **Shop**, or the YITH Wishlist plugin is active. **Buy Now**, **Compare** and **Swatches** are grayed out while their own switches there are off. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).
{% endtab %}

{% tab title="Category Card" %}
**Category Card:** Category Image, Category Name, Product Count, Category Description and Category Button. See [Category Card](../post-types/woocommerce/product-catalog/category-card.md).
{% endtab %}

{% tab title="Product Catalog" %}
**Product Catalog:** Page Title, Archive Description, Notices, Free Shipping Bar, Results Count, Sorting Dropdown, Columns Switcher, Filters (with Choices, Price, Rating, Availability and Active Filters inside), Active Filters, Filters Toggle, Product Categories, Products Loop (with Query, Product Categories, Pagination and No Products as its parts) and WooCommerce Hook. See [Product Catalog](../post-types/woocommerce/product-catalog/README.md) and [Product Filters](../post-types/woocommerce/product-catalog/product-filters.md).
{% endtab %}

{% tab title="Product Page" %}
**Product Page:** Notices, Free Shipping Bar, Product Gallery (with Sale Badge), Product Title, Product Navigation, Product Rating, Short Description, Product Price, Size Guide, Add to Cart, Wishlist, Compare, Brand, Product Meta, Product Share, Product Details (with the Description, Additional Information, Reviews, Size Guide and Custom Tab tabs), Product Reviews, Upsells, Related Products, Wishlist Products and WooCommerce Hook. See [Product Page](../post-types/woocommerce/product-page.md).
{% endtab %}

{% tab title="Cart" %}
**Cart Page:** Post Title, Cart Items Message, Checkout Steps, Notices, Free Shipping Bar, Cart Table, Cart Totals, Cross-sells, Wishlist Products and WooCommerce Hook.

**Empty Cart Page:** Post Title, Notices, Free Shipping Bar, Empty Cart Message, Return to Shop, Wishlist Products and WooCommerce Hook. See [Cart](../post-types/woocommerce/cart.md).
{% endtab %}

{% tab title="Checkout" %}
**Checkout Page:** Post Title, Cart Items Message, Checkout Steps, Notices, Free Shipping Bar, Login Toggle, Login Form, Checkout Form, Billing Details, Shipping Details, Order Review and WooCommerce Hook. See [Checkout](../post-types/woocommerce/checkout.md).
{% endtab %}

{% tab title="My Account" %}
**Login/Register Page:** Post Title, Notices and Login/Register Form.

**Account Page:** Post Title, Notices, Free Shipping Bar, Account Navigation, Account Content and Wishlist Products.

**Thank You Page:** Post Title, Checkout Steps, Notices, Order Received, Order Overview, Order Details and WooCommerce Hook. See [My Account](../post-types/woocommerce/my-account.md).
{% endtab %}
{% endtabs %}

* **Free Shipping Bar:** see [Free Shipping Bar](../post-types/woocommerce/general-settings/free-shipping-bar.md).
* **Swatches:** see [Swatches](../post-types/woocommerce/general-settings/swatches.md).
* **Size Guide:** see [Size Guide](../post-types/woocommerce/general-settings/size-guide.md).
* **Checkout Steps:** see [Checkout Steps](../post-types/woocommerce/general-settings/checkout-steps.md).
* **WooCommerce Hook:** see [Plugins on Store Pages](../post-types/woocommerce/plugins-on-store-pages.md).

#### Payment Icons

The cards and payment methods your store accepts. It's offered in every page layout, the header, the footer and the menu panels, with or without WooCommerce.

It starts with Visa, Mastercard, American Express, PayPal, Apple Pay and Google Pay. Each one is a **Payment Icon** inside it, which you can drag, hide, duplicate or remove. Click **+** on its title bar to add another.

* **Layout**: **Row**, **Grid**, **Overlap** or **Framed**, a border with the title set into its line. **Row** by default.
* **Columns**: for **Grid**. 6 by default, 4 on phones.
* **Alignment**: **Start**, **Center** or **End**.
* **Title**: a line such as *Guaranteed safe checkout*. **Position** puts it **Above** or **Beside** the icons in **Row** and **Overlap**.
* **Icons** section (**Style** tab):
  * **Style**: **Card**, or **Plain** for the logos alone. **Overlap** always uses cards.
  * **Colors**: **Original**, **Grayscale** or **Color on Hover**.
  * **Size**, **Gap**, **Overlap (%)**, **Radius**, **Background** and **Border Color**, each shown for the layouts and styles it applies to.
* **Title** section (**Style** tab): **Typography** and **Color**.

Each **Payment Icon** has its own settings:

* **Icon**: one of 26 logos, or **Custom Image** for your own.
* **Image** and **Fill Card**: for **Custom Image**. Turn on **Fill Card** when the image already looks like a card.
* **Label**: shown on hover and read by screen readers. Leave it empty to use the name of the icon.

{% hint style="info" %}
The icons are for display only. The payment methods customers can use are set in **WooCommerce** -> **Settings** -> **Payments**.
{% endhint %}

On a dark background, use **Card**. Dark logos such as Visa are hard to read in **Plain**.

***

### Social elements

The **Social** group holds one element per network. It's offered only where you list networks: **Social Icons** in **Appearance** -> **Customize** -> **General** -> **Social Icons**, and **Share Networks**. See [Social Icons](../other/social-icons.md).
