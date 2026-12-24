---
description: >-
  A marked tour of the builder's screen: the sidebar card, the dock, rows,
  columns and elements, the title bar, the marks beside a name, the element
  list, element settings, templates, Design with AI and the builders that stay
  in the sidebar.
---

# Builder Anatomy

This page names every part of the builder's screen and says what it does. Each screenshot is numbered, and the list under it follows the numbers. To learn the tasks step by step, such as adding, moving or removing an element, see [How the Builder Works](README.md).

The screenshots show **Blog** -> **Archive Page**, the **Global Header** and its **Mobile Menu**. Every other builder works the same way.

***

### The Customizer around the builder

<figure><img src="../.gitbook/assets/builder-anatomy-overview.png" alt="The Customizer at Blog, Archive Page, with the sidebar card, the preview, the builder docked under it and the device buttons marked"><figcaption><p>Blog -> Archive Page with its builder open</p></figcaption></figure>

1. **The sidebar card.** It sits where the layout's setting is, here **Archive Layout**. **Hide Builder** folds the dock down to its bar, and then reads **Show Builder**. The wand beside it is [Design with AI](#design-with-ai). Under **Start from a Template** are the first four templates, and **All Templates** opens the rest in the dock.
2. **The preview.** It reloads after each change and stays on the page you're on. The eye icon in the section's title bar, **Show Page in Preview**, shows a page of the kind the layout builds. Nothing reaches your site until you click **Publish**.
3. **The dock.** The builder itself, docked along the bottom of the preview. It grows with its rows, up to 40% of the window's height, and scrolls past that.
4. **The device buttons.** Pick desktop, tablet or mobile. The preview and the dock follow, so column widths show as they will on that device.

***

### The dock's bar

<figure><img src="../.gitbook/assets/builder-anatomy-dock-bar.png" alt="The dock's bar with its title, the Builder and Templates tabs, Design with AI and the arrow marked"><figcaption><p>The bar at the top of the dock</p></figcaption></figure>

