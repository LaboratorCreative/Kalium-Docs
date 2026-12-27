---
description: Set the cards, grid, filters, heading and pagination of your project listings.
---

# Portfolio Page

**Portfolio Page** in the Customizer sets how your projects are listed: the cards, the grid, the filters, the heading and the pagination. It applies to the portfolio archive and to every page that lists projects, unless that page changes a setting for itself (see [Creating a Portfolio Page](creating-a-portfolio-page.md)).

Go to **Appearance** -> **Customize** -> **Portfolio** -> **Portfolio Page**. The screen has a **General** and a **Style** tab. Where a toggle has an arrow beside it, the arrow opens that feature's own settings. Nothing goes live until you click **Publish**, so try things.

<figure><img src="../../.gitbook/assets/portfolio-page-general-tab.png" alt="The Customizer on Portfolio Page, General tab, with the portfolio preview beside it"><figcaption><p>Portfolio -> Portfolio Page</p></figcaption></figure>

A post type you added under [Portfolio Post Types](portfolio-post-types.md) has its own copy of these settings, in a Customizer section named after it.

### Layout

How each card shows the project's title:

<figure><img src="../../.gitbook/assets/Portfolio Page - Layout.jpg" alt="" width="325"><figcaption></figcaption></figure>

{% tabs %}
{% tab title="Type 1" %}
The title and subtitle sit below the image.

<figure><img src="../../.gitbook/assets/Portfolio Page - Layout Type 1.jpg" alt="" width="375"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Type 2" %}
The title and subtitle show on top of the image when the visitor hovers over it.

<figure><img src="../../.gitbook/assets/Portfolio Page - Layout Type 2.jpg" alt="" width="375"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

### Grid Options

<figure><img src="../../.gitbook/assets/portfolio-page-grid-options.png" alt="The Grid Options group of Portfolio Page, with Items per Page, Columns, Columns Gap and its style token toggle, and Layout Mode"><figcaption><p>Portfolio Page -> Grid Options</p></figcaption></figure>

* **Items per Page:** How many projects load per page. It starts at 12. Set it to `-1` to show all projects.
* **Columns:** Projects per row, set per device. It starts at 4 on desktop, 2 on tablet and 1 on mobile.
* **Columns Gap:** The space between projects, per device. It starts at 30px. The toggle beside the label makes it follow a [style token](../../styling/style-tokens/README.md) instead.
* **Layout Mode:** **Masonry** or **Fit Rows**.

{% tabs %}
{% tab title="Masonry" %}
Projects pack together in columns, so images of different heights leave no gaps.

<figure><img src="../../.gitbook/assets/Portfolio Page - Layout - Masonry.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Fit Rows" %}
Projects line up in rows, and each row starts below the tallest card of the row above.

<figure><img src="../../.gitbook/assets/Portfolio Page - Layout - Fit Rows.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

### Card Options

<figure><img src="../../.gitbook/assets/Portfolio Page - Card Options.jpg" alt="" width="336"><figcaption></figcaption></figure>

#### Featured Image

The card's image and its hover layer, on a screen with its own **General** and **Style** tabs.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../.gitbook/assets/portfolio-page-featured-image-general.png" alt="Portfolio Page -> Featured Image on the General tab, with Hover Overlay, Offset and its style token toggle, Icon, Eye Icon, Image Size and Aspect Ratio"><figcaption><p>Portfolio Page -> Featured Image -> General</p></figcaption></figure>

* **Hover Overlay:** The colored layer shown on hover. On by default. On layout **Type 2** the title, the subtitle and the like button sit on this layer, so turning it off leaves the image alone on the card.
* **Offset:** The distance between the overlay and the edges of the image, per device. It can take a style token.
* **Icon:** The icon in the middle of the overlay: **None**, **Eye Icon** (the default) or **Custom Icon**. Shown for layout **Type 1**.
* **Eye Icon:** **Static** or **Animated**, when Icon is **Eye Icon**.
* **Custom Icon** and **Icon Width:** Your own image and its width, when Icon is **Custom Icon**.

<figure><img src="../../.gitbook/assets/Portfolio Page - Card Options - Hover Overlay Custom Icon.jpg" alt="" width="331"><figcaption></figcaption></figure>

* **Image Size:** A registered image size, or a custom size.
* **Aspect Ratio:** A predefined ratio, or a custom one.

<figure><img src="../../.gitbook/assets/Portfolio Page - Card Options - Featured Image Size.jpg" alt="" width="329"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../.gitbook/assets/portfolio-page-featured-image-style.png" alt="Portfolio Page -> Featured Image on the Style tab, with Border Radius and its style token toggle, Hover Overlay Background, Background Color and Text Color"><figcaption><p>Portfolio Page -> Featured Image -> Style</p></figcaption></figure>

