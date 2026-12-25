---
description: >-
  Set how your sidebars look and whether they stick while the page scrolls,
  and give part of the site a sidebar style of its own.
---

# Sidebar Styles

A sidebar style sets how a sidebar looks and whether it stays in view while the page scrolls. Every site has one, edited in **Appearance** -> **Customize** -> **Sidebars**, and you can add others for parts of the site.

<figure><img src="../../.gitbook/assets/sidebars-global-general.png" alt="The global sidebar style open in Appearance -> Customize -> Sidebars, General tab, with the Duplicate icon in the title bar, Type, Widgets Vertical Spacing and the Sticky Sidebar switch"><figcaption><p>Appearance -> Customize -> Sidebars</p></figcaption></figure>

In the preview, point at a sidebar and click its edit button to open the style it uses.

### General tab

<figure><img src="../../.gitbook/assets/sidebars-1.jpg" alt="" width="321"><figcaption><p>Type</p></figcaption></figure>

* **Type**: **Type 1**, the default, is a plain sidebar with no background or border. **Type 2** puts the sidebar in a box, styled with the **Container** options of the **Style** tab.
* **Inner Spacing** (shown with **Type 2**): the padding inside the box, 5 to 100px. It starts on the **L** spacing token.
* **Widgets Vertical Spacing**: the space between widgets, 0 to 100px. It starts on the **L** spacing token.
* **Separate Widgets** (shown with **Type 2**): gives each widget a box of its own in place of one box around them all. The **Container** options and **Inner Spacing** then apply to each widget's box.

{% hint style="warning" %}
Screenshot needed: a blog archive on the front end with the same three widgets, captured three times: Type on Type 1, on Type 2, and on Type 2 with Separate Widgets on. Show: the three sidebars side by side in one image, without the posts beside them. Caption: "Type 1, Type 2, and Type 2 with Separate Widgets".
{% endhint %}

### Sticky Sidebar

<figure><img src="../../.gitbook/assets/sidebars-3.jpg" alt="" width="329"><figcaption><p>Sticky Sidebar</p></figcaption></figure>

**Sticky Sidebar**, off by default, keeps the sidebar in view while the content beside it scrolls. Turned on, it shows:

* **Sticky Behavior**: **Entire Sidebar**, or **Widgets**, which keeps only the last widgets in view.
* **Last Widgets** (shown with **Widgets**): how many of the bottom widgets stick, 1 to 10. It starts at 1.
* **Offset From Top**: the distance from the top of the window, or from the sticky header when there is one, 0 to 300px.

The sidebar sticks on screens 992px wide and wider, and only beside content taller than the sidebar. In a layout you built by hand, its column also needs **Direction** set to **Stack**, as in the steps on [Widget Areas](widget-areas.md#place-a-widget-area-in-a-layout).

### Style tab

<figure><img src="../../.gitbook/assets/sidebars-5.jpg" alt="" width="331"><figcaption><p>Text</p></figcaption></figure>

| Section | Setting | What it sets |
| --- | --- | --- |
| **Text** | **Title & Text** | The **Title** and **Text** colors. They start on the site's heading and text colors |
| **Text** | **Links** | The **Normal** and **Hover** link colors. They start on the site's link colors |
| **Typography** | **Widgets Title** | The font of each widget's title, per device |
| **Typography** | **Widgets Content** | The font of the widgets' content, per device |
| **Container** (shown with **Type 2**) | **Background**, **Border**, **Shadow**, **Border Radius** | The box. **Border Radius** starts on the **Base** radius token |

<figure><img src="../../.gitbook/assets/sidebar-styles-style-tab.png" alt="A sidebar style's Style tab showing Text, Typography and the Container options Background, Border, Shadow and Border Radius"><figcaption><p>Sidebar style, Style tab</p></figcaption></figure>

A block widget has no title field, so its title is the widget's first **Heading** block. **Widgets Title** styles that heading, and the **Title** color reaches it while it's an H2, the block's default level.

**Inner Spacing**, **Widgets Vertical Spacing**, **Shadow** and **Border Radius** can follow a token in place of a typed value. See [Style Tokens](../../styling/style-tokens/README.md).

### A style for part of the site

Sidebar styles work like the views of a page layout: you add one, give it Display Conditions, and it applies where they match. The steps for adding, duplicating, reordering, renaming, switching off and deleting are on [Views](../../builder/views.md), and the rules on [Display Conditions](../../builder/display-conditions.md). What differs here:

* While the site has one style, the **Sidebars** section shows its options and no list. Add your first style with **Duplicate** (the copy icon) in the section's title bar. From then on, the section lists **Global Sidebar Style**, your styles with their switches, and **Add Sidebar Style**.
* **Global Sidebar Style** has no switch and no conditions. It applies on every page no other style matches.
* A page takes one style, the last one in the list that is switched on and matches, and every sidebar on that page uses it.
* A style stands on its own. **Blank** starts every option on the theme's default, and an option you leave untouched doesn't follow **Global Sidebar Style**. To keep the global look, start from **Global Sidebar Style** and change what should differ.

<figure><img src="../../.gitbook/assets/sidebar-styles-list.png" alt="The Sidebars section listing Global Sidebar Style, an added style named Shop Sidebar with its switch, and the Add Sidebar Style button"><figcaption><p>Appearance -> Customize -> Sidebars</p></figcaption></figure>

### What takes the style

A **Widget Area** in a page layout takes the page's style while its **Sidebar Style** switch is on, which is the default. Off, the widgets print in the site's own colors and fonts.

The shop's **Filters** element has the same switch, and each of its filters counts as one widget. See [Product Filters](../../post-types/woocommerce/product-catalog/product-filters.md). A **Widget Area** in the footer or a menu panel never takes a sidebar style.

### Reset and import

Resetting the Customizer's options deletes the styles you added, and an import replaces them with the styles in the file. See [Manage Options](../../getting-started/manage-options.md).

When a sidebar ignores its style or won't stick, see [Footer and Sidebar Problems](../../troubleshooting/footer-and-sidebar-problems.md).