1. **The title.** The section the layout belongs to.
2. **Builder and Templates.** **Builder** shows the layout, **Templates** the ready layouts you can start from.
3. **Design with AI.** Opens a chat where you describe the layout and AI builds it. See [Design with AI](#design-with-ai).
4. **The arrow.** Hides the dock down to its bar, like **Hide Builder**. Click it again to bring the dock back.

***

### Rows, columns and elements

<figure><img src="../.gitbook/assets/builder-anatomy-layout.png" alt="Two rows of the Archive Page layout with a row, a column, an element and a Posts Loop marked"><figcaption><p>The Archive Page layout in the dock</p></figcaption></figure>

1. **A row.** Rows run down the layout, each in its own card. A row holds columns side by side, up to 12 in a page layout.
2. **A column.** Columns sit inside a row, each in a gray card, and hold elements. A column can't hold another column: add a **Row** inside it to split it.
3. **An element.** A line with the element's icon and name. Click the name to open its settings.
4. **An element that holds elements.** A **Posts Loop**, like a row, a column or a **Group**, has a title bar over what it holds. Its parts, **Query**, **Pagination** and **No Posts**, are fixed, so its title bar has no **+**.

Click the name in a title bar to collapse or expand what it holds.

Drag an element by its name, or a row, column or group by its title bar, to move it. [Elements](elements.md) covers what each element does.

#### A header's rows

<figure><img src="../.gitbook/assets/builder-anatomy-header.png" alt="The Global Header builder with its Top, Main and Bottom rows marked"><figcaption><p>Header -> Global Header</p></figcaption></figure>

1. **Top**
2. **Main**
3. **Bottom**

A header always has these three rows. You can't add, remove or reorder them, and each holds up to 6 columns. A row with no columns, like **Bottom** here, reads *No columns yet* and prints nothing. See [Header Layout](../general/header/header-layout/README.md).

***

### The title bar

<figure><img src="../.gitbook/assets/builder-anatomy-title-bar.png" alt="A column's title bar with its width, plus button and cog marked, and the blue dot after Widget Area"><figcaption><p>A column's title bar, with a Widget Area inside</p></figcaption></figure>

1. **Width.** In the dock, the columns of the layout's rows show their width beside their name: **Auto**, **Fit**, a span such as **4/12**, or a percent such as **25%**. Click **Auto** or **Fit** to swap the two for the device you're previewing. Set other widths in the column's settings.
2. **+.** Adds inside: a column to a row (**Add Column**), an element to a column or group (**Add Element**). It opens [the element list](#the-element-list).
3. **The cog.** Opens the settings of the row, column or group (**Settings**).
4. **The blue dot.** Shows after a name when the element has a setting changed from its default.

#### Marks at the end of a line

<figure><img src="../.gitbook/assets/builder-anatomy-marks.png" alt="A hidden Text element with its crossed-out eye and its funnel marked"><figcaption><p>A Text element that is hidden and has Display Conditions</p></figcaption></figure>

1. **A crossed-out eye.** The element is hidden: it isn't printed on the site, and its name is grayed out. Click the eye to show it again.
2. **A funnel.** The element has Display Conditions, so it shows only where they match. The preview leaves it out on pages where they don't. See [Element Settings](element-settings.md).

***

### The end of the layout

<figure><img src="../.gitbook/assets/builder-anatomy-add-row.png" alt="The Add Row or Group button at the end of the Archive Page layout marked"><figcaption><p>The button at the end of a page layout</p></figcaption></figure>

1. **Add Row or Group.** Adds a row, or a **Group** that stands between the rows, at the end of a page layout or a footer. A header has no button, since its rows are fixed.

***

### The element list

<figure><img src="../.gitbook/assets/builder-anatomy-add-list.png" alt="The element list with the search field, the Core group title and the Heading element marked"><figcaption><p>The list that opens from a column's +</p></figcaption></figure>

1. **Search...** Filters the list as you type. It shows when the list holds more than ten elements.
2. **A group title.** Elements are grouped under **Core**, **Site**, **Post**, **Archive** and **Shop**, and the list shows only the groups the layout offers. This layout offers **Core** and **Archive**.
3. **An element.** Click it to add it at the end of the column. Its settings open at once.

***

### Element settings

<figure><img src="../.gitbook/assets/builder-anatomy-settings.png" alt="The settings of a Text element with its name, the Duplicate, Hide and Remove buttons, the tabs and a section marked"><figcaption><p>The settings of a Text element</p></figcaption></figure>

1. **The name.** The element whose settings are open.
2. **Duplicate, Hide and Remove.** Point at a button to see its name. On a hidden element **Hide** reads **Show**. The preview scrolls to the element when its settings open, and the target icon, **Show on Page**, scrolls back to it. The icon shows only while the page has the element. On a row, column or group the header also has **Add Column** or **Add Element**. Each button shows only where the element allows it.
3. **The tabs.** **Content**, **Style** and **Advanced**, in that order, each shown only when the element has settings on it. A dot on a tab marks changed values.
4. **A section.** Each tab is split into sections, and one is open at a time. Click a section's name to open it.

[Element Settings](element-settings.md) covers the settings every element shares, resetting values and per-device values.

***

### Templates

<figure><img src="../.gitbook/assets/builder-anatomy-templates.png" alt="The dock's Templates tab with the tab and the Standard template marked"><figcaption><p>The Templates tab of Archive Page</p></figcaption></figure>

1. **Templates.** Shows the ready layouts for this section.
2. **A template.** Click it and confirm *Replace current builder content?*. It replaces the whole layout, and the **Builder** tab opens. The site keeps the old layout until you click **Publish**. The template your layout matches has a blue ring, until you change something.

***

### Design with AI

<figure><img src="../.gitbook/assets/builder-anatomy-ai.png" alt="The Customizer with Design with AI pressed in the dock's bar and the chat open in the sidebar, with the layout's name, the ideas and the message box marked"><figcaption><p>The chat about Archive Page</p></figcaption></figure>

1. **Design with AI.** Pressed while its chat is open. Click it again to hide the chat, and once more to show it.
2. **The layout's name.** In the chat's top bar, after **AI Assistant**. Click it to go back to the builder.
3. **Ideas.** Starting points for this layout. Click one to put it in the message box, then change it or send it.
4. **The message box.** Describe the layout and press Enter to send it. Shift+Enter adds a line.

While AI works, the builder is locked and reads *The builder unlocks when AI finishes*. The result shows in the builder and the preview, and waits in the chat for **Accept** or **Discard**. The wand shows once AI is set up, see [What it needs](../getting-started/ai-assistant.md#what-it-needs). [Design a layout from its builder](../getting-started/ai-assistant.md#design-a-layout-from-its-builder) takes it step by step.

***

### Builders in the sidebar

<figure><img src="../.gitbook/assets/builder-anatomy-sidebar.png" alt="The Mobile Menu builder in the sidebar with the Builder and Templates switch, the wand, a Group and the Add Element button marked"><figcaption><p>Header -> Global Header -> Mobile Menu</p></figcaption></figure>

The **Mobile Menu** layout and the **Off-Canvas Side Menu** panel stay in the sidebar and open no dock. So do the post cards, the product cards, the **Category Card** and the **Search Result Card**.

1. **Builder and Templates.** The same switch as in the dock's bar, with the layout right under it.
2. **Design with AI.** The wand, as in the sidebar card. A builder without tabs, such as your social networks, has it at the end of the row with the **Add Element** button.
3. **A Group.** These layouts hold groups of elements instead of rows and columns. The title bar works as in the dock.
4. **Add Element.** Opens the element list, at the end of the layout.

{% content-ref url="README.md" %}
[README.md](README.md)
{% endcontent-ref %}
