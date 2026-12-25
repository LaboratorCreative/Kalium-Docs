---
description: >-
  Add, move, copy, hide and remove elements, set up rows and columns, start
  from a template, build a card and publish the layout.
---

# Building a Layout

A layout is rows of columns with elements in them. You add and arrange them in the builder, watch the preview, and click **Publish** when it looks right. If you haven't seen the builder's screen yet, start with [The Builder](README.md).

### How a layout is put together

* A row holds columns, side by side: up to 12 in a page layout, up to 6 in a header or footer row.
* A column holds elements, one under another. It takes any element except another column. To split a column, add a **Row** inside it.
* A **Group** holds elements directly, with no columns, stacked or side by side.
* A header has three fixed rows, **Top Row**, **Main Row** and **Bottom Row**. Every other layout lets you add, move and remove rows.
* In a page layout, a footer, a mega menu and the **Off-Canvas Top Menu**, a **Group** can also stand between the rows, in place of a row with one column.

### Add an element

1. Open the section that holds the layout, for example **Blog** -> **Archive Page**.
2. In the dock, click the **+** on a column's title bar, or click an empty column.
3. Click the element. It's added at the end of the column and its settings open.
4. Change its settings.
5. Click **Publish**.

The list groups its elements under **Core**, **Site**, **Post**, **Archive** and **Shop**. [Elements](elements.md) says what each one does and which layouts offer it. An element that can't be used yet is grayed out with a warning icon. Hover the icon to see why.

### Add a row or a group

1. Click **Add Row or Group** at the end of the layout, then **Row**.
2. On the new row's title bar, click the **+** (**Add Column**), once for each column you need.
3. Click the cog on the row's title bar to set its width and gaps.

For a group, click **Add Row or Group**, then **Group**, and click the empty group to add its first element. The **Fullscreen Menu** has **Add Row** alone.

### Column settings

Click the cog on a column's title bar. **Width**, on the **Content** tab, decides how much of the row the column takes.

| Width | The column |
| --- | --- |
| **Auto** | Shares the room left in the row with the other Auto columns. The default |
| **Content Fit** | Is as wide as what it holds. The dock calls it **Fit** |
| **1/12** to **12/12** | Spans that many twelfths of the row |
| **Custom** | Is as wide as **Custom Width**, a percent of the row, 25 to start with. Offered in layouts, not in cards |

**Width** and **Custom Width** keep a value per device, and a device you leave empty takes the larger device's value. So two columns you set to **6/12** stay side by side on a phone. To stack them there, pick **Mobile** beside **Width** and set each column to **12/12**. The templates already do this for their columns. See [Responsive Settings](../other/responsive-settings.md).

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Pages, click the cog of a column in the dock, open Width on the Content tab and pick Custom so Custom Width shows. Show: the column's settings with the Width list or its Custom choice and the Custom Width slider, plus the device icons beside Width. Crop out the preview. Caption: "Column settings, Content tab".
{% endhint %}

A column also has **Direction**, the two alignments, **Gap** and **Order**, which work as a group's do (see [Group](elements.md#group)), and a **Background** on its **Style** tab.

### Row settings

Click the cog on a row's title bar. The **Content** tab holds **Horizontal Gap** and **Vertical Gap**, the space between the row's columns (per device), and **Container Width**, how wide the row's content runs.

| Container Width | The row's content |
| --- | --- |
| **Default** | Takes the site's width, set in [Layout](../styling/layout.md) |
| **Full Width** | Runs the full width of the window, keeping the site's side padding |
| **Edge to Edge** | Runs the full width of the window with no side padding, so an image or a video meets the window's edges |
| **L**, **M**, **S** | 1296px, 1116px or 936px wide |
| **Custom** | As wide as **Max Container Width**, from 600 to 2600px |

<figure><img src="../.gitbook/assets/builder-row-settings.png" alt="A row's settings in the dock on the Content tab, with the Container section open showing the seven Container Width choices"><figcaption><p>Row settings, Content tab</p></figcaption></figure>

