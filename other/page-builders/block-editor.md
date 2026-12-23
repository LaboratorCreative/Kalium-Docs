---
description: >-
  The blocks Kalium adds to the WordPress block editor, among them Before/After
  and Carousel, and where to find the Kalium sidebar for per-page settings.
---

# The WordPress Block Editor

The block editor is part of WordPress, and it's what opens when you create a page or post. This page covers the blocks Kalium adds to it, how they update, the Kalium sidebar and template parts built with the block editor.

***

### Kalium's blocks

Kalium adds eight blocks to the inserter, in a category named **Kalium**.

1. Open a page in the block editor.
2. Click the block inserter (the **+** button).
3. Scroll to the **Kalium** category, or search for the block's name.
4. Click the block to add it.

<figure><img src="../../.gitbook/assets/block-editor-kalium-blocks.png" alt="The block inserter on the Kalium category, showing Blog Posts, Portfolio Items, Content Section, Social Icons, Before/After and Carousel"><figcaption><p>Block inserter -> Kalium</p></figcaption></figure>

**Blog Posts**\
A grid or a carousel of posts, each in a Blog Post Card. See [The Blog Posts block](#the-blog-posts-block) below.

**Portfolio Items**\
A grid of portfolio items, with the layout, column, heading, filter and pagination choices of a portfolio page. It's offered only while **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio**.

**Content Section**\
Places a template part of type **Section**. Pick the section in the block, or in its **Select Section** panel. Turn on **Check Conditions** to show it only where its Display Conditions match. **Edit Section** opens the section in a new tab. The block is offered only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**.

**Social Icons**\
One of your social icons groups, with the settings of the builder's **Social Icons** element. See [The Social Icons block](#the-social-icons-block) below.

**Before/After**\
Two images in one frame, split by a divider the visitor drags to compare them. See The Before/After block below.

**Carousel**\
Slides that visitors swipe or step through, each holding any blocks. See [The Carousel block](#the-carousel-block) below.

**Wishlist**\
The products a visitor saved to Kalium's wishlist, as a table, a list, a grid or a carousel. It's offered only while WooCommerce is active. See [Wishlist](../../post-types/woocommerce/general-settings/wishlist.md#the-wishlist-block).

**Product Card**\
Your store's product card, inside WooCommerce's **Product Collection** block. It's offered only there. See [The Product Card block](#the-product-card-block) below.

{% hint style="info" %}
The **Kalium** category takes the theme's name. On a white-labeled site, it carries the name set in **White Label**.
{% endhint %}

***

### The Blog Posts block

The block lists posts on any page, as a grid or a carousel. Each post shows in a Blog Post Card.

#### Layout

**Layout** panel:

* **View**: **Grid** or **Carousel**.
* **Card Template**: **Same as Blog Archive**, the built-in Post Card templates and your own. Cards are designed in **Appearance** -> **Customize** -> **Blog** -> **Archive Page** -> **Post Card**. See [Post Card](../../post-types/blog/post-card.md).
* **Columns** (per device), named **Slides to Show** for a carousel: from 1 to 6. A tablet left unset shows up to 2 and a phone 1.
* **Gap** (per device): the space between the cards in pixels, from 0 to 100. Hidden for a carousel that fades one slide into the next.
* **Masonry Mode**, for a grid with more than one column: cards of different heights pack into columns, with no empty space below the shorter ones.
* **Show Part of the Next Slide** and **Adapt Height to the Slide**, for a carousel.

#### Carousel

With **View** on **Carousel**, the cards are slides that visitors swipe, drag or step through. The block adds the **Navigation** and **Motion** panels, the **Arrows and Pagination** panel on the **Styles** tab and **Carousel Label** in the **Advanced** panel. They work as in [The Carousel block](#the-carousel-block), except that **Position** starts on **Below**, so the arrows don't cover the cards' images.

#### Query

**Query** panel:

* **Categories**, **Tags** and **Authors**: show only their posts.
* **Include Posts** and **Exclude Posts**: pick posts to show, or to leave out.
* **Posts Per Page**: from 1 to 100, **12** by default. At 100, **Show All Posts** lists every post.
* **Offset**: posts skipped from the start of the list.
* **Ignore Sticky Posts**: sticky posts keep their own place in the order.
* **Exclude Current Post**: leaves out the post the block shows on.
* **Order By** and **Sort Order**.

#### More Link

**More Link** panel:

* **Link**: puts a button below the posts, such as one to the blog page. Without a link there is no button.
* **Button Text**: the button reads **Show more** until you set a text.
* **Open in New Tab**.

**Button Text** and **Open in New Tab** show once **Link** is set.

The block also takes **Wide** and **Full** alignment, a background, a border, padding and a margin.

In the editor the posts are a preview: their links don't open, and a carousel's arrows don't respond there.

***

### The Social Icons block

The block shows the icons of one group from **Appearance** -> **Customize** -> **General** -> **Social Icons**.

**Settings** tab:

* **Content** panel: **Group** (**Global Social Icons** by default) and **Display**: **Icon** (the default), **Label** or **Both**.
* **Links** panel: **Open in New Tab** (on by default) and **Nofollow**.

**Styles** tab:

* **Icons** panel: **Gap**, and **Icon Size** while the icon shows.
* **Shape** panel, while the icon shows: **Shape** (**None**, **Circle** or **Square**), **Radius** for a **Square**, and **Padding** and **Fill** (**Solid** or **Outline**) for a shaped icon.
* **Color** panel: the pickers **Color** and **Hover Color**, **Label Color** and **Label Hover Color** while labels show, and **Shape Color** and **Shape Hover Color** for a shaped icon. Under them, **Brand Color**, and **Shape Brand Color** for a shaped icon, use each network's own color in the states you pick: **None**, **Normal**, **Hover** or **Both**.

**Reset all** in the **Color** panel's menu clears every picker.

When the group has no icons, the editor says so and the page shows nothing.

<figure><img src="../../.gitbook/assets/block-editor-social-icons-styles.png" alt="A Social Icons block's settings on the Styles tab, showing the Icons, Shape and Color panels"><figcaption><p>Social Icons -> Styles</p></figcaption></figure>

{% content-ref url="../social-icons.md" %}
[social-icons.md](../social-icons.md)
{% endcontent-ref %}

***

### The Before/After block

The block shows two images in one frame, the Before image on the left and the After image on the right, split by a divider with a round handle. Visitors drag the handle, click the images to glide the divider there, or move it with the keyboard.

#### Add the two images

1. Add a **Before/After** block.
2. In the **Before** slot, click **Upload**, **Media Library** or drop an image on it.
3. Do the same in the **After** slot.
4. Save the page.

Pick or drop two images at once and they fill both sides, the first one Before.

On the toolbar, **Replace Before** and **Replace After** change one image, and **Swap Images** trades the two images and their labels.

In the editor the divider drags as it does on the page, once the block is selected. Where you leave it is the **Start Position**.

#### Settings

**Settings** tab, **Settings** panel:

* **Before Label** and **After Label**: text shown over each side. Empty, no label shows.
* **Start Position**: where the divider rests when the page loads, in percent from the left. **50** by default.
* **Image Size**: **Thumbnail**, **Medium**, **Large** (the default), **Full Size** or **Custom**. **Custom** takes a **Width** and a **Height** that both images are cropped to.
* **Aspect Ratio**: **Original** (the default) keeps the After image's shape. Pick a ratio, such as **Square - 1:1** or **Wide - 16:9**, or **Custom** with a **Width** and a **Height**, to set the frame's shape. Both images are cropped to fill it.

**Styles** tab:

* **Color** panel: **Handle Color**, **Handle Hover Color**, **Arrow Color** and **Arrow Hover Color**. A hover color left empty takes the normal one.
* **Separator** panel: **Width**, from 0 to 10, draws a line down the divider in the handle's color. **0**, the default, draws none.

The block also takes **Wide** and **Full** alignment, and a margin.

The block shows nothing on the page until both images are set.

#### Turn images into a Before/After

Select two **Image** blocks, or a **Gallery** of two images, and choose **Before/After** in the block's **Transform** menu. The captions become the labels. A **Before/After** turns back into two **Image** blocks the same way, the labels becoming captions.

{% hint style="info" %}
A portfolio item's **Project Gallery** prints the same comparison as a **Comparison Images** item. See [Columned](../../post-types/portfolio/creating-a-portfolio-item/columned.md).
{% endhint %}

***

### The Carousel block

The block is a row of **Slides**, each holding any blocks, that visitors swipe, drag or step through with arrows and pagination.

#### Start a carousel

When you add a **Carousel**, it asks how to start:

| Start | What it adds |
| --- | --- |
| **Images** | Opens the media library. Each image you pick becomes a slide, one at a time, with arrows and dots over them |
| **Cards** | Three slides of an image, a heading and a text, three in view, with arrows below |
| **Quotes** | Three centered quotes, one at a time, the height adapting, with arrows and dots below |
| **Logos** | Six logos, five in view (three on a tablet, two on a phone), playing on their own in a loop, without arrows |

**Skip** starts with no slides. Every setting of a start can be changed afterward.

To add slides, click **Add Slide** or **Add Images** on the toolbar, or the add button at the end of the row. **Add Images** adds a slide per image and gives the new images the first image's crop and size. A slide holds any blocks, and its own settings take a color, a background, padding, a border, a shadow and a minimum height.

In the editor the slides scroll sideways, and the arrows and pagination scroll them. Auto play, loop and fade run only on the page.

#### Settings

**Slides** panel:

* **Slides to Show** (per device): from 1 to 8, **1** by default. A tablet left unset shows up to 2 and a phone 1.
* **Gap** (per device): the space between slides in pixels, **30** by default. Hidden for a fading carousel.
* **Show Part of the Next Slide**: off by default. A quarter of the next slide shows at the edge.
* **Adapt Height to the Slide**: off by default. The carousel takes the height of the slide in view. Shown while one slide shows at a time on every device.

**Navigation** panel:

* **Arrows**: on by default.
* **Pagination**: **None** (the default), **Dots**, **Numbers** or **Progress Bar**.
* **Position**: **Over the Slides** (the default), **Beside** or **Below**. **Beside** is offered while **Arrows** is on, and shows as **Below** on a phone.
* **Show on Hover**, for **Over the Slides**: the arrows and pagination show only while the pointer is over the carousel or the keyboard focus is in it. On a touch screen they always show.

**Motion** panel:

* **Auto Play**: off by default. On, **Seconds per Slide** sets how long each slide shows, 5 to start with.
* **Loop**: off by default. The carousel goes on from the first slide after the last. With too few slides, or with a video, it rewinds instead.
* **Transition**: **Slide** (the default) or **Fade**. Shown while one slide shows at a time on every device.
* **Move By**: **One Slide** (the default) or **All in View**. Shown while more than one slide is in view.

**Styles** tab, **Arrows and Pagination** panel: **Color**, and for the arrows **Hover Color**, **Arrow Background**, **Arrow Hover Background** and **Arrow Size**.

**Advanced** panel: **Carousel Label** names the carousel for screen readers.

The toolbar's vertical alignment sets where shorter slides sit, **Stretch** by default. It's hidden while **Adapt Height to the Slide** is on.

The block also takes **Wide** and **Full** alignment, an anchor and a margin.

#### On the page

* Auto play stops while the pointer is over the carousel or the keyboard focus is in it, and stays off for visitors who ask their device for less motion.
* A video or audio in a slide stops when its slide leaves.
* A slider inside a slide, such as a gallery, takes its own swipes.
* With every slide in view, the arrows and pagination hide.
* The arrows are buttons named **Previous slide** and **Next slide** for screen readers.

#### Turn blocks into a Carousel

Choose **Carousel** in the **Transform** menu of a **Gallery**, for a slide per image, or of any selected blocks, for a slide per block.

***

### The Product Card block

WooCommerce's **Product Collection** block shows products with WooCommerce's own title, price and button. Put a **Product Card** in it to show them in the card you designed in **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog** -> **Grid Product Card**.

1. Add a **Product Collection** block, or select the one on the page.
2. Open **List View** and select **Product Template** inside it.
3. Remove the blocks it holds: the image, title, price and button.
4. Click the **+** button inside **Product Template** and add **Product Card**.
5. Save the page.

Every product in the collection now shows in your card, in the editor too. The block has no settings of its own: change the card in the Customizer and each collection follows. See [Product Card](../../post-types/woocommerce/product-catalog/product-card.md).

The collection keeps its own settings, such as which products it lists, its columns and its pagination. With **Product Card** inside, the next page of products loads with the whole page.

***

### These blocks render live

Kalium's blocks store their settings, not their output. The page asks your site for the content each time it loads.

Publish a new portfolio item and it shows in every **Portfolio Items** block. Edit a section and every **Content Section** block that shows it changes too. Change a social icons group and every **Social Icons** block on it follows. You don't need to edit the pages again.

***

### Per-page settings: the Kalium sidebar

Settings that belong to one page, post or portfolio item, such as its container width, header, footer and custom CSS, are in the **Kalium** sidebar of the block editor. Open it from the editor's toolbar.

{% content-ref url="../kalium-sidebar.md" %}
[kalium-sidebar.md](../kalium-sidebar.md)
{% endcontent-ref %}

***

### Colors in the block editor

The block editor's color palette lists your **Colors** Style Tokens, named **Theme Color 1** and on, and the heading colors you changed in **Styling** -> **Colors**. See [Colors](../../styling/colors.md).

***

### Building template parts with the block editor

Template parts open in the block editor, so you can build a section, header, footer, popup or page with no extra plugin.

A **Snippet** template part uses the block editor too, with one locked code block in place of the usual canvas. That code block isn't in the inserter, and you can't add it to a page.

{% content-ref url="../../template-parts/creating-template-parts/" %}
[creating-template-parts](../../template-parts/creating-template-parts/)
{% endcontent-ref %}

***

### Using it with a page builder

You can mix builders across a site, as long as each page uses one. If a page was built with WPBakery or Elementor, keep editing it there. Moving it to the block editor means building it again.

***

### Common questions

<details>

<summary>I don't see a Kalium category in the inserter.</summary>

**Blog Posts**, **Social Icons**, **Before/After** and **Carousel** are always offered. If those are missing too, reload the editor. If only **Portfolio Items** or **Content Section** is missing, turn on its extension in **Kalium** -> **Settings**. **Wishlist** is offered only while WooCommerce is active, and **Product Card** only inside a Product Collection's **Product Template**.

</details>

<details>

<summary>A block shows "This block has encountered an error".</summary>

A caching or optimization plugin is often interfering with the editor. Clear your caches and reload.

</details>

<details>

<summary>The block looks different on the site than in the editor.</summary>

Check the page itself before you change anything. The editor shows a preview, and the theme's full styles apply only on the live page.

</details>
