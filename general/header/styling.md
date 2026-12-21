---
description: >-
  Set a header's background, text and link colors, border, shadow and the
  space below it, in the header's Style tab.
---

# Styling

Each header has a **Style** tab that styles the header as a whole: its background, its text and link colors, its border and shadow, and the space below it. This page covers those options, and where the rest of the header's look is set.

***

### Style a header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a header you added.
3. Click the **Style** tab.
4. Change the options you need.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/styling-style-tab.png" alt="The Global Header's Style tab, showing Background, Text, Links, Border, Box Shadow and Margin Bottom"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Style</p></figcaption></figure>

Every header has its own Style tab: the **Global Header** and each header you add. A header you copy with **Start from** or **Duplicate** takes the Style options of the header it copies. See [Custom Headers](custom-headers.md).

***

### The Style tab

None of these options has a default. A header whose Style tab you leave untouched prints no styles of its own. The preview follows each change as you make it.

**Background**\
The header's background: a color, an image or a gradient. It sits behind the rows, so a row's own background paints over it.

**Text**\
The color of text in the header, headings included.

**Links**\
The link colors, for **Normal**, **Hover** and **Active**. They also reach a Menu and a Menu Trigger left at their default colors.

**Border**\
A border around the header. Each side takes its own width, style and color, and you can set it per device.

**Box Shadow**\
A shadow under the header.

**Margin Bottom**\
The space between the header and the content below it, per device.

{% hint style="info" %}
The header's **Background** color is also the color of the bar once the header sticks. With no Background set, the stuck bar takes the **Site Background** from **Styling** -> **Colors**. See [Sticky Header](sticky-header.md).
{% endhint %}

***

### How the Style tab works with rows and elements

The Style tab styles the header box. Rows and elements set their own looks inside it, and theirs win:

* A row's **Background** and colors win over the header's inside that row.
* An element's own colors win over the row's and the header's.

While the header is transparent, its **Background**, **Border** and **Box Shadow** step aside, and **Margin Bottom** moves nothing, since the header lies over the content. Transparent colors are set on the rows and elements. See [Transparent Header](transparent-header.md).

***

### Where the rest of the header's look is set

Several looks are set on a row, an element or a panel, not in the Style tab:

| Look | Where to set it |
| --- | --- |
| The header's padding and height | Each row's **Padding**, and its **Min Height** under **Advanced** -> **Size** |
| A full width header | Each row's **Container Width** |
| Menu links, submenus and pill buttons | The **Menu** element's own settings |
| The menu button's colors | The **Menu Trigger** element's settings |
| **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu** | Each panel's own **Style** tab |
| **Mobile Menu** | The Mobile Menu's own **Style** tab |
| Colors once the header sticks | Each row and element's **Sticky Header** section |
| Colors while the header is transparent | Each row and element's **Transparent Header** section |

The settings every row and element shares, such as Margin, Padding, Size, Border and Effects, are covered in [Element Settings](../../builder/element-settings.md). The header's rows and elements are covered in [Header Layout](header-layout/README.md) and [Elements](header-layout/elements.md), the Menu in [Menu](header-layout/menu.md), and the panels in [Menu Panels](menu-panels.md) and [Mobile Menu](mobile-menu.md).
