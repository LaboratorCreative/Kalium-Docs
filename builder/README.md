---
description: >-
  Where Kalium's drag-and-drop builder opens and what each part of its screen
  does, with numbered screenshots.
---

# The Builder

One drag-and-drop builder lays out the header, the footer, pages, the blog, custom post types, the search page and the store. It lives in the Customizer, so nothing you try reaches your site until you click **Publish**.

### Where it opens

Go to **Appearance** -> **Customize** and open one of these sections. Its builder opens with it.

| Section | What you lay out |
| --- | --- |
| **Header** -> **Global Header**, or a header you added | [The header](../general/header/header-layout/README.md) |
| **Footer** -> **Global Footer**, or a footer you added | [The footer](../general/footer/footer-layout.md) |
| **Pages** | [Every page](../post-types/pages.md) |
| **Blog** -> **Archive Page** | [The posts page and the blog's archives](../post-types/blog/archive-page.md), and the [Post Card](../post-types/blog/post-card.md) |
| **Blog** -> **Single Page** | [Each post](../post-types/blog/single-page.md) |
| A custom post type -> **Archive Page** and **Single Page** | [Its archive, its card and its posts](../post-types/custom-post-types/README.md) |
| **Search Page** | [The search results](../post-types/search-page.md) and the **Search Result Card** |
| **WooCommerce** -> **Product Catalog** | [The shop and its category pages](../post-types/woocommerce/product-catalog/README.md), and the product and category cards |
| **WooCommerce** -> **Product Page** | [Each product](../post-types/woocommerce/product-page.md) |
| **WooCommerce** -> **Cart**, **Checkout Page** and **My Account** | [The cart](../post-types/woocommerce/cart.md), [the checkout](../post-types/woocommerce/checkout.md) and [the account pages](../post-types/woocommerce/my-account.md) |

You can also start from the page. Point at the header, a card or the content in the Customizer's preview and click the edit button that appears, such as **Edit Global Header**. It opens the section that builds that part. See [Customizer](../getting-started/customizer.md).

When a page has more than one [view](views.md), its section lists them, and you open a view to reach its layout.

### The Customizer around the builder

<figure><img src="../.gitbook/assets/builder-anatomy-overview.png" alt="The Customizer at Blog, Archive Page, with the sidebar card, the preview, the builder docked under it and the device buttons marked"><figcaption><p>Blog -> Archive Page with its builder open</p></figcaption></figure>

1. The sidebar card. It sits where the layout's setting is, here **Archive Layout**. **Hide Builder** folds the dock down to its bar and then reads **Show Builder**. The wand beside it is **Design with AI**. Under **Start from a Template** are the first four templates. When the layout has more, **All Templates** opens them in the dock.
2. The preview. It reloads after each change and stays on the page you're on. **Show Page in Preview**, the eye icon in the section's title bar, shows a page of the kind the layout builds.
3. The dock. The builder itself, along the bottom of the preview. It grows with its rows up to 40% of the window's height, then scrolls. It opens every time you open the section.
4. The device buttons. Pick desktop, tablet or mobile. The preview and the dock follow, so column widths show as they will on that device.

### The dock's bar

<figure><img src="../.gitbook/assets/builder-anatomy-dock-bar.png" alt="The dock's bar with its title, the Builder and Templates tabs, Design with AI and the arrow marked"><figcaption><p>The bar at the top of the dock</p></figcaption></figure>

1. The title: the section the layout belongs to.
2. **Builder** shows the layout, **Templates** the ready-made layouts you can start from.
3. **Design with AI** opens a chat where you describe the layout and AI builds it.
4. The arrow folds the dock down to its bar, like **Hide Builder**. Click it again to bring the dock back.

### Rows, columns and elements

<figure><img src="../.gitbook/assets/builder-anatomy-layout.png" alt="Two rows of the Archive Page layout with a row, a column, an element and a Posts Loop marked"><figcaption><p>The Archive Page layout in the dock</p></figcaption></figure>

1. A row. Rows run down the layout, each in its own card, and hold columns side by side.
2. A column. It sits in a row, in a gray card, and holds elements.
3. An element: a line with its icon and name. Click the name to open its settings.
4. An element that holds elements. A **Posts Loop**, like a row, a column or a **Group**, has a title bar over what it holds. Its parts are fixed, so its title bar has no **+**.

Click the name in a title bar to collapse or expand what it holds. Point at any element and the preview outlines it on the page.

#### A header's rows

<figure><img src="../.gitbook/assets/builder-anatomy-header.png" alt="The Global Header builder with its Top, Main and Bottom rows marked"><figcaption><p>Header -> Global Header</p></figcaption></figure>

A header always has these three rows: **Top** (1), **Main** (2) and **Bottom** (3). You can't add, remove or reorder them. A row with no columns, like **Bottom** here, reads *No columns yet* and prints nothing.

### The title bar

<figure><img src="../.gitbook/assets/builder-anatomy-title-bar.png" alt="A column's title bar with its width, plus button and cog marked, and the blue dot after Widget Area"><figcaption><p>A column's title bar, with a Widget Area inside</p></figcaption></figure>

1. The column's width, shown in the dock: **Auto**, **Fit**, a span such as **4/12**, or a percent such as **25%**. Click **Auto** or **Fit** to swap the two for the device you're previewing.
2. **+** adds inside: a column to a row (**Add Column**), an element to a column or group (**Add Element**).
3. The cog opens the settings of the row, column or group.
4. A blue dot after a name: the element has a setting changed from its default.

#### Marks at the end of a line

<figure><img src="../.gitbook/assets/builder-anatomy-marks.png" alt="A hidden Text element with its crossed-out eye and its funnel marked"><figcaption><p>A Text element that is hidden and has Display Conditions</p></figcaption></figure>

1. A crossed-out eye. The element is hidden: the site doesn't print it, and its name is grayed out. Click the eye to show it again.
2. A funnel. The element has [Display Conditions](display-conditions.md), so it shows only where they match. The preview leaves it out on pages where they don't.

### The end of the layout

<figure><img src="../.gitbook/assets/builder-anatomy-add-row.png" alt="The Add Row or Group button at the end of the Archive Page layout marked"><figcaption><p>The button at the end of a page layout</p></figcaption></figure>

**Add Row or Group** adds a row, or a **Group** that stands between the rows, at the end of a page layout or a footer. A header has no such button, since its rows are fixed.

### The element list

<figure><img src="../.gitbook/assets/builder-anatomy-add-list.png" alt="The element list with the search field, the Core group title and the Heading element marked"><figcaption><p>The list that opens from a column's +</p></figcaption></figure>

1. **Search...** filters the list as you type. It shows when the list holds more than ten elements.
2. A group title. Elements are grouped under **Core**, **Site**, **Post**, **Archive** and **Shop**, and the list shows only the groups the layout offers.
3. An element. Click it to add it at the end of the column. Its settings open at once.

[Elements](elements.md) says what each one does.

### An element's settings

<figure><img src="../.gitbook/assets/builder-anatomy-settings.png" alt="The settings of a Text element with its name, the Duplicate, Hide and Remove buttons, the tabs and a section marked"><figcaption><p>The settings of a Text element</p></figcaption></figure>

1. The name of the element whose settings are open.
2. What you can do with it: **Show on Page** (the target icon, which scrolls the preview to the element), **Duplicate**, **Hide** or **Show**, and **Remove**. A row, column or group also has **Add Column** or **Add Element** here. Each button shows only where the element allows it. Point at a button to see its name.
3. The tabs: **Content**, **Style** and **Advanced**, each shown only when the element has settings on it. A dot on a tab marks changed values.
4. A section. Each tab is split into sections, and one is open at a time.

A setting with **Desktop**, **Tablet** and **Mobile** icons beside its name keeps a value per device. [Element Settings](element-settings.md) covers the settings every element shares.

### Templates

<figure><img src="../.gitbook/assets/builder-anatomy-templates.png" alt="The dock's Templates tab with the tab and the Standard template marked"><figcaption><p>The Templates tab of Archive Page</p></figcaption></figure>

1. The **Templates** tab lists the ready-made layouts for this section.
2. A template. Click it and confirm *Replace current builder content?*. The template your layout matches has a blue ring until you change something.

### Design with AI

<figure><img src="../.gitbook/assets/builder-anatomy-ai.png" alt="The Customizer with Design with AI pressed in the dock's bar and the chat open in the sidebar, with the layout's name, the ideas and the message box marked"><figcaption><p>The chat about Archive Page</p></figcaption></figure>

1. **Design with AI**, pressed while its chat is open. Click it again to hide the chat.
2. The layout's name, in the chat's top bar after **AI Assistant**. Click it to go back to the builder.
3. Ideas for this layout. Click one to put it in the message box.
4. The message box. Describe the layout and press Enter.

While AI works, the builder is locked and reads *The builder unlocks when AI finishes*. The result shows in the builder and the preview, and waits in the chat for **Accept** or **Discard**. The wand shows once AI is set up. See [AI Assistant](../getting-started/ai-assistant.md).

### Builders in the sidebar

<figure><img src="../.gitbook/assets/builder-anatomy-sidebar.png" alt="The Mobile Menu builder in the sidebar with the Builder and Templates switch, the wand, a Group and the Add Element button marked"><figcaption><p>Header -> Global Header -> Mobile Menu</p></figcaption></figure>

The **Mobile Menu** layout and the **Off-Canvas Side Menu** panel stay in the sidebar and open no dock. So do the cards: the post cards, the product cards, the **Category Card** and the **Search Result Card**.

1. **Builder** and **Templates**, the same switch as in the dock's bar, with the layout right under it. A card has **Templates** and **User Templates** here. See [Build a card](building-a-layout.md#build-a-card).
2. The wand, **Design with AI**.
3. A **Group**. These layouts hold groups of elements in place of rows and columns. The title bar works as in the dock.
4. **Add Element** opens the element list, at the end of the layout.

Now that you know the screen, build something on it:

{% content-ref url="building-a-layout.md" %}
[building-a-layout.md](building-a-layout.md)
{% endcontent-ref %}
