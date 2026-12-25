---
description: >-
  Where each Kalium 4 Font Sizes setting is in Kalium 5, and what the upgrade
  does with the sizes you saved.
---

# Where Font Sizes Went

Kalium 4 set text sizes in **Kalium** -> **Typography** -> **Font Sizes**. That screen is gone in Kalium 5: sizes are set in **Appearance** -> **Customize** -> **Styling** -> **Typography** and on the elements they style.

The upgrade moves your saved Font Sizes for you. It writes each one only where the Kalium 5 setting is still empty, so it never overwrites a value you set.

### Where each group went

| Kalium 4 Font Sizes group | Where it is in Kalium 5 |
| --- | --- |
| **Base Font** | **Styling** -> **Typography** -> **Base Font** (size and line height) |
| **Headings**, **H1** to **H6** | **Styling** -> **Typography** -> **H1** to **H6** |
| **Button**, **Standard** | **Styling** -> **Typography** -> **Buttons** |
| **Button**, **Extra Small**, **Small**, **Large**, **Extra Large** | No setting. Additional CSS |
| **Sidebars** | **Sidebars**, on the sidebar style's **Style** tab: **Widgets Title** and **Widgets Content** |
| **Header** | The header's elements: **Menu** on the main and bottom rows, **Sub Menu** on each Menu's submenu, **Logo** on the Logo's **Title Typography**, **Top Bar** on the top row, **Mini Cart** as Custom CSS on the Cart |
| **Header: Fullscreen**, **Header: Off-Canvas Top**, **Header: Off-Canvas Side**, **Header: Mobile Menu** | The menu panels' elements. Widget sizes become Custom CSS on their **Widget Area**. **Fullscreen Footer** has no equivalent |
| **Footer** | Custom CSS on the footer's **Widget Area** elements |
| **Page Title** | No setting. Additional CSS. **Page Title** and **Page Description** also size the blog archive's heading |
| **Blog Page** | The **Post Card**'s elements |
| **Post Page**, **Title** and **Meta** | The single post layout's title and meta elements |
| **Post Page**, the other six | No setting. Additional CSS |
| **Shop Page**, card entries | The **Title**, **Price** and **Description** elements of the **Grid Product Card** and **List Product Card** |
| **Shop Page**, **Category Title** | The **Category Card**'s **Category Name** |
| **Product Page** | The **Product Page** layout's **Product Title**, **Product Price**, **Product Details**, **Product Reviews**, **Upsells** and **Related Products** |
| **Portfolio Page** | **Portfolio Page** -> **Style**: **Card Title**, **Card Subtitle** and **Filters**, for every portfolio post type |
| **Project Page**, **Navigation** | **Project Page** -> **Navigation**: **Title** and **Arrows** |
| **Project Page**, the other four | No setting. Additional CSS |
| **Search Results** | No setting. Additional CSS |

### Sizes with no setting left

These go into **Appearance** -> **Customize** -> **Additional CSS**, after your own CSS, in one block between these two lines:

```css
/* Kalium 4 Font Sizes */
/* End of Kalium 4 Font Sizes */
```

Edit or delete the rules inside it like any other CSS.

### What works differently

* Kalium 5 sizes take PX, REM or EM. The upgrade converts PT to PX and a % size to EM. A VW size has no equivalent and is dropped.
* Sizes set in **Styling** -> **Typography** print after Additional CSS. If a rule of yours overrode a Font Sizes size, such as a rule on `h2`, set the size in the Customizer instead.
* **Headings Font** stays empty, so a font applied to **Headings** in **Kalium** -> **Typography** keeps styling your headings, as it did in Kalium 4.
* A Kalium 4 font export string imports without its Font Sizes. A Kalium 4 starter site keeps its Font Sizes, and the upgrade moves them when it runs after the import.

To set a size in Kalium 5, see [Typography](../../styling/typography.md). To size one part of the page by its CSS class, add a custom selector to a font: see [Apply Font and Custom Selectors](../../typography/fonts/custom-selectors.md).
