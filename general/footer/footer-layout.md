---
description: >-
  Start a footer from one of seven templates, then change its rows, columns
  and elements, the copyright line and its widgets.
---

# Footer Layout

A footer's layout is a list of rows, each holding columns of elements such as a logo, a menu or a text. To edit it, go to **Appearance** -> **Customize** -> **Footer** and click a footer. The builder opens in the dock under the preview.

<figure><img src="../../.gitbook/assets/adding-editing-content-footer-builder.png" alt="The Global Footer's docked builder showing the Standard template's row, with a Text element in the first column and Global Social Icons in the second, and the Add Row or Group button under it"><figcaption><p>Footer builder</p></figcaption></figure>

The builder works here as it does in every layout. [The Builder](../../builder/README.md) describes the screen, and [Building a Layout](../../builder/building-a-layout.md) has the steps for adding, moving and removing rows, columns and elements.

### Start from a template

A new site's footer uses **Standard**. To pick another, click **All Templates** in the **Footer Layout** card, which itself shows the first four, then click a template and confirm *Replace current builder content?*. The site keeps its old footer until you click **Publish**.

| Template | What it holds |
| --- | --- |
| **Standard** | One row: the copyright line on one side and Social Icons on the other |
| **Columns** | Four columns: the logo with a short text, then three titled columns with a menu, contact details and Social Icons. The copyright line in a second row |
| **Centered** | The logo, a menu and Social Icons in one column. The copyright line in a second row |
| **Minimal** | One row: the logo, a menu and Social Icons in three columns |
| **Call to Action** | A heading and a **Get in Touch** button. The copyright line and Social Icons in a second row |
| **Widgets** | **Footer Widget Area 1 (Legacy)**, its widgets 4 per row on desktops, 2 on tablets and 1 on phones. The copyright line and Social Icons in a second row. Offered only on a site updated from Kalium 4 that keeps its footer widget areas |
| **Brand** | The logo, a short text and Social Icons, then three titled columns, each with a menu. The copyright line in a second row |

<figure><img src="../../.gitbook/assets/footer-templates.png" alt="The dock's Templates tab for the Global Footer, showing the seven footer templates"><figcaption><p>Footer templates, on a site updated from Kalium 4</p></figcaption></figure>

A template replaces the footer's whole layout and leaves its **Fixed Footer** and **Style** settings as they are. **Widgets** is the only template with a widget area. The text of the others is edited in the builder.

### Rows, groups and columns

* **Add Row or Group**, at the end of the layout, adds a row or a group. A row holds up to 6 columns. A group holds elements without columns, and takes a row's **Container Width** and colors.
* A column stacks its elements from top to bottom. To set them side by side, set the column's **Direction** to **Row**, or put them in a **Group** whose **Direction** is **Row**. **Horizontal Alignment** moves them to the left, the center or the right of the column either way.
* Columns share the row's width until you give one a **Width**. To stack a row's columns on phones, set each column's **Width** to **12/12** on **Mobile**.
* In a footer, **Tablet** values apply up to 1199px wide, so they reach small laptops too. See [Responsive Settings](../../other/responsive-settings.md).
* A row with nothing in it prints nothing, and an empty footer takes no space on the page.

### Elements a footer offers

| Group | Elements |
| --- | --- |
| **Core** | **Row**, **Group**, **Heading**, **Text**, **Image**, **Button**, **Breadcrumb**, **Social Icons**, **Search**, **Section**, **Widget Area**, **Date** |
| **Site** | **Logo**, **Menu**, **Language Switcher**, and **Dark Mode** while it's on in **Styling** |
| **Shop** | **Payment Icons**, **My Account**, **Cart Totals**, **Cart**, **Wishlist**, **Compare** |

<figure><img src="../../.gitbook/assets/adding-editing-content-add-list.png" alt="The add list open on a footer column, scrolled to show the last Core elements and the Site and Shop groups, with the column's plus button marked 1"><figcaption><p>Add list on a footer column</p></figcaption></figure>

Some are grayed out until what they need is there:

* **Language Switcher**: WPML, Polylang or TranslatePress.
* The **Shop** elements, except **Payment Icons**: WooCommerce.
* **Wishlist**: Kalium's wishlist switched on and its page picked, in **Kalium** -> **Settings** -> **Shop**.
* **Compare**: **Compare** switched on in the same place.
* **Section**: Template Parts switched on.

The footer has no **Menu Trigger**, since the menu panels open from the header. [Elements](../../builder/elements.md) describes the Core elements, the header's [Elements](../header/header-layout/elements.md) page the Site and Shop ones, and [Menu](../header/header-layout/menu.md) the **Menu** in full.

### The copyright line

Most templates print the copyright line with a **Text** element whose **Content** is this shortcode:

```
[kalium_site_info]
```

It prints the copyright sign, the current year, your site's title and the theme credit. To change the wording or drop the credit, click the **Text** element's name in the dock and give the shortcode a `display` of your own:

```
[kalium_site_info display="{copyright} {year} {site_title}. All rights reserved."]
```

`{copyright}`, `{year}`, `{site_title}` and `{theme_credits}` are replaced with their values, and the year updates itself. Plain text in place of the shortcode works too. Kalium's other shortcodes are on [Shortcodes](../../other/shortcodes.md).

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Footer -> Global Footer on the Standard template, then click the Text element's name in the dock. Show: the Text element's settings with Content holding [kalium_site_info], and the copyright line in the preview above it; crop out the Customizer's sidebar. Caption: "The copyright line is a Text element".
{% endhint %}

### Widgets in the footer

Build the footer from the elements above: a **Heading** titles a column, and **Text**, **Menu** and **Social Icons** fill it. A new site has no footer widget areas.

A site updated from Kalium 4 keeps **Footer Widget Area 1 (Legacy)** to **Footer Widget Area 6 (Legacy)** if any of them holds widgets or its footer shows one. A **Widget Area** element prints the widgets of one area:

1. Click the **+** on a column's title bar, then **Widget Area**.
2. In **Widget Area**, pick an area, for example **Footer Widget Area 1 (Legacy)**. **Default** prints nothing in a footer.
3. Optional: set **Widgets Per Row**, from 1 to 6 for each device, to set the widgets side by side.
4. Click **Publish**.
5. Go to **Appearance** -> **Widgets**, open the same area, add blocks to it and click **Update**.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Footer -> Global Footer on a site updated from Kalium 4, then click a Widget Area element's name in the dock. Show: the element's settings with Widget Area on Footer Widget Area 1 (Legacy), its help text and Widgets Per Row; crop out the Customizer's sidebar. Caption: "Widget Area settings".
{% endhint %}

The element can show any other widget area as well. [Widget Areas](../sidebars/widget-areas.md) lists them all.

With the layout in place, give the footer its colors and spacing in [Styling](styling.md).