* **Border Radius:** How rounded the image corners are, per device. It can take a style token.
* **Hover Overlay**
  * **Background:** **Color**, or **Dominant Color**, the main color of what each image shows, without a plain backdrop.
  * **Background Color:** The overlay color, when Background is **Color**.
  * **Color Opacity:** The opacity of the dominant color, when Background is **Dominant Color**.
  * **Text Color:** **Auto**, or **Custom Color** with a **Custom Text Color** field.
{% endtab %}
{% endtabs %}

#### Like Feature

Lets visitors like a project. On by default. The like button, with its count, shows in three places:

* On the cards of layout **Type 2**. A **Type 1** card has no like button.
* On the project's page, beside the share links.
* In the lightbox, for projects of the Lightbox item type.

The arrow opens two options:

* **Icon**: **Heart**, **Thumb** or **Star**.
* **Animation**: what plays when a visitor likes a project. **Sparkles** (the default), **Ring**, **Confetti**, **Floating Icons**, **Heartbeat** or **None**.

<figure><img src="../../.gitbook/assets/Portfolio Page - Card Options - Like Icon.jpg" alt="" width="327"><figcaption></figcaption></figure>

{% hint style="warning" %}
Screenshot needed: open a portfolio listing on the site with Layout set to Type 2 and Like Feature on, and hover a card. Show: one card with its overlay, title, subtitle and the like button with its count. Crop to two or three cards. Caption: "The like button on a Type 2 card".
{% endhint %}

Other post types can have likes too. See [Post Likes](../post-features/post-likes.md).

#### Subtitle

Shows a line of text under the title of each card. It's on by default.

<figure><img src="../../.gitbook/assets/Portfolio Page - Card Options - Subtitle.jpg" alt="" width="324"><figcaption></figcaption></figure>

