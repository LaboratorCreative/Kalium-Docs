---
description: >-
  Where the builder opens in the Customizer, and how to build a layout from
  rows, columns and elements, start it from a template and publish it.
---

# How the Builder Works

Kalium lays out the header, the footer, pages, the blog, custom post types, the search page and the store with one drag-and-drop builder. This page covers where it opens, how a layout is put together, templates, saving and per-device editing.

<figure><img src="../.gitbook/assets/builder-overview.png" alt="The Customizer at Blog -> Archive Page, with the Archive Layout card in the sidebar and the builder docked under the preview, showing rows with their columns and elements"><figcaption><p>Appearance -> Customize -> Blog -> Archive Page</p></figcaption></figure>

***

### Where the builder opens

Every layout is edited in the Customizer, at **Appearance** -> **Customize**. Open one of these sections and its builder opens:

| Section | What you lay out | More |
| --- | --- | --- |
| **Header** -> **Global Header** or a custom header | The header, in its **Header Layout** | [Header Layout](../general/header/header-layout/README.md) |
| **Footer** -> **Global Footer** or a custom footer | The footer, in its **Footer Layout** | [Footer](../general/footer/README.md) |
| **Pages** | Every page, in **Page Layout** | [Pages](../post-types/pages.md) |
| **Blog** -> **Archive Page** | The posts page and the blog's archives, in **Archive Layout** | [Archive Page](../post-types/blog/archive-page.md) |
| **Blog** -> **Archive Page** -> **Post Card** | The card each post shows in | [Post Card](../post-types/blog/post-card.md) |
| **Blog** -> **Single Page** | Each post, in **Single Layout** | [Single Page](../post-types/blog/single-page.md) |
| A custom post type -> **Archive Page** and **Single Page** | Its archive, its card and its posts | [Custom Post Types](../post-types/custom-post-types/README.md) |
| **Search Page** | The search results, in **Search Layout**, and the **Search Result Card** | [Search Page](../post-types/search-page.md) |
| **WooCommerce** -> **Product Catalog** | The shop and its category pages, in **Catalog Layout**, and the **Grid Product Card** | [Product Catalog](../post-types/woocommerce/product-catalog/README.md) |
| **WooCommerce** -> **Product Page** | Each product, in **Product Page Layout** | [Product Page](../post-types/woocommerce/product-page.md) |
| **WooCommerce** -> **Cart** -> **Cart Page** and **Empty Cart Page** | The Cart page, with products in the cart and with none | [Cart](../post-types/woocommerce/cart.md) |
| **WooCommerce** -> **Checkout Page** | The Checkout page | [Checkout](../post-types/woocommerce/checkout.md) |
| **WooCommerce** -> **My Account** -> **Login/Register Page**, **Account Page** and **Thank You Page** | My Account as a visitor and as a customer see it, and the order confirmation | [My Account](../post-types/woocommerce/my-account.md) |

A custom post type has a section only while it's managed in **Kalium** -> **Settings** -> **Custom Post Types**. See [Custom Post Types](../getting-started/theme-settings/custom-post-types.md).

When a page has more than one view, its section lists them, and you open a view to reach its layout. See [Views](views.md).

#### Is a layout in use?

Most layouts are always in use. These have a switch:

* **The store's Cart Page, Empty Cart Page, Checkout Page, Login/Register Page, Account Page and Thank You Page.** Each opens with **Layout Builder**, on by default. Turn it off and the page shows its own content again, as WooCommerce prints it. The layout, its views and the builder are hidden while it's off.
* **Global Header** and **Global Footer.** Each has an on/off switch in the **Header** or **Footer** list. Off, pages that no custom header or footer matches have none. See [Custom Headers](../general/header/custom-headers.md).

***

### The dock

Header and footer layouts, page layouts and the Fullscreen and Off-Canvas Top menus open in a dock along the bottom of the preview. The preview shrinks above it, so the page stays scrollable.

