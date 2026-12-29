---
description: >-
  Every element the builder offers, which layouts offer it, and the options of
  the general ones: Group, Marquee, Heading, Text, Button, Image, Search, Date
  and Payment Icons.
---

# Elements

An element is one piece of a layout: a heading, an image, a menu, a list of posts. Click **+** on a column or a group and pick one from the list. Each layout lists only the elements that make sense in it.

<figure><img src="../.gitbook/assets/elements-archive-add-list.png" alt="The add list open in the blog archive layout's dock, with the search field and the Core and Archive groups"><figcaption><p>The add list</p></figcaption></figure>

### The groups in the list

| Group | What it holds |
| --- | --- |
| **Core** | Rows, columns, groups and the general elements most layouts share |
| **Site** | **Menu**, and in the header, footer and menu panels also **Logo**, **Menu Trigger**, **Language Switcher** and **Dark Mode** |
| **Post** | Elements that show a post: its image, title, date, content |
| **Archive** | Elements of an archive page: its title, description, posts and filter |
| **Shop** | WooCommerce elements, and **Payment Icons** |
| **Social** | The networks in **Social Icons** and **Share Networks** |

### Where the general elements are offered

| Element | Page layouts | Header, footer and menu panels | Post cards | Product cards | Category Card |
| --- | --- | --- | --- | --- | --- |
| Row, Column, Group | Yes | Yes | Yes | Yes | Group only |
| Marquee | Yes | Yes | No | No | No |
| Text | Yes | Yes | Yes | Yes | Yes |
| Overlay | No | No | Yes | Yes | Yes |
| Heading, Button, Image, Date | Yes | Yes | No | No | No |
| Menu, Search, Breadcrumb, Social Icons | Yes | Yes | No | No | No |
| Section, Payment Icons | Yes | Yes | No | No | No |
| Widget Area | Yes | Footer and panels | No | No | No |

Page layouts are those of Pages, the blog, custom post types, the search page and the store. Menu panels are the mobile menu, the fullscreen menu and the two off-canvas menus. A mega menu offers **Marquee** too.

### Layout elements

**Row** and **Column** are covered on [Building a Layout](building-a-layout.md), with their settings.

#### Group

**Group** holds elements directly, where a row needs a column for each. It takes any element but a column. Its **Content** section, which rows and columns share:

* **Direction** (per device): **Default**, **Stack** or **Row**. In **Row**, elements wrap onto the next line when they run out of room.
* **Horizontal Alignment** (per device) places the elements from side to side: **Default**, **Left**, **Center**, **Right**, **Space Between**, **Space Around** or **Stretch**.
* **Vertical Alignment** (per device) places them from top to bottom: **Default**, **Top**, **Center**, **Bottom**, **Space Between**, **Space Around** or **Stretch**. In a stack it shows only where there's height to spare.
* **Space Between** and **Space Around** spread the elements along the **Direction**, so pick them in **Horizontal Alignment** for a row and in **Vertical Alignment** for a stack. **Stretch** works the other way: in **Vertical Alignment** for a row and in **Horizontal Alignment** for a stack.
* **Gap** (per device): the space between the elements inside.
* **Order** (per device): the group's place among the elements beside it, from -1 (first) to 10 (last).

In the header, the footer and the menu panels, a group starts laid out like the column it sits in. In cards and page layouts, its elements stack until you set a **Direction**, and **Gap** shows once you do.

A group has a **Background** (per device) on its **Style** tab, except in the product cards, where it takes the cards' **Visibility** and **Placement**. Between a page layout's rows, it also has a row's **Container Width** and colors.

#### Marquee

**Marquee** moves the elements inside it sideways in an endless loop: an announcement bar in the header, a line of large type across a page, a strip of logos. Add it inside a column or a group.

It starts with one **Heading**. Click **+** on its title bar to add **Text**, **Heading**, **Image**, **Button**, **Date**, **Logo**, **Social Icons**, **Payment Icons** or a **Group** of them. Add each one once: the marquee repeats them to fill its width.

