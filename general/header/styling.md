---
description: >-
  A header's Style tab: background, text and link colors, border, shadow and
  the space below it. Which color wins, and where the rest of the look is set.
---

# Styling

Each header has a **Style** tab for the header as a whole: its background, its colors, its border and shadow, and the space below it. Rows and elements set their own looks inside it.

### Style a header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a custom header.
3. Click the **Style** tab.
4. Change the options you need. The preview follows each change.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/styling-style-tab.png" alt="The Global Header's Style tab, showing Background, Text, Links, Border, Box Shadow and Margin Bottom"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Style</p></figcaption></figure>

### The Style tab

None of these options has a default: a header whose **Style** tab you leave alone prints no styles of its own.

| Option | What it sets |
| --- | --- |
| **Background** | A color, an image or a gradient behind the rows. A row's own background paints over it. |
| **Text** | The color of text in the header, headings included. |
| **Links** | The link colors, **Normal**, **Hover** and **Active**. They also reach the menus and the **Menu Trigger**. |
| **Border** | A border around the header. Each side has its own width, style and color, per device. |
| **Box Shadow** | A shadow under the header. |
| **Margin Bottom** | The space between the header and the content below it, per device. |

Once the header sticks, the bar takes the header's **Background** color. See [Sticky Header](sticky-header.md).

While the header is transparent, its **Background**, **Border** and **Box Shadow** step aside, and **Margin Bottom** moves nothing, since the header lies over the content. See [Transparent Header](transparent-header.md).

### Which color wins

A color can be set at three levels, and the closest one to the element wins:

1. The element's own color, once you change it.
2. The row's colors, on the row's Style tab. **Menu Links** colors the row's **Menu**, **Language Switcher**, **Dark Mode**, **Cart**, **Wishlist**, **Compare** and **My Account** elements, and **Links** its other links.
3. The header's **Links** and **Text**, on its **Style** tab.

With none of the three set, an element shows its default. A **Menu**'s links start at the site's headings color, with the link hover color for **Hover**.

So set a color as high as it applies. To recolor every menu in the header, set the header's **Links**. For one row, set the row's **Menu Links**. Change an element only where it should differ.

The same order holds for a footer and for the mobile menu, each with its own **Links**. The sticky and the transparent colors follow it too: an element's empty sticky color takes the row's sticky **Links** or **Menu Links**.

### Where the rest of the look is set

| Look | Where to set it |
| --- | --- |
| The header's height and padding | Each row's **Min Height** under **Advanced** -> **Size**, and its **Padding** |
| A full width header | Each row's **Container Width** |
| The menu's font and size | The **Menu** element's **Text**, in its Style tab's **Links** section. Submenus have their own **Text** in **Submenu**. |
| Menu links, dropdowns and button-style items | The **Menu** element's Style tab |
| The hamburger icon's colors and size | The **Menu Trigger** element's Style tab |
| The logo's size | The **Logo** element's **Logo Width** |
| **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu** | Each panel's own **Style** tab |
| **Mobile Menu** | The mobile menu's own **Style** tab |
| **Mega Menus** | Each mega menu's own **Style** tab. See [Mega Menus](mega-menus.md) |
| Colors once the header sticks | Each row's and element's **Sticky Header** section |
| Colors while the header is transparent | Each row's and element's **Transparent Header** section |

The rows are on [Header Layout](header-layout/README.md), the elements on [Elements](header-layout/elements.md) and [Menu](header-layout/menu.md), and the panels on [Menu Panels](menu-panels.md) and [Mobile Menu](mobile-menu.md).

Next, keep the header on screen as visitors scroll: [Sticky Header](sticky-header.md).
