---
description: >-
  Put a wave, a curve, torn paper or another shape on the top or bottom edge of
  a row, a group or a Cover, and choose its size and color.
---

# Row Separators

A row separator gives the straight edge of a row a shape: a wave, a slope, torn paper. It takes the row's own color and lies over the row beside it, so nothing on the page moves.

{% hint style="warning" %}
Screenshot needed: a page whose layout has a row with a background color and a Wave on its Top edge, below a row with text. Show: the two rows with the wave between them. Crop out the header and the rest of the page. Caption: "A Wave on the top edge of a row".
{% endhint %}

### Add a separator

The rows and groups of a page layout or a footer can have one, except those inside a column.

1. Go to **Appearance** -> **Customize** and open the section that holds the layout, for example **Pages** or **Footer** -> **Global Footer**.
2. In the dock, click the cog on the title bar of a row or a group.
3. On the **Style** tab, open **Row Separators**.
4. Pick **Top** or **Bottom**, then a **Shape**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: in the same layout, open the row's settings, Style tab, Row Separators, with Wave picked under Top. Show: the Top and Bottom tabs, the thirteen shape pictures and the options below them. Caption: "Row settings, Style tab -> Row Separators".
{% endhint %}

One separator between two rows is enough: a **Bottom** on the first or a **Top** on the second.

### Shapes and options

| Shape | Its own options |
| --- | --- |
| **Curve** | **Invert** |
| **Tilt** | **Flip** |
| **Wave** | **Flip**, **Invert** |
| **Layered Waves** | **Flip** |
| **Rounded** | **Invert** |
| **Arrow** | **Width**, **Invert** |
| **Zigzag** | **Width** |
| **Scallops** | **Width**, **Invert** |
| **Steps** | **Flip** |
| **Torn Edge** | **Width**, **Flip** |
| **Halftone** | **Width** |
| **Fade** | None |

* **Height** (per device): empty, the shape follows the screen size.
* **Width** (per device): the size of the arrow, or of one repeat of the pattern.
* **Flip** mirrors the shape from left to right.
* **Invert** turns the shape into its opposite, such as a notch in place of the arrow.
* **Color**: empty, the shape takes the row's background color.
* **In Front of Content**: the shape covers the text it reaches. Off by default, so the text and links of the row beside it stay on top.

**None** takes the separator off.

### Color and space

* A row whose **Background** is an image or a gradient has no single color to give. The shape cuts into the row instead, in the page's color.
* A row without a background draws its shape in the page's color too. It shows over a row that has a background, and not over one that has none. Pick a **Color** there.
* The shape takes no space of its own. When it comes too close to the text of the row beside it, add **Padding** to that row on its **Advanced** tab.
* **Overflow** set to **Hidden** on the row, on the **Advanced** tab, cuts the shape off.

The header's rows, the menu panels and the cards have no **Row Separators**.

### In the block editor

The **Group** and **Cover** blocks have the same shapes and options.

1. Select a **Group** or a **Cover** on the page.
2. Open **Row Separators** in the block's settings, on the **Styles** tab for a **Cover**.
3. Pick **Top** or **Bottom**, then a **Shape**.
4. Save the page.

{% hint style="warning" %}
Screenshot needed: a page with two full-width Groups, each with a background color, the second selected with a Curve on its Top edge. Show: both Groups in the editor and the Row Separators panel in the settings sidebar. Caption: "Row Separators on a Group block".
{% endhint %}

* A **Group** gives the shape its background color. A **Cover** is cut by it, in the page's color.
* When the block sits inside another block with a background, pick the shape's **Color** yourself.
* The space WordPress leaves between two blocks closes where a separator joins two that both have a background.
* **Duplicate** copies the separators. **Copy styles** doesn't.
* The shapes belong to Kalium. With another theme the block shows a plain edge, and saving the page there removes them.
