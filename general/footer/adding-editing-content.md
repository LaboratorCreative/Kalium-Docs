---
description: >-
  Build a footer from rows you add, add columns and elements, edit the
  copyright line, and fill widget areas from the Widgets screen.
---

# Adding and Editing Content

A footer is built in its **Footer Layout**, from rows, columns and elements. This page covers the footer's rows, adding columns and elements, the elements a footer offers, the copyright line, and the widget areas you fill from **Appearance** -> **Widgets**.

The builder works the same way in every layout. [How the Builder Works](../../builder/README.md) covers the dock, moving and hiding elements, saving and per-device editing.

***

### Open the footer's layout

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Click **Global Footer**, or a footer you added.

The builder opens in a dock under the preview, showing the footer's rows. **Hide Builder**, in the sidebar, folds the dock down when you need more of the preview.

<figure><img src="../../.gitbook/assets/adding-editing-content-footer-builder.png" alt="The Global Footer's docked builder showing the Standard template's row, with a Text element in the first column and Global Social Icons in the second, and the Add Row or Group button under it"><figcaption><p>Footer builder</p></figcaption></figure>

***

### The rows

A footer is a list of rows, each named **Row** in the dock, and groups. Each row holds up to 6 columns, and every other element goes in a column or a group.

* **Add a row:** click **Add Row or Group**, at the end of the layout, then **Row**. The new row is added below the others, empty.
* **Add a group:** click **Add Row or Group**, then **Group**. A group holds elements without columns, stacked as in a column until you set its **Direction**, and takes a row's **Container Width** and colors.
* **Reorder rows:** drag a row by its title bar.
* **Remove a row:** open its settings with the cog on its title bar and click **Remove**. What the row holds goes with it.

A row with nothing in it prints nothing. Each row that holds something gets some space above and below it, which its own **Padding** replaces.

To hide a whole row without emptying it, open its settings and click **Hide**.

***

### Add a column

1. On the row's title bar, click the **+** (**Add Column**). On an empty row, you can click the row itself.
2. Repeat for each column you need.
3. Click **Publish**.

Columns sit side by side and share the row's width. Each shows its **Width** beside its name in the dock. To set it:

1. Click the cog on the column's title bar.
2. In **Width**, choose a value for the device you're previewing.
3. Click **Publish**.

| Width | The column |
| --- | --- |
| **Auto** | Shares the room left in the row with the other Auto columns. The default |
| **Content Fit** | Is as wide as what it holds. The dock calls it **Fit** |
| **1/12** to **12/12** | Spans that many twelfths of the row |
| **Custom** | Is as wide as **Custom Width**, a percent of the row's content width |

Click **Auto** or **Fit** beside a column's name to swap the two for the device you're previewing.

A column takes any element except another column. To split a column, add a **Row** inside it, which holds columns of its own.

***

### Add an element

1. Click the **+** on a column's title bar, or click an empty column.
2. Optional: type in the **Search...** field to filter the list.
3. Click the element. It's added at the end of the column, and its settings open.
4. Change its settings.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/adding-editing-content-add-list.png" alt="The add list open on a footer column, scrolled to show the last Core elements and the Site and Shop groups, with the column's plus button marked 1"><figcaption><p>Add list on a footer column</p></figcaption></figure>

A column stacks its elements from top to bottom. To lay them side by side, set the column's **Direction** to **Row**, or put them in a **Group**.

#### Elements in the footer

| Group | Elements |
| --- | --- |
| **Core** | **Row**, **Group**, **Heading**, **Text**, **Image**, **Button**, **Breadcrumb**, **Social Icons**, **Search**, **Section**, **Widget Area**, **Date** |
| **Site** | **Logo**, **Menu**, **Language Switcher** |
| **Shop** | **Payment Icons**, **My Account**, **Cart Totals**, **Cart**, **Wishlist**, **Compare** |

* **Menu Trigger** isn't offered in the footer. The menu panels open from the header.
* **Language Switcher** is grayed out until WPML, Polylang or TranslatePress is active, and the **Shop** elements, except **Payment Icons**, until WooCommerce is. **Wishlist** also needs Kalium's wishlist on with its page picked, and **Compare** needs **Compare** on, both in **Kalium** -> **Settings** -> **Shop**.
* **Section** places a Section template part, and is grayed out while Template Parts is off.