* **Subtitle Content:** What the line shows:
  * Categories
  * Parent Categories
  * Tags
  * Subtitle (the project's own **Sub Title** field)
* **Separator:** The text between categories or tags. It isn't used when Subtitle Content is **Subtitle**.

#### Reveal Effect

The animation projects play as they scroll into view:

* None
* Fade
* Slide and Fade (the default)
* Zoom In

Each animation also has a **(one by one)** variant, which animates the projects in sequence instead of together.

#### Content Alignment

Where the title and subtitle sit on the image: **Top Left**, **Top Right**, **Center**, **Bottom Left** (the default) or **Bottom Right**. Shown for layout **Type 2**.

### Page Elements

<figure><img src="../../.gitbook/assets/Portfolio Page - Page Elements.jpg" alt="" width="329"><figcaption></figcaption></figure>

#### Title & Description

The heading above the projects. On by default. Its settings are on a **General** and a **Style** tab.

<figure><img src="../../.gitbook/assets/Portfolio Page - Title and Description View.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/portfolio-page-title-description.png" alt="Portfolio Page -> Title & Description on the General tab, with Portfolio Title, Portfolio Description and Heading and Filter Layout"><figcaption><p>Portfolio Page -> Title & Description</p></figcaption></figure>

On the **General** tab:

* **Portfolio Title:** The heading text. It starts as "Portfolio".
* **Portfolio Description:** The text under the heading.
* **Heading and Filter Layout:** How the heading and the filters line up: **Align Left**, **Align Center** or **Space Between**.

<figure><img src="../../.gitbook/assets/Portfolio Page - Title and Description - Alignment 1.jpg" alt=""><figcaption><p>Align Left</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Portfolio Page - Title and Description - Alignment 2.jpg" alt=""><figcaption><p>Align Center</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Portfolio Page - Title and Description - Alignment 3.jpg" alt=""><figcaption><p>Space Between</p></figcaption></figure>

On the **Style** tab, **Typography** -> **Title** sets the heading's font, per device.

#### Filters

Filter links above the grid let visitors narrow the projects by category or tag, and the grid rearranges in place. **Filters** is a toggle, on by default, and its arrow opens the settings below.

<figure><img src="../../.gitbook/assets/Portfolio Page - Filters.jpg" alt="" width="321"><figcaption></figcaption></figure>

* **Filters:** The taxonomies to filter by. Tick one or both. Each one you tick shows its own row of links.

#### Show All

Adds a link before the filter terms that clears the selection. On by default. With two filter rows, it clears that row only. **Show All Text** sets its text, "All" by default.

<figure><img src="../../.gitbook/assets/Portfolio Page - Filters - Reset.jpg" alt="" width="326"><figcaption></figcaption></figure>

#### Show Count

Shows how many projects each term holds, beside its link.

<figure><img src="../../.gitbook/assets/Portfolio Page - Filters - Count.jpg" alt="" width="330"><figcaption></figcaption></figure>

* **Style:** **Style 1** (inline text) or **Style 2** (superscript).
* **Before:** Text before the number, "(" by default.
* **After:** Text after the number, ")" by default.

#### Subcategories

On by default. When a visitor picks a category that has subcategories, the row switches to those subcategories.

#### Dynamic Heading

Changes the heading when a visitor picks a filter. Shown while **Title & Description** is on.

* Disable (the default)
* Change title: shows the term name.
* Change description: shows the term description.
* Change title and description

#### Link Format

How filter selections show in the browser's address bar:

* **None:** The address doesn't change. This is the default.
* **Hash (appended in the end of URL):** Adds the selection to the end of the address after a `#`.
* **Absolute Link:** Changes the address to the term's archive link.

With either of the last two, a visitor can copy the address and share the filtered list.

#### Default Category and Default Tag

The term selected when the page loads. Each taxonomy you tick under **Filters** gets its own setting, under a heading named after it (**Categories**, **Tags**).

<div><figure><img src="../../.gitbook/assets/Portfolio Page - Filters - Categories.jpg" alt="" width="326"><figcaption><p>Category options</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Portfolio Page - Filters - Tags.jpg" alt="" width="324"><figcaption><p>Tag options</p></figcaption></figure></div>

#### Filter Label

Text shown before a row of filters. Leave it empty to show no label. Each taxonomy has its own.

#### Full Width Container

Stretches the portfolio across the whole width of the window instead of the site's container.

<figure><img src="../../.gitbook/assets/Portfolio Page - Full Width Container.jpg" alt=""><figcaption><p>Full width portfolio container</p></figcaption></figure>

The arrow opens two more settings:

<figure><img src="../../.gitbook/assets/Portfolio Page - Full Width Container - Options.jpg" alt="" width="324"><figcaption></figcaption></figure>

* **Portfolio Heading:** **Container** keeps the heading at the normal width. **Full Width** stretches it too.
* **Stretch Items to the Edge:** Takes the side spacing off, so the projects touch the window edges. Set per device.

#### Pagination

How projects split across pages. Choose a **Type**:

* [**Numbers**](#numbers)
* [**Load More**](#load-more)

#### Numbers

Numbered page links.

<figure><img src="../../.gitbook/assets/blog-page-elements-pagination-type-numbers.jpg" alt="" width="333"><figcaption></figcaption></figure>

**Display Type**:

* **Numbers**: Page numbers only.
* **Numbers + Previous/Next**: Page numbers with Previous and Next links. This is the default.
* **Previous/Next**: Previous and Next links only.

#### Load More

A button that loads the next projects onto the same page.

<figure><img src="../../.gitbook/assets/blog-page-elements-pagination-type-load-more.jpg" alt="" width="335"><figcaption></figcaption></figure>

* **Infinite Scroll**: Loads more projects automatically as the visitor scrolls, without a click.
* **Loading Effect**: What shows while projects load, **Spinner** or **Pulsate**.

#### Alignment

Where the pagination sits, for both types:

<figure><img src="../../.gitbook/assets/blog-page-elements-pagination-alignment.jpg" alt="" width="332"><figcaption></figcaption></figure>

* **Left**
* **Center** (the default)
* **Right**
* **Space Between**: Spreads the links across the row. Shown for **Numbers** with a Display Type that includes Previous/Next.

#### Lightbox Type

Settings for projects of the [Lightbox](creating-a-portfolio-item/item-types.md#lightbox) item type, which open in a lightbox from the grid.

<figure><img src="../../.gitbook/assets/Portfolio Page - Lightbox Type.jpg" alt="" width="323"><figcaption></figcaption></figure>

* **Browse Mode:** **Single** or **Linked**. With **Linked**, the lightbox arrows move through all the projects shown in the list.
* **Link Format:** How an open lightbox shows in the address bar:
  * **None:** The address doesn't change.
  * **Hash (appended in the end of URL):** Adds the project to the end of the address after a `#`. This is the default.
  * **Absolute Link:** Changes the address to the project's own link.

### Style tab

The **Style** tab of Portfolio Page holds **Typography** for three parts of the listing, each with its own font, size and spacing per device:

* **Filters:** The filter links. Shown while **Filters** is on.
* **Card Title:** The project titles.
* **Card Subtitle:** The line under the titles. Shown while **Subtitle** is on.

<figure><img src="../../.gitbook/assets/portfolio-page-style-tab.png" alt="Portfolio Page on the Style tab, showing Typography with Filters, Card Title and Card Subtitle"><figcaption><p>Portfolio Page -> Style</p></figcaption></figure>

These fonts apply to this post type's listings only. The site-wide fonts are in [Typography](../../styling/typography.md).

Next, the pages your cards lead to:

{% content-ref url="project-page.md" %}
[project-page.md](project-page.md)
{% endcontent-ref %}
