---
description: >-
  The thirteen blocks Kalium adds to the WordPress block editor, with the settings
  of Social Icons, Before/After, Carousel, Marquee, Overlay, Auto Type and Product
  Card.
---

# The WordPress Block Editor

The block editor is part of WordPress and opens when you create a page or a post. Kalium adds thirteen blocks to its inserter, in a category named **Kalium**.

<figure><img src="../../.gitbook/assets/block-editor-kalium-blocks.png" alt="The block inserter on the Kalium category, showing Posts List, Taxonomy Filter, Portfolio Items, Content Section, Social Icons, Before/After and Carousel"><figcaption><p>Block inserter -> Kalium</p></figcaption></figure>

To add one, click the block inserter (the **+** button) and scroll to the **Kalium** category, or search for the block's name.

| Block | What it shows | Offered |
| --- | --- | --- |
| **Posts List** | Blog posts, products or posts of any other type, as a grid or a carousel. See [Posts List](posts-list.md) | Always |
| **Taxonomy Filter** | Links that narrow a Posts List to a category, a tag or another term. See [Taxonomy Filter Block](taxonomy-filter-block.md) | Always |
| **Portfolio Items** | A grid of portfolio items. See [Creating a Portfolio Page](../../post-types/portfolio/creating-a-portfolio-page.md) | While **Portfolio Extension** is on, in **Kalium** -> **Settings** -> **Portfolio** |
| **Content Section** | A Section template part. See [Inserting a Section](../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md) | While **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts** |
| **Social Icons** | One of your social icons groups | Always |
| **Before/After** | Two images in one frame, split by a divider the visitor drags | Always |
| **Carousel** | Slides that visitors swipe or step through, each holding any blocks | Always |
| **Marquee** | Text, images and logos that move sideways in an endless loop | Always |
| **Overlay** | Text, buttons or links over an image or a video, shown on hover or always | Always |
| **Auto Type** | A line of text with a part that types itself, phrase after phrase | Always |
| **Map** | Places on Google Maps or OpenStreetMap, with pins and popups. See [Map](map.md) | Always |
| **Wishlist** | The products a visitor saved. See [Wishlist](../../post-types/woocommerce/general-settings/wishlist.md) | While WooCommerce is active |
| **Product Card** | Your store's product card | Inside the **Product Template** of WooCommerce's **Product Collection** block |

Kalium's blocks store their settings and print their content when the page loads. Publish a post and every **Posts List** that it matches shows it. Edit a section or a social icons group and every block that shows it follows.

The category takes the theme's name, so a white-labeled site shows the name set in **White Label**.

### The Blog Posts block

[Posts List](posts-list.md) took its place in the inserter: it shows blog posts too, and has pagination and filters. The **Blog Posts** blocks already on your pages keep working, with their settings in the sidebar. To turn one into a Posts List, click its icon on the toolbar and choose **Posts List** under **Transform to**.

### The Social Icons block

The icons of one group from **Appearance** -> **Customize** -> **General** -> **Social Icons**. See [Social Icons](../social-icons.md).

**Settings** tab:

* **Group** (**Global Social Icons** by default) and **Display**: **Icon** (the default), **Label** or **Both**.
* **Open in New Tab** (on by default) and **Nofollow**.

**Styles** tab:

* **Icons** panel: **Gap**, and **Icon Size** while the icon shows.
* **Shape** panel, while the icon shows: **Shape** (**None**, **Circle** or **Square**), **Radius** for a **Square**, and **Padding** and **Fill** (**Solid** or **Outline**) for a shaped icon.
* **Color** panel: **Color** and **Hover Color**, **Label Color** and **Label Hover Color** while labels show, and **Shape Color** and **Shape Hover Color** for a shaped icon. **Brand Color**, and **Shape Brand Color** for a shaped icon, use each network's own color in the states you pick: **None**, **Normal**, **Hover** or **Both**.

