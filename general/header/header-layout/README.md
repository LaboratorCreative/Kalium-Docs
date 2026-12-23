---
description: >-
  Lay out a header in its Header Layout: the Top Row, Main Row and Bottom Row,
  their columns and settings, and per-device editing.
---

# Header Layout

**Header Layout** is where you build a header from rows, columns and elements. This page covers the header's three rows, the Top Row (the strip above the main header), the header's row and column settings, and editing per device.

The builder works the same way in every layout Kalium offers. Adding, moving, hiding and removing elements, the dock, templates and saving are covered once, in [How the Builder Works](../../../builder/README.md).

***

### Open Header Layout

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to edit.
3. The builder opens in the dock along the bottom of the preview.

**Header Layout** is first in the header's **General** tab, as a card with **Hide Builder** and the first four templates. **All Templates** opens the rest in the dock. See [Templates](../templates.md).

<figure><img src="../../../.gitbook/assets/header-layout-overview.png" alt="The Customizer at Header -> Global Header, with the Header Layout card in the sidebar and the dock below the preview showing the Top, Main and Bottom rows; the Main row holds a column with the Logo and a column with the Menu, Menu Trigger, Search and Cart"><figcaption><p>Appearance -> Customize -> Header -> Global Header</p></figcaption></figure>

***

### The three rows

Every header has three rows, in this order:

| Row | Typical use |
| --- | --- |
| **Top Row** | A thin strip above the header, for contact details, social icons, a language switcher or account links |
| **Main Row** | The logo and the main menu |
| **Bottom Row** | A second line under the main row, for example a menu below a centered logo |

The rows are fixed. You can't add, remove or reorder them. Each row holds up to 6 columns, and each column holds elements. In the dock, their title bars read **Top**, **Main** and **Bottom**.

A row with no columns, or with only empty columns, prints nothing, so it takes no space on the site. A new header fills only the **Main Row**, with a **Logo** column and a **Menu** column. The **Top Row** and **Bottom Row** start empty.

To take a row out for a while without emptying it, open its settings with the cog on its title bar and click **Hide**. A hidden row isn't printed.

***

### The Top Row

The **Top Row** is the header's top bar. Fill it like any other row.

1. Open **Header Layout**.
2. On the **Top Row**'s title bar, click **+** (**Add Column**). Add a second column if you want content on both sides.
3. Click the **+** on a column's title bar, or click an empty column, and pick an element, for example **Text**, **Social Icons** or **Menu**.
4. Change the element's settings.
5. Click **Publish**.

To start from a ready-made top bar, apply the **Top Bar** template. It holds **Date** and a line of text on the left and **Social Icons** on the right, above a logo, a menu and a search icon. See [Templates](../templates.md).

The **Top Row** is styled for a top bar:

* Its text is smaller than the rest of the header.
* A **Button** in it is small.
* The icons of **Search**, **Cart**, **Wishlist**, **Compare** and **My Account** take the row's text size, unless you set their own **Icon Size**.

#### Choose the devices it shows on

1. Click the cog on the **Top Row**'s title bar.
2. In the **Content** tab, under **Responsive**, set **Visible On** to the devices you want: **Desktop**, **Tablet** and **Mobile**.
3. Click **Publish**.

The Top Row in the **Top Bar** and **Shop** templates shows on **Desktop** and **Tablet** only.

#### Style it

The **Top Row** has the same settings as every header row. Its background, colors and border are in its settings:

* **Style** tab -> **Colors**: **Text**, **Headings**, **Links** and **Menu Links**.
* **Style** tab: **Background**.
* **Advanced** tab: **Border**, **Padding** and **Min Height** (under **Size**).