* **Direction**: **Left** (the default) or **Right**.
* **Speed**: in pixels per second, 50 by default. The slider goes from 10 to 300, and you can type a higher number.
* **Gap** (per device): the space between the elements, 40px by default.
* **Vertical Alignment**: **Top**, **Center** (the default) or **Bottom**.
* **On Hover**: **Pause** (the default), **Slow Down** or **Keep Moving** while the mouse is over it.
* **Icon**, in the **Separator** section: an icon between the elements. None by default.
* **Size** and **Color** (**Style** tab), once an icon is picked. Empty, they follow the marquee's text.
* **Fade Edges** (**Style** tab, per device): how wide the fade is on both sides. Empty for none.

For a marquee as wide as the screen, set its row's **Container Width** to **Edge to Edge**.

A marquee stands still for visitors whose device asks for less motion, and they can scroll it by hand.

<figure><img src="../.gitbook/assets/marquee-announcement-bar.png" alt="The Global Header in the Customizer: three texts with stars between them move in a dark bar at the top of the preview, and in the builder below, the Marquee that holds them has its settings open"><figcaption><p>An announcement bar made with a Marquee</p></figcaption></figure>

<figure><img src="../.gitbook/assets/marquee-type-and-logos.png" alt="A line of very large type with a star after it, running from one side of the screen to the other, and below it a row of logos that fade out at both sides"><figcaption><p>Large type and a strip of logos</p></figcaption></figure>

### Content elements

#### Heading

A title, optionally linked. In the builder it's named by its text.

* **Text**: *Heading* to start with.
* **Tag**: **Heading 1** to **Heading 6**, or **Paragraph**. **Heading 4** by default.
* **Link**: a URL for the heading to link to.
* **Color** (**Style** tab): **Normal** and **Hover**.

#### Text

* **Content**: the text. HTML and shortcodes are supported.
* **Auto Paragraphs**: turns line breaks into paragraphs.
* **Color** (**Style** tab).
* **Apply Link Style** (**Style** tab): links in the text take the site's [link style](../styling/link-styles.md).

#### Button

* **Label**: the button's text.
* **Link**, and **Open in New Tab** once a link is set.
* **Fill** (**Style** tab): **Solid** or **Outline**. An outline button draws its border and text in the **Background** color.
* **Size**: **Small**, **Default**, **Large** or **Extra large**. **Default** takes the size of the place it sits in, so it's small in a header's top row.
* **Background** and **Text**: **Normal**, **Hover** and **Active** colors. **Text** shows for a **Solid** fill.
* **Icon**, then **Icon Alignment** (**Before the Label** or **After the Label**), **Icon Size** and **Icon Gap** once an icon is picked.

**Icon** opens the icon picker: a search field, suggested and recently used icons, the icon packs, **Custom** for an SVG from your Media Library, and **No icon**.

#### Image

* **Image**: click **Select Image** to pick one from the Media Library.
* **Image Size**: one of the site's image sizes, **Large** by default, or **Custom** with a **Custom Size** such as `600x400`.
* **Alignment** (per device): **Left**, **Center** or **Right**.

#### Search

A search form.

* **Display**: **Field** keeps the search field visible. **Icon** shows it on click.
* **Placeholder**: the text in the empty field.
* **Show Icon**: the icon inside the field, for **Field**.
* **Field Position**: **Before the Icon** or **After the Icon**, the side the field opens on.
* **Field** section (**Style** tab): **Field Width**, **Padding**, **Background**, **Text**, **Placeholder Color**, **Border Width**, **Border Color**, **Radius** and **Shadow**.
* **Icon** section (**Style** tab): **Icon**, **Icon Size**, **Icon Gap** and **Icon Color**.

#### Date

Today's date.

* **Date or Time Format**: a PHP date format, such as `F j, Y`. Empty, it uses the site's date format from **Settings** -> **General**.
* **Color** (**Style** tab).

#### Payment Icons

The cards and payment methods your store accepts. It works with or without WooCommerce, and is for display only: the methods customers can pay with are set in **WooCommerce** -> **Settings** -> **Payments**.