<figure><img src="../../.gitbook/assets/block-editor-social-icons-styles.png" alt="A Social Icons block's settings on the Styles tab, showing the Icons, Shape and Color panels"><figcaption><p>Social Icons -> Styles</p></figcaption></figure>

When the group has no icons, the editor says so and the page shows nothing.

### The Before/After block

The Before image shows on the left and the After image on the right. Visitors drag the handle, click the images to glide the divider there, or move it with the keyboard.

1. Add a **Before/After** block.
2. In the **Before** slot, click **Upload** or **Media Library**, or drop an image on it.
3. Do the same in the **After** slot.
4. Save the page.

Pick or drop two images at once and they fill both sides, the first one Before. On the toolbar, **Replace Before** and **Replace After** change one image, and **Swap Images** trades the two with their labels. The page shows nothing until both images are set.

{% hint style="warning" %}
Screenshot needed: a Before/After block with both images set and the block selected, the divider near the middle. Show: the block with its handle and the Before and After labels, the toolbar with Replace Before, Replace After and Swap Images, and the Settings panel. Caption: "The Before/After block".
{% endhint %}

**Settings** tab:

* **Before Label** and **After Label**: text over each side. Empty, no label shows.
* **Start Position**: where the divider rests when the page loads, in percent from the left, 50 by default. Dragging the divider in the editor sets it too.
* **Image Size**: **Thumbnail**, **Medium**, **Large** (the default), **Full Size**, or **Custom** with a **Width** and a **Height** both images are cropped to.
* **Aspect Ratio**: **Original** (the default) keeps the After image's shape. A ratio, or **Custom**, sets the frame's shape, and both images are cropped to fill it.

**Styles** tab:

* **Color** panel: **Handle Color**, **Handle Hover Color**, **Arrow Color** and **Arrow Hover Color**. A hover color left empty takes the normal one.
* **Separator** panel: **Width**, 0 to 10, draws a line down the divider in the handle's color. 0, the default, draws none.

To turn images into a comparison, select two **Image** blocks, or a **Gallery** of two images, and choose **Before/After** in the **Transform** menu. The captions become the labels. A portfolio item's **Project Gallery** has the same comparison as its **Comparison Images** item. See [Project Gallery](../../post-types/portfolio/creating-a-portfolio-item/project-gallery.md).

### The Carousel block

A row of **Slides**, each holding any blocks, that visitors swipe, drag or step through with arrows and pagination.

When you add a **Carousel**, it asks how to start:

| Start | What it adds |
| --- | --- |
| **Images** | Opens the media library. Each image you pick becomes a slide, one at a time, with arrows and dots over them |
| **Cards** | Three slides of an image, a heading and a text, three in view, with arrows below |
| **Quotes** | Three centered quotes, one at a time, the height adapting, with arrows and dots below |
| **Logos** | Six logos, five in view (three on a tablet, two on a phone), playing on their own in a loop, without arrows |

**Skip** starts with no slides. Every setting of a start can be changed afterward.

{% hint style="warning" %}
Screenshot needed: add a Carousel block to an empty page and stop at the start picker. Show: the block's placeholder with the Images, Cards, Quotes and Logos choices and Skip. Caption: "Choose how the carousel starts".
{% endhint %}

To add slides, click **Add Slide** or **Add Images** on the toolbar, or the add button at the end of the row. A slide's own settings take a color, a background, padding, a border, a shadow and a minimum height. In the editor the slides scroll sideways. Auto play, loop and fade run only on the page.

**Slides** panel:

* **Slides to Show** (per device): 1 to 8, 1 by default. A tablet left unset shows up to 2 and a phone 1.
* **Gap** (per device): the space between slides in pixels, 30 by default. Hidden for a fading carousel.
* **Show Part of the Next Slide**: a quarter of the next slide shows at the edge. Off by default.
* **Adapt Height to the Slide**: the carousel takes the height of the slide in view. Off by default, and shown while one slide shows at a time on every device.

**Navigation** panel:

