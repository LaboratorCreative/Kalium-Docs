---
description: Fix what looks right on a computer and wrong on a phone or tablet, from hidden elements to text sizes and sideways scrolling.
---

# Mobile and Responsive Problems

Most settings hold a value per device, and an element can be hidden on one device, so a phone can show something the desktop doesn't. [Responsive Settings](../other/responsive-settings.md) explains how per-device values work. The mobile menu and the sticky and transparent header are on [Header and Menu Problems](header-and-menus.md).

### The site looks broken on phones and fine on a computer

Phones often get their own cached copy of a page, and an optimization plugin that combines files breaks small screens first.

1. [Clear every cache and turn off CSS and JavaScript optimization](README.md#the-four-checks).
2. Test on a phone, since a narrowed browser window doesn't have touch input or the phone's browser bar.

### Something changes at the wrong width

Three different widths decide what a phone or tablet gets, and they don't move together.

| What | Tablet | Mobile |
| --- | --- | --- |
| A value set per device, such as a font size, a padding or a column count | 992px and narrower | 768px and narrower |
| **Visible On** and column widths in a page's layout | 768px to 991px | Narrower than 768px |
| **Visible On** and column widths in headers, footers, menu panels and cards | 768px to 1199px | Narrower than 768px |
| The mobile menu | | At and below the header's **Breakpoint**, 768px by default |

What follows from that:

* A header or footer element hidden on **Tablet** is also hidden on a small laptop, up to 1199px wide.
* A tablet value reaches phones too, unless you set a mobile one.
* Changing the mobile menu's **Breakpoint** moves neither **Visible On** nor the per-device values. Raise it to 1024px, and an element hidden on **Mobile** still shows between 768px and 1024px.

### An element shows on phones that shouldn't, or is missing there

**Visible On** hides an element on the devices you turn off, and a row or column hidden on a device hides everything in it.

1. Open the element's settings in the builder.
2. On the **Content** tab, under **Responsive**, turn the device on or off in **Visible On**.
3. Check the row and the column that hold it the same way.
4. Click **Publish**.

**Hide**, in the header of an element's settings, hides it on every device. See [Element Settings](../builder/element-settings.md).

### The page scrolls sideways

Something on the page is wider than the screen, usually a fixed width or a negative margin.

1. Narrow the browser window to phone width and find the element that runs past the right edge.
2. In the builder, open its **Advanced** tab and set **Width** or **Max Width** under **Size** for **Mobile**, or use a percentage in place of pixels.
3. In a page builder, give the element a mobile width there.
4. Check your custom CSS for fixed pixel widths.

### Text is too big or too small on phones

Font sizes are set per device, and a phone uses the tablet size until you give it one.

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Open the setting, for example **H1**.
3. Click the mobile icon in the setting's label and set the size.
4. Click **Publish**.

Text in the header, the footer and the layouts is sized on each element, in its **Typography** setting, the same way. See [Typography](../styling/typography.md).

### Hover effects don't show on touch screens

A phone has no pointer to hover with, so what shows on hover shows on the first tap, and the link opens on the second.

On a product card, set the element's **Visibility**, in its **Advanced** tab, to **Always** for **Mobile**. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).

### Images look uneven when the grid becomes one column

In a single column, images of different shapes stack unevenly.

Set an **Aspect Ratio** on the card's **Post Image** element, so every image is cropped to one shape. See [Image Problems](image-problems.md).
