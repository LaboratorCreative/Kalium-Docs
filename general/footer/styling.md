---
description: >-
  The footer's background and colors, a row's colors, background and Container
  Width, column widths, and the spacing between columns and elements.
---

# Styling

The footer is styled at three levels: the whole footer, in its **Style** tab, then each row and each column in the builder. This page covers the footer's colors and background, a row's colors, background and width, column widths, and spacing.

A row's or a column's settings win over the footer's inside that row or column.

***

### The footer's colors and background

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Open the footer, for example **Global Footer**.
3. Click the **Style** tab.
4. Set the settings you need.
5. Click **Publish**.

| Setting | What it colors |
| --- | --- |
| **Background** | Behind the whole footer: a color, a gradient or an image |
| **Text** | The footer's text |
| **Headings** | The footer's headings, including **Heading** elements and widget titles |
| **Links** | The footer's links, **Normal** and **Hover**. Menus in the footer take these colors too, unless a row sets **Menu Links** |

{% hint style="warning" %}
Screenshot needed: a footer's Style tab, showing Background, Text, Headings and Links.
{% endhint %}

**Background** starts on the sixth color of your Style Tokens palette, and **Text**, **Headings** and **Links** on the site's own text, heading and link colors. Until you change them, the footer follows those colors. Each footer has its own **Style** tab, and a footer you add with **Blank** starts on these defaults. The preview updates as you change them.

See [Style Tokens](../../styling/style-tokens/README.md) and [Colors](../../styling/colors.md).

***

### A row's colors and background

1. Open the footer.
2. In the dock, click **Edit Row** (the settings button) on the row.
3. Click the **Style** tab.
4. In **Colors**, set **Text**, **Headings**, **Links** or **Menu Links**.
5. In **Background**, set the row's background for each device: a color, a gradient or an image.
6. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: a footer row's settings in the dock, Style tab, with the Colors and Background sections.
{% endhint %}

* **Links** colors the row's links, **Normal** and **Hover**. It doesn't color menus.
* **Menu Links** colors the menus in the row, **Normal**, **Hover** and **Active**. A **Menu** or **Language Switcher** that sets its own colors keeps them.
* A row's **Background** sits over the footer's **Background**.

A good use: make the **Bottom Row** with the copyright line quieter than the rows above it, with its own background and a softer text color.

***

### A full-width row

A row's content sits in the site's container width by default. To widen it:

1. Open the footer.
2. In the dock, click **Edit Row** on the row.
3. On the **Content** tab, open the **Container** section.
4. In **Container Width**, choose **Full Width**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: a footer row's settings in the dock, Content tab, Container section, with Container Width set to Full Width.
{% endhint %}

**Full Width** runs the row's content across the whole window, keeping the site's side padding. **Container Width** also offers **Default**, **Edge to Edge**, **L**, **M**, **S** and **Custom**. See [Row settings](../../builder/README.md#row-settings) for what each does.

***

### Column widths

Each column has a **Width**, set per device. To balance a row of two columns, for example a narrow one for the logo and a wide one for links:

1. Open the footer.
2. In the dock, click the first column's settings (the three dots in its heading).
3. In **Width**, choose **3/12**.
4. Leave the other column on **Auto**, so it takes the room that's left.
5. Pick **Tablet** or **Mobile** with the device buttons, and set **Width** again, for example **12/12** to stack the columns on phones.
6. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: a footer column's settings in the dock, with the Width list open.
{% endhint %}

**Width** offers **Auto**, **Content Fit**, **1/12** to **12/12**, and **Custom**, which shows **Custom Width** in percent. See [Add a column](adding-editing-content.md#add-a-column).

***

### Spacing

* **Between columns:** a row's **Horizontal Gap** and **Vertical Gap**, per device, on the row's **Content** tab. **Vertical Gap** is the space between columns that wrap onto a new line.
* **Between elements in a column:** the column's **Gap**, per device, on its **Content** tab.
* **Above and below a row:** each row that holds something has some space above and below it. Set the row's **Padding**, on its **Advanced** tab, to change it.
* **Around any element:** **Margin** and **Padding**, on the element's **Advanced** tab.

{% hint style="warning" %}
Screenshot needed: a footer row's settings in the dock, Content tab, showing Horizontal Gap and Vertical Gap.
{% endhint %}

The Gap settings take a number and a unit, or a Spacing token. The settings every element shares are on [Element Settings](../../builder/element-settings.md).