* **Arrows**: on by default.
* **Pagination**: **None** (the default), **Dots**, **Numbers** or **Progress Bar**.
* **Position**: **Over the Slides** (the default), **Beside** or **Below**. **Beside** is offered while **Arrows** is on, and shows as **Below** on a phone.
* **Show on Hover**, for **Over the Slides**: the arrows and pagination show only while the pointer is over the carousel. On a touch screen they always show.

**Motion** panel:

* **Auto Play**: off by default. On, **Seconds per Slide** sets how long each slide shows, 5 to start with. It pauses while the pointer is over the carousel, and stays off for visitors who ask their device for less motion.
* **Loop**: off by default. With too few slides, or with a video, the carousel rewinds instead.
* **Transition**: **Slide** (the default) or **Fade**, while one slide shows at a time on every device.
* **Move By**: **One Slide** (the default) or **All in View**, while more than one slide is in view.

The **Styles** tab's **Arrows and Pagination** panel holds **Color**, and for the arrows **Hover Color**, **Arrow Background**, **Arrow Hover Background** and **Arrow Size**. **Carousel Label**, in the **Advanced** panel, names the carousel for screen readers. The toolbar's vertical alignment sets where shorter slides sit, **Stretch** by default.

With every slide in view, the arrows and pagination hide. A video or audio in a slide stops when its slide leaves.

To turn blocks into a carousel, choose **Carousel** in the **Transform** menu of a **Gallery**, for a slide per image, or of any selected blocks, for a slide per block.

### The Marquee block

Blocks that move sideways in an endless loop: an announcement, a line of large type or a strip of logos. It is the builder's [Marquee element](../../builder/elements.md#marquee) for your pages and posts.

1. Add a **Marquee** block and write the first text.
2. Press Enter and write the next one, or use the **+** at the end of the row to add a **Heading**, **Image**, **Buttons**, **Icon**, **Site Logo**, **Site Title**, **Social Icons** or a **Group**.
3. Select the marquee and click **Play** on the toolbar to see it move. **Stop**, or selecting another block, ends it.
4. Save the page.

Add each item once: the marquee repeats them to fill its width. In the editor the row stands still and scrolls sideways.

<figure><img src="../../.gitbook/assets/marquee-block.png" alt="A Marquee block with Free shipping, New arrivals and Easy returns, an orange star after each, the block toolbar with Play, and the Gap, On Hover, Fade Edges and Separator settings in the sidebar"><figcaption><p>A Marquee block with a star as its separator</p></figcaption></figure>

**Marquee** panel:

* **Direction**: **Left** (the default) or **Right**.
* **Speed**: pixels per second, 50 by default.
* **Gap** (per device): the space between items in pixels, 40 by default.
* **On Hover**: **Pause** (the default), **Slow Down** or **Keep Moving**.
* **Fade Edges** (per device): the width over which items fade out at both sides, over any background. Off by default.
* **Separator**: an icon after every item. None by default.

The toolbar's vertical alignment sets where shorter items sit, centered by default. The **Styles** tab has the marquee's color, typography, spacing and border settings and, once an icon is picked, a **Separator** panel with its **Color** and **Size**. Empty, they follow the marquee's text.

A **Heading** keeps the size and color your theme gives headings. Use a **Paragraph** for text that follows the marquee's own.

For a marquee as wide as the screen, set the block's alignment to **Full width**. To turn blocks into a marquee, choose **Marquee** in the **Transform** menu of a **Gallery**, for an item per image, or of several selected blocks.

A marquee stands still for visitors whose device asks for less motion, and they can scroll it by hand.

### The Overlay block

Blocks laid over other blocks, shown on hover or always: a caption or social links over a photo, a linked category tile, text over a video, a team member's card. For text on a background that is always visible, use WordPress's own **Cover**.

An Overlay has two parts. **Content** is what lies below, such as an image, and **Layer** is what lies over it. Both take any blocks.