The **Style** tab sets the row's **Text**, **Headings** and **Links** colors and its **Background**, and **Row Separators** put a shape, such as a wave, on its top or bottom edge. See [Row Separators](row-separators.md). A group between the rows of a page layout has the same **Container Width**, colors and separators. A row inside a column is as wide as its column and has no **Container Width** or **Row Separators**.

### Find, move, copy, hide and remove

| To | Do this |
| --- | --- |
| Find | Point at an element in the builder and the preview outlines it. Click it and the preview scrolls to it. Nothing is outlined when the page in the preview doesn't show the element, so open a page that does |
| Move | Drag an element by its name, or a row, column or group by its title bar, to its new place. The builder refuses a drop where the element can't go |
| Copy | Open the element's settings and click **Duplicate**. Or hold **Alt** (**Option** on a Mac) and click the copy icon that takes the place of the element's icon or cog |
| Hide | Open the element's settings and click **Hide**. The site stops printing it, and its name is grayed out with a crossed-out eye. Click the eye to bring it back |
| Remove | Open the element's settings and click **Remove**. Or hold **Control** and click the trash icon, or click the element's name and press **Delete** |

Removing asks no question and takes what the element holds with it. To take something out for a while, hide it.

A button is missing where the action isn't possible: a header's rows can't be moved or removed, a full row takes no copy of its columns, and an element the layout allows once, such as **Post Title**, can't be duplicated.

### Start from a template

Every layout comes with ready-made templates. Applying one replaces the whole layout.

1. Open the section that holds the layout.
2. Click **Templates** in the dock's bar, or one of the templates in the sidebar card.
3. Click a template and confirm *Replace current builder content?*.
4. Change what you like in the **Builder** tab, which opens by itself.
5. Click **Publish**.

<figure><img src="../.gitbook/assets/builder-templates-tab.png" alt="The dock's Templates tab for Blog -> Single Page, with the Templates tab marked 1 and the Standard tile marked 2"><figcaption><p>Blog -> Single Page -> Templates</p></figcaption></figure>

Until you publish, the site keeps the old layout, so you can try a template and leave without saving.

### Build a card

A card is the small layout each post, product or category shows in inside a list. Cards are built in the sidebar: open the card's link in its section, for example **Post Card** under **Blog** -> **Archive Page**, or **Grid Product Card** under **WooCommerce** -> **Product Catalog**.

To use a ready-made card, click one on the **Templates** tab.

To change one, you edit a copy, which is saved as a template of your own:

1. On the **Templates** tab, click the settings icon beside a template's name (**Modify template**).
2. Under **Template Layout**, add, move, hide or remove elements, and click an element to change its settings.
3. Under **Save Template**, enter a name and click **Save**.
4. Click **Publish**.

The copy becomes the card and is listed on the **User Templates** tab. There, **Add** starts a card from nothing, and each template has **Duplicate**, **Edit** and **Delete** beside its name. Click a name to use that template as the card.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page -> Post Card, with one saved template on the User Templates tab. Show: the User Templates tab with the Add button and a template row with its Duplicate, Edit and Delete icons. Crop out the preview. Caption: "Post Card -> User Templates".
{% endhint %}

Inside a card, elements stack from top to bottom. Use a **Row** with columns, or a **Group** with its **Direction** set to **Row**, to put two side by side, and an **Overlay** to lay text over the image. See [Post Card](../post-types/blog/post-card.md) and [Product Card](../post-types/woocommerce/product-catalog/product-card.md) for each card's elements.

### Save and preview

The preview reloads after every change, but your site changes only when you click **Publish**.

Opening a section doesn't change the page in the preview. Click **Show Page in Preview**, the eye icon in the section's title bar, to see a page the layout builds: the blog's archive for **Archive Page**, the latest post for **Single Page**, the shop for **Product Catalog**. Click it again to go back.

Adding, duplicating, renaming, deleting and reordering [views](views.md), headers and footers save at once, without **Publish**.

On a site in more than one language, the text you type into elements is translated as [Translating Builder Text](../translation/translating-builder-text.md) describes.

Next, see what you can put in a layout:

{% content-ref url="elements.md" %}
[elements.md](elements.md)
{% endcontent-ref %}