* **The sidebar card.** Where the layout's setting sits, the section shows **Hide Builder** and, under **Start from a Template**, the first four templates. **All Templates** opens the rest in the dock.
* **The dock's bar.** It names the section, switches between **Builder** and **Templates**, and has an arrow on the right that hides the dock.
* **The wand.** **Design with AI**, beside **Hide Builder** in the sidebar card and at the right of the dock's bar, opens a chat where you describe the layout and AI builds it. It shows once an AI provider is connected. See [AI Assistant](../getting-started/ai-assistant.md#design-a-layout-from-its-builder).
* **Sizing.** The dock grows with its rows, up to 40% of the window's height, and scrolls past that. You can't drag it taller. To see more of the preview, click **Hide Builder** or the arrow. The dock folds down to its bar, and the button reads **Show Builder**.
* **When it shows.** The dock opens every time you open the section. Opening a subsection, such as **Post Card** or **Mobile Menu**, hides it until you go back.

The **Mobile Menu** layout and the **Off-Canvas Side Menu** panel stay in the sidebar, where you add groups of elements instead of rows. The post cards, the product cards, the **Category Card** and the **Search Result Card** are also built in the sidebar, from a template you pick. Their pages cover them, for example [Post Card](../post-types/blog/post-card.md).

***

### How a layout is built

A layout is made of rows. A row holds columns, and a column holds elements. A page layout or a footer also takes groups between its rows.

* **Rows** run down the layout. In a page layout or a footer you add, move and remove rows freely. A row holds up to 12 columns, or up to 6 in a footer.
* **Header rows are fixed.** A header always has **Top Row**, **Main Row** and **Bottom Row**. You can't add, remove or reorder them. Each holds up to 6 columns. Leave a row empty and it prints nothing.
* **Columns** sit side by side in a row. A column takes any element except another column. To split a column, add a **Row** inside it, which holds columns of its own.
* **Group** holds elements directly, with no columns, and lays them out side by side or stacked. See [Elements](elements.md).
* **In a page layout or a footer**, a **Group** can stand between the rows, in place of a row with a single column. It holds what a column holds and has a row's **Container Width**. The page layout templates use one wherever a row would hold a single column.

#### Reading the builder

Every builder, in the dock or in the sidebar, shows each element by its icon and name. What you can do with an element is in its settings.

* **An element** is a line with its icon and name. Click the name to open its settings (*Click to edit*).
* **A row, a column, a group** and the other elements that hold elements, such as a **Posts Loop**, have a title bar over what they hold: the name, a **+** that adds an element inside, and a cog (**Settings**) that opens the settings. One with fixed parts, such as a **Posts Loop**, has no **+**. Click the name to collapse or expand it.
* **A header's rows** read **Top**, **Main** and **Bottom** on their title bars.
* **A column's width.** In the dock, the columns of the layout's rows show their **Width** beside their name: **Auto**, **Fit**, a span such as **4/12**, or a percent such as **30%**. Click **Auto** or **Fit** to swap the two for the device you're previewing. Set other widths in the column's settings. An empty column reads *Click to add an element*.

These marks show beside a name:

* **A blue dot** after the name: the element has a setting changed from its default.
* **A crossed-out eye** at the end of the line: the element is hidden, and its name is grayed out. Click the eye to show it again.
* **A funnel** at the end of the line: the element has Display Conditions, so it shows only where they match. The preview leaves it out on pages where they don't.

The header of an element's settings names it and holds what you can do with it. Point at a button to see its name:

* **Show on Page**, the target icon, scrolls the preview to the element. It shows only while the page in the preview has the element.
* **Add Element** or **Add Column**, on a row, column or group whose **+** isn't showing, for example while it's collapsed.
* **Duplicate**, **Hide** or **Show**, and **Remove**. Each shows only where the element allows it.

An element with nothing to set says *This element has no settings.*

A **Heading** is named by its text, a **Button** by its label, and a **Widget Area**, **Section** or **Social Icons** by the area, section or group it shows.

#### Find an element on the page

1. Point at the element in the builder. The preview outlines it, and outlines every copy when it repeats, as in a grid of cards.
2. If it's out of view, click the element. Its settings open and the preview scrolls to it. To come back to it later, click **Show on Page**, the target icon in their header.