It starts with Visa, Mastercard, American Express, PayPal, Apple Pay and Google Pay. Each one is a **Payment Icon** inside it, which you can drag, hide, duplicate or remove. Click **+** on its title bar to add another.

* **Layout**: **Row** (the default), **Grid**, **Overlap** or **Framed**, a border with the title set into its line.
* **Columns**, for **Grid**: 6, and 4 on phones.
* **Alignment**: **Start**, **Center** or **End**.
* **Title**: a line such as *Guaranteed safe checkout*. **Position** puts it **Above** or **Beside** the icons.
* **Style** (**Style** tab): **Card**, or **Plain** for the logos alone. On a dark background use **Card**, since dark logos such as Visa are hard to read in **Plain**.
* **Colors**: **Original**, **Grayscale** or **Color on Hover**.
* **Size**, **Gap**, **Overlap (%)**, **Radius**, **Background** and **Border Color**, each shown for the layouts it applies to.
* **Typography** and **Color**, for the title.

Each **Payment Icon** has an **Icon**, one of 26 logos or **Custom Image** for your own, and a **Label**, shown on hover and read by screen readers. For a custom image, turn on **Fill Card** when the image already looks like a card.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Footer -> Global Footer, add Payment Icons to a column and leave its six default icons. Show: the element open in the dock with its Payment Icon children, and the row of card logos in the footer preview above. Caption: "Payment Icons in a footer".
{% endhint %}

### Elements with a page of their own

| Element | What it shows | Its page |
| --- | --- | --- |
| **Menu** | A navigation menu, in any layout | [Menu](../general/header/header-layout/menu.md) |
| **Logo**, **Menu Trigger** | The site's logo, and the button that opens a menu panel | [Header Elements](../general/header/header-layout/elements.md) |
| **Language Switcher** | Links to the page in each of the site's languages | [Adding a Language Switcher](../translation/adding-a-language-switcher.md) |
| **Dark Mode** | The switch between the site's light and dark colors | [Dark Mode](../styling/dark-mode.md) |
| **Breadcrumb** | The trail of links from the home page to the current page | [Breadcrumbs](../other/breadcrumbs.md) |
| **Social Icons** | One of your social icons groups | [Social Icons](../other/social-icons.md) |
| **Section** | A Section template part, printed in place | [Inserting a Section](../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md) |
| **Widget Area** | The widgets of one of the site's widget areas | [Widget Areas](../general/sidebars/widget-areas.md) |
| **Overlay** | A **Layer** of elements over its **Content**, usually a title over the card's image | [Post Card](../post-types/blog/post-card.md) |

In the builder, a **Widget Area**, a **Section** and a **Social Icons** element are named by the area, section or group they show.

### Post elements

These show a post: each post in a card, or the page's own post in a single layout. Each goes in a card or layout once, except **Post Taxonomy** and **Post Custom Field**.

| Offered in | Elements |
| --- | --- |
| Cards and single layouts | **Post Image**, **Post Title**, **Post Excerpt**, **Post Date**, **Post Author**, **Post Taxonomy**, **Post Custom Field**, **Comment Count**, **Post Type** |
| Cards only | **Read More** |
| Single layouts only | **Post Content**, **Post Comments**, **Comment Form**, **Share Buttons**, **Author Info**, **Post Navigation**, **Related Posts** |
| Where the post type has the feature on | **Like Button** ([Post Likes](../post-types/post-features/post-likes.md)), and the featured video or slider inside **Post Image** ([Featured Video and Slider](../post-types/post-features/featured-video-and-slider.md)) |

**Post Title** is also offered in the store's Cart, Checkout and My Account layouts, where it prints the page's title. The elements' options are on [Post Card](../post-types/blog/post-card.md) and [Single Page](../post-types/blog/single-page.md).

### Archive elements

