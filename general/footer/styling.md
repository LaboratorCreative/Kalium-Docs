---
description: >-
  The footer's colors and background, a row's own colors, text size, lines
  between rows, spacing, and Fixed Footer.
---

# Styling

A footer takes its colors and background from its **Style** tab. Each row can set its own over them, and text size, borders and spacing are set on the rows and elements in the builder.

### The footer's colors and background

Go to **Appearance** -> **Customize** -> **Footer**, open the footer and click the **Style** tab. The preview updates as you change a color.

| Setting | What it colors | Starts on |
| --- | --- | --- |
| **Background** | Behind the whole footer: a color, a gradient or an image | **Color 6** |
| **Text** | The footer's text | The site's text color |
| **Headings** | **Heading** elements and widget titles | The site's headings color |
| **Links** | Links, **Normal** and **Hover**. Menus follow them unless a row sets **Menu Links** | The site's link colors |

<figure><img src="../../.gitbook/assets/styling-footer-style-tab.png" alt="A footer's Style tab, showing the Background, Text, Headings and Links color pickers"><figcaption><p>Footer Style tab</p></figcaption></figure>

Each footer has its own **Style** tab. Until you change it, a footer follows the site's palette, set in [Colors](../../styling/colors.md).

### A row's colors and background

Click the cog on a row's title bar and open the **Style** tab.

* **Background**, set per device, sits over the footer's.
* **Text**, **Headings** and **Links**, under **Colors**, replace the footer's inside the row.
* **Menu Links** (**Normal**, **Hover** and **Active**) colors the row's menus, which **Links** doesn't reach. A **Menu** or **Language Switcher** with colors of its own keeps them.

<figure><img src="../../.gitbook/assets/styling-row-style.png" alt="A footer row's settings in the dock, Style tab, with the Background section closed and the Colors section open showing Text, Headings, Links and Menu Links"><figcaption><p>Row settings, Style tab</p></figcaption></figure>

Try it on the copyright row: its own background and a softer text color set it apart from the rows above.

### Text size and font

Open a row's settings, go to the **Advanced** tab and set **Typography**, in the **Text** section. It holds the font, size, line height, letter spacing and case, for each device. On a row it sets the row's plain text. Every element has the same setting on the same tab, so a **Heading**, a **Menu** or a **Widget Area** can have a size of its own.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Footer -> Global Footer, click the cog on a row's title bar, open the Advanced tab and expand the Text section. Show: the row's settings with Typography open on its font size field; crop out the preview. Caption: "Row settings, Advanced tab".
{% endhint %}

The site's fonts are set in [Typography](../../styling/typography.md).

### Lines between rows

The **Columns** and **Widgets** templates draw a thin line above the copyright row. It's the row's **Border**, on the **Advanced** tab: give any row a top border to add such a line, or clear it to remove one. **Brand** sets its copyright row apart with a row **Background** in place of a line.

### Width and spacing

* A row's content sits in the site's container width. To run it across the window, set the row's **Container Width** to **Full Width**, in the **Container** section of its **Content** tab.
* Between columns: the row's **Horizontal Gap**, and **Vertical Gap** for columns that wrap onto a new line. Both are per device, on the row's **Content** tab.
* Between the elements of a column: the column's **Gap**.
* Above and below a row: each row that holds something has some space of its own, which the row's **Padding**, on the **Advanced** tab, replaces.
* Around one element: its **Margin** and **Padding**.

<figure><img src="../../.gitbook/assets/styling-row-gaps.png" alt="A footer row's settings in the dock, Content tab, showing Horizontal Gap at 24 px and Vertical Gap at 0 px"><figcaption><p>Row gaps</p></figcaption></figure>

The gaps take a number and a unit, or a spacing token from [Style Tokens](../../styling/style-tokens/README.md). Column widths are covered on [Building a Layout](../../builder/building-a-layout.md), and the settings every element shares on [Element Settings](../../builder/element-settings.md).

### Fixed Footer

A fixed footer sits behind the page. As a visitor reaches the end of the page, the content scrolls away and uncovers it.

1. On the footer's **General** tab, turn on **Fixed Footer**.
2. Pick an **Effect**: **None** (the default), **Fade** or **Slide**.
3. In **Enable On**, pick the devices. It starts on **Desktop** and **Tablet**, so phones keep an ordinary footer until you add **Mobile**.
4. Click **Publish**.

<figure><img src="../../.gitbook/assets/footer-fixed-footer.png" alt="A footer's General tab with Fixed Footer turned on, showing Effect set to None and Enable On with desktop and tablet selected"><figcaption><p>Fixed Footer</p></figcaption></figure>

Each footer has its own **Fixed Footer**. A footer taller than the window can still be scrolled to its last line, and **Fade** and **Slide** follow the visitor's reduced motion setting.

To give part of the site a footer of its own, go on to [Custom Footers](custom-footers.md).