1. Add an **Overlay** block and choose its image.
2. Click **Layer** on the toolbar and write the title and the text, or add other blocks.
3. Select the Overlay and click **Play** on the toolbar to see it as a visitor does.
4. Save the page.

The Layer stays open while you work in it, and steps aside while you work on the Content. **Content** and **Layer** on the toolbar go from one to the other. With nothing in the Overlay selected, point at it to see the effect.

<figure><img src="../../.gitbook/assets/overlay-block.jpg" alt="An Overlay block with a picture of a red building, its Layer selected and open over it with the title Red Wall, the block toolbar with the position, Link, Content and Layer, and the Layer settings in the sidebar"><figcaption><p>An Overlay with its Layer open</p></figcaption></figure>

Select the Overlay for the **Overlay** panel:

* **Show Layer**: **On Hover** (the default), **Always** or **Until Hover**, which hides it while the pointer is over the Overlay.
* **Animation**: **Fade** by default, with eleven others, **None** among them.
* **Duration**: in milliseconds.
* **Stagger**: the Layer's blocks come in one after another. Off by default.
* **Content Effect**: **Zoom In**, **Zoom Out**, **Grayscale** or **Blur**, for the images and videos of the Content on hover. **None** by default.
* **Aspect Ratio**: **Original** (the default) keeps the image's own shape. A ratio, or **Custom**, sets the Overlay's shape, and the image fills it.

**Animation** and **Stagger** hide while the Layer always shows.

Select the **Layer** for the rest:

* On the toolbar, the position of its blocks, centered by default, and **Link**, which makes the whole Layer a link. Links inside it keep their own click. In a **Query Loop**, turn on **Link to the post**.
* **Space Between**: the first block goes to the top and the last to the bottom.
* **Inset** (per device): the space between the Layer and the edges of the Overlay.
* **Backdrop Blur**: blurs the image behind the Layer, 0 to 50.
* The **Styles** tab has its colors, padding, block spacing, border and shadow. The background is dark with white text until you set your own, which can be a gradient.

To turn blocks into an Overlay, choose **Overlay** in the **Transform** menu of an **Image**, whose caption moves to the Layer, of a **Cover** with an image or a video, or of any selected blocks. **Ungroup** brings the plain blocks back.

* A name that should always be visible goes under the Overlay, as a normal block.
* On a touch screen the first tap shows the Layer and the next one follows a link.
* With more text than the image has room for, the Overlay grows and the image fills it.
* In a synced pattern each copy can have its own texts and image. The link of the whole Layer is the same in all of them.
* In a panel of **Expanding Panels**, hovering shows the Layer only when the whole Layer is a link. Without one, set **Show Layer** to **Always**.
* Visitors who ask their device for less motion see the Layer fade in and out.

### The Auto Type block

A line of text with a part that types itself, deletes itself and types the next phrase: "We design websites for you", then "online shops", then "brands". You write the sentence in the page as it should read, and the marked part is the one that types.

1. Add an **Auto Type** block and write the text that comes first.
2. Press Enter and write the first phrase. Press Enter again for each further phrase, or paste several lines at once and each becomes a phrase.
3. Press Enter in an empty phrase, or click after the phrase, and write the rest of the sentence.
4. Click **Play** on the toolbar to see it type. **Stop**, or any edit, brings you back to writing.
5. Save the page.

The text before or after the phrases can stay empty. The list under the line shows every phrase. Click one to edit it in the line, drag its handle to sort, or focus the handle and press the up and down arrow keys. **Add Phrase** adds one at the end.

<figure><img src="../../.gitbook/assets/auto-type-writing.png" alt="An Auto Type line reading We design online shops for you, with online shops marked, the list of its three phrases under it and the block toolbar with Type This and Play"><figcaption><p>Writing an Auto Type line</p></figcaption></figure>

Already have the sentence? A **Paragraph** or a **Heading** turns into an Auto Type through **Transform to** on its toolbar. Then select the words that should type and click **Type This**: they become the first phrase. An Auto Type turns back into a **Paragraph** or a **Heading** the same way, with the first phrase only.