**Archive Title**, **Archive Description** and **Posts Loop**, with its fixed parts **Query**, **Pagination** and **No Posts**, are offered in the archive layouts of the blog, custom post types and the search page, which calls the first two **Search Title** and **Search Summary**. See [Archive Page](../post-types/blog/archive-page.md). **Taxonomy Filter** is offered where the post type has a taxonomy to filter by. See [Taxonomy Filter](../post-types/post-features/taxonomy-filter.md).

### Shop elements

The store's page layouts offer the general elements too.

| Layout | Its elements | Their options |
| --- | --- | --- |
| Header, footer and menu panels | My Account, Cart Totals, Cart, Wishlist, Compare | [Header Elements](../general/header/header-layout/elements.md) |
| Grid and List product cards | Title, Image, Price, Add to Cart, Buy Now, Sale Badge, Description, Category, Brand, Attribute, Wishlist, Compare, Swatches, Swap on Hover, Hover Block | [Product Card Elements](../post-types/woocommerce/product-catalog/product-card-elements.md) |
| Category Card | Category Image, Category Name, Product Count, Category Description, Category Button | [Category Card](../post-types/woocommerce/product-catalog/category-card.md) |
| Product Catalog | Page Title, Archive Description, Notices, Free Shipping Bar, Results Count, Sorting Dropdown, Columns Switcher, Filters, Active Filters, Filters Toggle, Product Categories, Products Loop, WooCommerce Hook | [Product Catalog](../post-types/woocommerce/product-catalog/README.md) and [Product Filters](../post-types/woocommerce/product-catalog/product-filters.md) |
| Product Page | Notices, Free Shipping Bar, Product Gallery, Product Title, Product Navigation, Product Rating, Short Description, Product Price, Size Guide, Add to Cart, Wishlist, Compare, Brand, Product Meta, Product Share, Product Details, Product Description, Product Attributes, Product Reviews, Upsells, Related Products, Wishlist Products, WooCommerce Hook | [Product Page Elements](../post-types/woocommerce/product-page-elements.md) and [Product Gallery](../post-types/woocommerce/product-gallery.md) |
| Cart Page | Post Title, Cart Items Message, Checkout Steps, Notices, Free Shipping Bar, Cart Table, Cart Totals, Cross-sells, Wishlist Products, WooCommerce Hook | [Cart](../post-types/woocommerce/cart.md) |
| Empty Cart Page | Post Title, Notices, Free Shipping Bar, Empty Cart Message, Return to Shop, Wishlist Products, WooCommerce Hook | [Cart](../post-types/woocommerce/cart.md) |
| Checkout Page | Post Title, Cart Items Message, Checkout Steps, Notices, Free Shipping Bar, Login Toggle, Login Form, Checkout Form, Billing Details, Shipping Details, Order Review, WooCommerce Hook | [Checkout](../post-types/woocommerce/checkout.md) |
| Login/Register Page | Post Title, Notices, Login/Register Form | [My Account](../post-types/woocommerce/my-account.md) |
| Account Page | Post Title, Notices, Free Shipping Bar, Account Navigation, Account Content, Wishlist Products | [My Account](../post-types/woocommerce/my-account.md) |
| Thank You Page | Post Title, Checkout Steps, Notices, Order Received, Order Overview, Order Details, WooCommerce Hook | [My Account](../post-types/woocommerce/my-account.md) |

Two Product Page elements print what the **Product Details** tabs hold, outside the tabs:

* **Product Description**: the product's description. See [Product Page Elements](../post-types/woocommerce/product-page-elements.md).
* **Product Attributes**: the product's attributes, weight and dimensions. See [Product Page Elements](../post-types/woocommerce/product-page-elements.md).

**Buy Now**, **Wishlist**, **Compare** and **Swatches** are grayed out until their feature is on. See [General Settings](../post-types/woocommerce/general-settings/README.md).

### Social elements

The **Social** group holds one element per network. It's offered only where you list networks: your [Social Icons](../other/social-icons.md) groups, and **Share Networks**.

The settings every element shares, from **Margin** to **Custom CSS**, come next:

{% content-ref url="element-settings.md" %}
[element-settings.md](element-settings.md)
{% endcontent-ref %}