See [Row settings](#row-settings) below.

***

### Columns

Columns sit side by side in a row. In the header, a column lays out its elements side by side, centered vertically.

A column's settings include:

* **Width**: **Auto**, **Content Fit**, a span of the twelve, or **Custom** with a **Custom Width**.
* **Gap**: the space between the column's elements.
* **Horizontal Alignment** and **Vertical Alignment**: where the elements sit in the column.
* **Direction**: set it to stack the elements instead of laying them side by side.
* **Background**.

To split a column, add a **Row** inside it. To group a few elements inside a column, use **Group**. See [Elements](../../../builder/elements.md).

***

### Spacing between items

The header spaces its items with one gap, 24px (1.5rem). It's the space between columns, between the elements in a column, between the items of a **Menu** and between **Social Icons**.

Set it at any level. A level you leave empty takes the gap from the level above:

1. A row's **Horizontal Gap**, for everything in the row.
2. A column's **Gap**, for the elements in that column.
3. A **Menu**'s **Gap** or a **Social Icons** element's **Gap**, for its own items.

***

### Row settings

Click the cog on a row's title bar to open its settings. A header row has the settings every row has, covered in [How the Builder Works](../../../builder/README.md#row-settings), and a few of its own.

{% tabs %}
{% tab title="Content" %}
* **Horizontal Gap** and **Vertical Gap**: the space between the row's columns, per device. In the header, **Horizontal Gap** also spaces the items inside the row (see [Spacing between items](#spacing-between-items)).
* **Container Width** and **Max Container Width**, in the **Container** section: how wide the row's content runs, from the site's width to the full window.
* **Visible On**, in the **Responsive** section: the devices the row shows on.
{% endtab %}

{% tab title="Style" %}
* **Colors**: **Text**, **Headings**, **Links**, and **Menu Links**, with **Normal**, **Hover** and **Active**. **Menu Links** colors the **Menu**, **Language Switcher**, **Cart**, **Wishlist**, **Compare** and **My Account** elements in the row, unless an element sets its own colors.
* **Background**: a color, gradient or image, per device.
* **Sticky Header**: the row's look while the header is stuck: **Background Color**, **Text**, **Links**, **Menu Links**, **Border Bottom**, **Box Shadow**, **Padding** and **Shrink**. Shown only while the header's **Sticky Header** is on. See [Sticky Header](../sticky-header.md).
* **Transparent Header**: the row's look while the header is transparent: **Background**, **Text**, **Links**, **Menu Links** and **Border**. Shown only while the header's **Transparent Header** is on. See [Transparent Header](../transparent-header.md).
{% endtab %}

{% tab title="Advanced" %}
The settings every element shares, from **Margin** and **Padding** to **Custom CSS**. See [Element Settings](../../../builder/element-settings.md).

A row's height comes from **Min Height**, under **Size**. The **Main Row** of every template is 140px tall on desktops, 110px on tablets and 85px on phones, and the **Top Row** is 45px once it holds a column.
{% endtab %}
{% endtabs %}

<figure><img src="../../../.gitbook/assets/header-layout-row-colors.png" alt="The Main row's settings in the dock, Style tab, with the Colors section open showing Text, Headings, Links and Menu Links"><figcaption><p>A header row's Style tab, Colors section</p></figcaption></figure>

***

### Editing per device

Many settings hold a separate value for desktop, tablet and mobile, and show a device icon beside their name.

1. Pick a device with the device buttons at the bottom of the Customizer, or with the device icon beside a setting.
2. Change the setting.
3. Repeat for the other devices.

A device you leave empty takes the value of the larger one. The dock follows the device you preview, so column widths and alignment show as they will on that device.

To show a row, a column or an element on some devices only, use its **Visible On**.

At and below its mobile breakpoint, 768px by default, the header hands over to its mobile menu. The **Menu** hides there unless **Mobile** is on in its **Visible On**, and a **Menu Trigger** or the menu's own toggle opens the mobile menu. See [Mobile Menu](../mobile-menu.md).

***

### Elements

The header offers the builder's core elements, such as **Text**, **Heading**, **Button**, **Group** and **Section**, and its own: **Logo**, **Menu**, **Menu Trigger**, **Search**, **Social Icons**, **Date**, **Breadcrumb** and **Language Switcher**, and **My Account**, **Cart Totals**, **Cart**, **Wishlist** and **Compare** with WooCommerce. **Widget Area** isn't offered in the header. It's in the footer and the menu panels.

{% content-ref url="elements.md" %}
[elements.md](elements.md)
{% endcontent-ref %}

The **Menu** element has a page of its own:

{% content-ref url="menu.md" %}
[menu.md](menu.md)
{% endcontent-ref %}

***

### When the header layout doesn't behave

<details>

<summary>I can't delete a row.</summary>

The three rows are fixed. Remove the columns inside it, or hide it with **Hide** in its settings.

</details>

<details>

<summary>An element is grayed out in the list.</summary>

**Cart**, **Cart Totals** and **My Account** need WooCommerce. **Wishlist** needs Kalium's [wishlist](../../../post-types/woocommerce/general-settings/wishlist.md) turned on, with its page picked. **Compare** needs [Compare](../../../post-types/woocommerce/general-settings/compare.md) turned on. **Language Switcher** needs WPML, Polylang or TranslatePress.

</details>

<details>

<summary>The Top Row is missing on phones.</summary>

Check the row's **Visible On**. The **Top Bar** and **Shop** templates leave out **Mobile**.

</details>

<details>

<summary>The menu disappears on phones.</summary>

Below the mobile breakpoint the header shows the mobile menu's toggle instead. To keep a Menu there, turn on **Mobile** in its **Visible On**.

</details>

<details>

<summary>My changes aren't on the site.</summary>

Click **Publish**. The preview updates as you work, but nothing is saved until you publish.

</details>