**Animation** panel:

* **Typing Speed** and **Deleting Speed**: characters per second, 15 and 30 by default. A higher number is faster.
* **Pause After Phrase**: how many seconds a finished phrase stays, 2 by default.
* **Start Delay**: seconds before the first phrase, 0 by default.
* **Change Phrases With**: **Delete** (the default) or **Fade**.
* **Loop**: on by default. **Number of Loops** ends it on the last phrase after that many rounds. Empty, it never ends.
* **Random Order**: off by default.
* **Start With**: **Typing** (the default), or **First Phrase**, which is there when the page opens, waits, and is then deleted.

**Cursor** panel:

* **Style**: **Line** (the default), **Block**, **Underscore**, **Custom** with a **Character** of your own, or **None**.
* **Hide When Finished**, for a line that ends: off by default.

The toolbar picks the HTML element, **Heading 2** by default, and the alignment. In the **Styles** tab the whole line has the color, typography, spacing and border settings of a heading. The **Typed Text** panel gives the typing part a **Color**, **Highlight Color**, **Font**, **Appearance** and **Decoration** of its own, and the **Cursor** panel a **Color**. Empty, the cursor follows the typed text. **Font** shows when WordPress knows a font, such as one added in its Font Library.

<figure><img src="../../.gitbook/assets/auto-type-styles.png" alt="The Auto Type line with its phrase in blue italic, beside the Typed Text and Cursor panels of the Styles tab"><figcaption><p>Auto Type -> Styles</p></figcaption></figure>

* Phrases take bold, italic and other formats, but no links. The text around them takes links too.
* The content below stays in place while phrases change length: the line keeps the height of the tallest one.
* It types while it is on the screen. Screen readers hear the sentence once, with every phrase in it.
* Visitors who ask their device for less motion see the first phrase standing still, without a cursor.

WPBakery's **Auto Type** element is separate, and its text is not converted. See [WPBakery](wpbakery.md).

### The Product Card block

WooCommerce's **Product Collection** block shows products with WooCommerce's own title, price and button. Put a **Product Card** in it and they show in the card you designed in **WooCommerce** -> **Product Catalog** -> **Grid Product Card**.

1. Add a **Product Collection** block, or select the one on the page.
2. Open **List View** and select **Product Template** inside it.
3. Remove the blocks it holds: the image, title, price and button.
4. Click the **+** button inside **Product Template** and add **Product Card**.
5. Save the page.

{% hint style="warning" %}
Screenshot needed: a page with a Product Collection block whose Product Template holds only Product Card, List View open. Show: List View with Product Collection, Product Template and Product Card nested, and the products in Kalium's card in the editor. Caption: "Product Card inside a Product Collection".
{% endhint %}

The block has no settings of its own: change the card in the Customizer and each collection follows. The collection keeps its settings, such as which products it lists, its columns and its pagination. With **Product Card** inside, the next page of products loads with the whole page. See [Product Card](../../post-types/woocommerce/product-catalog/product-card.md).

### Around the blocks

* Colors: the editor's palette lists your **Colors** style tokens, named **Theme Color 1** and on, and the heading colors you changed in [Colors](../../styling/colors.md).
* WordPress's own **Group** and **Cover** blocks have a **Row Separators** panel, for a shape on their top or bottom edge. See [Row Separators](../../builder/row-separators.md).
* Template parts open in the block editor, so a section, header, footer, popup or page needs no extra plugin. See [What are Template Parts?](../../template-parts/what-are-template-parts.md).
* A page built with Elementor or WPBakery stays there. Moving it to the block editor means building it again.

What one page sets for itself, such as its header or its container width, is in the editor's Kalium sidebar:

{% content-ref url="../kalium-sidebar.md" %}
[kalium-sidebar.md](../kalium-sidebar.md)
{% endcontent-ref %}