The Core elements and [Payment Icons](../../builder/elements.md#payment-icons) are described on [Elements](../../builder/elements.md), the Site and other Shop elements on [Header Elements](../header/header-layout/elements.md), and **Menu** in depth on [Menu](../header/header-layout/menu.md). The settings every element shares, such as **Margin**, **Padding**, **Visible On** and **Custom CSS**, are on [Element Settings](../../builder/element-settings.md).

***

### Start from a template

Instead of building the footer up yourself, you can apply one of the seven footer templates and change it. Applying a template replaces the whole layout. See [Footer templates](README.md#footer-templates).

***

### The copyright line

Most footer templates print the copyright line with a **Text** element whose **Content** is this shortcode:

```
[kalium_site_info]
```

It prints the copyright sign, the current year, your site's title and the theme credit. To change the wording, or to remove the theme credit:

1. Open the footer.
2. In the dock, click the **Text** element's name to open its settings.
3. In **Content**, give the shortcode a `display` of your own, for example:

   ```
   [kalium_site_info display="{copyright} {year} {site_title}. All rights reserved."]
   ```

4. Click **Publish**.

`{copyright}`, `{year}`, `{site_title}` and `{theme_credits}` are replaced with their values. The year updates itself. You can also replace the shortcode with plain text.

{% content-ref url="../../other/shortcodes.md" %}
[shortcodes.md](../../other/shortcodes.md)
{% endcontent-ref %}

***

### Widgets in the footer

A **Widget Area** element prints the widgets of one of the site's widget areas. Use it to fill part of the footer from **Appearance** -> **Widgets**, with blocks, images, forms and anything else the block editor or a plugin offers.

#### Place a widget area

1. Open the footer.
2. Click the **+** on a column's title bar.
3. Click **Widget Area**.
4. In **Widget Area**, choose the area, for example **Footer Widget Area 1**.
5. Optional: set **Widgets Per Row** for each device, from 1 to 6.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/adding-editing-content-widget-area.png" alt="A Widget Area element's settings in the footer builder, with Widget Area set to Footer Widget Area 1, its help text, and Widgets Per Row"><figcaption><p>Widget Area settings</p></figcaption></figure>

{% hint style="warning" %}
Pick an area in **Widget Area**: its **Default** choice is a page layout's own widget area, which a footer doesn't have, so it prints nothing here.
{% endhint %}

In the dock, the element is named by the area it shows.

Kalium registers six areas for the footer, **Footer Widget Area 1** to **Footer Widget Area 6**. A Widget Area element can show any of the site's widget areas, those six included.

{% content-ref url="../sidebars/widget-areas.md" %}
[widget-areas.md](../sidebars/widget-areas.md)
{% endcontent-ref %}

#### Add the widgets

1. Go to **Appearance** -> **Widgets**.
2. Open the widget area, for example **Footer Widget Area 1**.
3. Add blocks to it.
4. Click **Update**.

<figure><img src="../../.gitbook/assets/adding-editing-content-footer-widgets.png" alt="Appearance -> Widgets with Footer Widget Area 1 open, holding a Group block with the store address"><figcaption><p>Appearance -> Widgets</p></figcaption></figure>

You can also edit widgets in **Appearance** -> **Customize** -> **Widgets**. Once a widget area is placed in the footer, its content changes from the Widgets screen alone, with no change to the footer's layout.

If you need help adding widgets, see [Adding widgets to your sidebar](../sidebars/troubleshooting-sidebar.md#adding-widgets-to-your-sidebar).

#### Widgets in columns

A widget area stacks its widgets by default. **Widgets Per Row** lays them out in columns instead, a separate number for each device. For example, a widget area holding four **Group** blocks with **Widgets Per Row** at 4 on desktops shows them side by side, then two per row on tablets with a value of 2.

{% hint style="info" %}
Don't confuse these with the footer's **Column** elements. Columns divide a row of the footer, while **Widgets Per Row** arranges the widgets inside one widget area.
{% endhint %}

***

### Common questions

<details>

<summary>My footer is empty.</summary>

A row prints nothing until a column in it holds an element. If the footer uses a **Widget Area**, check that the area has widgets in **Appearance** -> **Widgets**, and that the element has an area chosen in **Widget Area**.

</details>

<details>

<summary>My footer doesn't appear at all.</summary>

Check that the **Global Footer**'s switch is on, or that a footer you added matches the page. Then check the page's own **Footer** setting in the Kalium sidebar, and whether a Footer template part replaces the footer there. See [Which footer shows](custom-footers.md#which-footer-shows).

</details>

<details>

<summary>My changes show on some pages but not others.</summary>

Another footer is winning on those pages: a footer you added whose conditions match, or a Footer template part. See [Custom Footers](custom-footers.md).

</details>

{% content-ref url="../../template-parts/creating-template-parts/replace-the-footer.md" %}
[replace-the-footer.md](../../template-parts/creating-template-parts/replace-the-footer.md)
{% endcontent-ref %}