Nothing is outlined, and the icon is missing, when the page in the preview doesn't show the element. Open a page that does, for example a product on sale for a **Sale Badge**.

#### Add an element

1. Open the section that holds the layout.
2. In the dock, click the **+** on a column's title bar, or click an empty column.
3. Optional: type in the **Search...** field to filter the list. It appears when the list holds more than ten elements.
4. Click the element. It's added at the end of the column, and its settings open.
5. Change its settings.
6. Click **Publish**.

The list groups its elements under **Core**, **Site**, **Post**, **Archive** and **Shop**, and shows only the groups the layout offers:

* **Core**: the elements every layout offers, such as **Row**, **Group**, **Heading**, **Text**, **Image**, **Button**, **Section** and **Widget Area**.
* **Site**: the header's own, such as **Logo**, **Menu**, **Menu Trigger** and **Language Switcher**.
* **Post**: the post elements of a single page.
* **Archive**: the archive elements, such as **Posts Loop** and **Taxonomy Filter**.
* **Shop**: the store's elements.

The **Social Icons** and **Share Networks** lists use a **Social** group, and any element outside these groups shows under **Other**. With one group, the list shows no titles. [Elements](elements.md) covers what each element does, and [Element Settings](element-settings.md) the settings they share.

#### Add a row

In a page layout or a footer:

1. Click **Add Row or Group**, at the end of the layout, then **Row**. The new row is added below the others, empty.
2. On the new row's title bar, click the **+** (**Add Column**), or click the empty row. A column is added at once.
3. Repeat step 2 for each column you need.
4. Click the cog on the row's title bar to set its **Container Width** and gaps.
5. Click **Publish**.

To add a group in a page layout or a footer, click **Add Row or Group**, then **Group**. It's added below the others, empty: click it to add an element, and click its cog to set its **Container Width**.

#### Move an element

1. Point at the element's name, or at the title bar of a row, column or group.
2. Drag it to its new place: higher or lower in the same column, into another column, or into a **Group**.
3. Release it.
4. Click **Publish**.

Rows and columns move the same way, where the layout lets them. The builder refuses a drop where the element can't go, for example a column inside a column.

#### Duplicate an element

1. Open the element's settings and click **Duplicate** in their header. Or hold **Alt** (**Option** on a Mac) and point at the element: a copy icon takes the place of its icon, or of a row's, column's or group's cog. Click it.
2. The copy is added right after the original, with the same settings and everything it holds.
3. Click **Publish**.

Neither **Duplicate** nor the copy icon shows where a copy isn't possible:

* The layout allows the element only once, such as **Post Title**, or it's a row, column or **Group** that holds one.
* It's a fixed part, such as a header's rows or a Posts Loop's **Query**.
* Its row is full: a header or footer row holds up to 6 columns, a page row up to 12.

#### Hide an element

1. Open the element's settings and click **Hide** in their header.
2. Click **Publish**.

A hidden element isn't printed on the site. In the builder its name is grayed out, with a crossed-out eye at the end of its line. Click that eye, or **Show** in its settings, to bring it back. Some parts can't be hidden, such as a Posts Loop's **Query**, and the **Social Icons** and **Share Networks** lists have no **Hide**: remove their items instead.

#### Remove an element

1. Open the element's settings and click **Remove** in their header. Or hold **Control** and click the trash icon that takes the place of the element's icon, or of a row's, column's or group's cog. Every element that can be removed shows one at once. A Control-click works on a Mac too.
2. Click **Publish**.

You can also click an element's name and press **Delete** or **Backspace**.

{% hint style="warning" %}
Removing asks no question and removes what the element holds too. To take an element out for a while, hide it instead.
{% endhint %}

Some parts can't be removed and show no trash icon, such as a header's rows, an Overlay's **Content** and **Layer** or a Posts Loop's **Query**, **Pagination** and **No Posts**: remove or hide what they hold.

***

### Row settings

Click the cog on a row's title bar to open its settings. The **Content** tab holds, among others:

* **Horizontal Gap** and **Vertical Gap**: the space between the row's columns, per device.
* **Container Width**, in its **Container** section: how wide the row's content runs.

| Container Width | The row's content |
| --- | --- |
| **Default** | Takes the site's width, set in **Styling** -> **Layout** |
| **Full Width** | Runs the full width of the window, keeping the site's side padding |
| **Edge to Edge** | Runs the full width of the window with no side padding, so an image or a video meets the window's edges |
| **L** | 1296px wide |
| **M** | 1116px wide |
| **S** | 936px wide |
| **Custom** | As wide as **Max Container Width**, from 600 to 2600px |

<figure><img src="../.gitbook/assets/builder-row-settings.png" alt="A row's settings in the dock on the Content tab, with the Container section open showing the seven Container Width choices"><figcaption><p>Row settings, Content tab</p></figcaption></figure>

The **Style** tab sets the row's **Text**, **Headings** and **Links** colors and its **Background**. A header or footer row has a few more, such as **Menu Links**. The settings every element shares, from **Margin** to **Custom CSS**, are on [Element Settings](element-settings.md).

A **Row** added inside a column has no **Container Width**. It's as wide as its column.

A **Group** between a page layout's rows has the same **Container Width** choices, and its **Style** tab the same **Text**, **Headings** and **Links** colors. A **Group** inside a column has neither.

***

### Templates

Every layout can start from a ready-made template. Applying one replaces the whole layout.

1. Open the section that holds the layout.
2. Click **All Templates** in the sidebar card, or **Templates** in the dock's bar. The first four are in the card itself.
3. Click a template.
4. Confirm *Replace current builder content?*.
5. Change anything you like in the **Builder** tab, which opens by itself.
6. Click **Publish**.

The template your layout matches has a blue ring. Change anything in the layout and the ring goes away.

<figure><img src="../.gitbook/assets/builder-templates-tab.png" alt="The dock's Templates tab for Blog -> Single Page, with the Templates tab marked 1 and the Standard tile marked 2"><figcaption><p>Blog -> Single Page -> Templates</p></figcaption></figure>

{% hint style="warning" %}
Every row, column, element and setting of the current layout is replaced. Until you click **Publish**, the site keeps the old layout.
{% endhint %}

A layout you haven't changed uses the page's default template. Each page lists its templates, for example **Standard**, **Title**, **Hero** and **Hero Image** on [Pages](../post-types/pages.md), and the header's on [Templates](../general/header/templates.md).

***

### Saving and the preview

Builder changes are Customizer changes. The preview reloads to show each one, but nothing reaches your site until you click **Publish**.

Opening a section doesn't change the page in the preview. To see a page the layout builds, click **Show Page in Preview**, the eye icon in the section's title bar: it shows the blog's archive for **Archive Page**, the latest post for **Single Page**, the shop for **Product Catalog**, and so on. Click it again to go back to the page you were on.

{% hint style="info" %}
Adding, duplicating, renaming, deleting and reordering views, headers and footers save at once, without **Publish**. See [Views](views.md).
{% endhint %}

***

### Responsive editing

Many settings hold a separate value for desktop, tablet and mobile. They show a device icon beside their name.

1. Pick a device with the device buttons at the bottom of the Customizer, or with the device icon beside a setting.
2. Change the setting.
3. Repeat for the other devices.

Picking a device in one place switches it in the other, and in the preview. Tablet values apply at 992px and narrower, mobile values at 768px and narrower. A device you leave empty takes the value of the larger one.

Column widths and **Visible On** start **Desktop** at 992px in a page's layout, and at 1200px in headers, footers and cards. See [Responsive Settings](../other/responsive-settings.md#when-the-mobile-menu-takes-over).

The dock follows the device you preview. Column widths, a row's or column's **Direction** and its **Horizontal Alignment** show as they will on that device.

To show an element on some devices only, use **Visible On**. See [Element Settings](element-settings.md).

{% content-ref url="../other/responsive-settings.md" %}
[responsive-settings.md](../other/responsive-settings.md)
{% endcontent-ref %}
