---
description: >-
  Start a header from a template, then arrange its Top Row, Main Row and
  Bottom Row: columns, spacing, row settings and devices.
---

# Header Layout

**Header Layout** holds a header's rows, columns and elements. You edit it in the builder under the preview. Adding, moving and removing elements works as in every layout, described on [Building a Layout](../../../builder/building-a-layout.md).

### Open Header Layout

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to edit.

The builder opens in the dock, under the preview. In the sidebar, the **Header Layout** card has **Hide Builder** and the first four templates.

<figure><img src="../../../.gitbook/assets/header-layout-overview.png" alt="The Customizer at Header -> Global Header, with the Header Layout card in the sidebar and the dock below the preview showing the Top, Main and Bottom rows; the Main row holds a column with the Logo and a column with the Menu, Menu Trigger, Search and Cart"><figcaption><p>Appearance -> Customize -> Header -> Global Header</p></figcaption></figure>

### Start from a template

1. In the **Header Layout** card, click a template, or **All Templates** to see all of them in the dock.
2. Confirm *Replace current builder content?*.
3. Change what you like in the dock's **Builder** tab, which opens by itself.
4. Click **Publish**. Until then the site keeps the old layout.

<figure><img src="../../../.gitbook/assets/templates-header-templates.png" alt="The dock's Templates tab for the Global Header, showing nine templates: Standard, Centered, Fullscreen, Off-Canvas Side, Off-Canvas Top, Top Bar, Stacked, Shop and Call to Action"><figcaption><p>Global Header, Templates tab</p></figcaption></figure>

| Template | What it holds |
| --- | --- |
| **Standard** | The **Logo** on the left and a **Menu** on the right. Every new header starts here. |
| **Centered** | The **Logo** centered between two **Menu** elements. |
| **Fullscreen** | The **Logo** and a **Menu Trigger** that opens the **Fullscreen Menu**. |
| **Off-Canvas Side** | The **Logo** and a **Menu Trigger** that opens the **Off-Canvas Side Menu**. |
| **Off-Canvas Top** | The **Logo** and a **Menu Trigger** that opens the **Off-Canvas Top Menu**. |
| **Top Bar** | A **Top Row** with **Date** and a line of text on the left and **Social Icons** on the right, above the **Logo**, a **Menu** and **Search**. |
| **Stacked** | The **Logo** centered in the **Main Row**, above a centered **Menu** in the **Bottom Row**. |
| **Shop** | A **Top Row** with a line of text and **Cart Totals** on the left and **My Account** on the right, above the **Logo**, a **Menu**, **Search** and **Cart**. Listed while WooCommerce is active. |
| **Call to Action** | The **Logo**, a **Menu** shown as buttons, and a **Button** labeled *Get Started*. |

The text in **Top Bar**, **Shop** and **Call to Action** is placeholder text. Replace it with your own.

{% hint style="warning" %}
A template replaces the whole layout: every row, column and element, with their settings. The header's other settings stay: **Sticky Header**, **Transparent Header**, **Mobile Menu**, the menu panels, the **Style** tab and **Display Conditions**.
{% endhint %}

### The three rows

| Row | Typical use |
| --- | --- |
| **Top Row** | A thin strip for contact details, social icons, a language switcher or account links |
| **Main Row** | The logo and the main menu |
| **Bottom Row** | A second line, for example a menu under a centered logo |

The rows are fixed: you can't add, remove or reorder them. Each holds up to 6 columns. In the builder their title bars read **Top**, **Main** and **Bottom**.

A new header fills only the **Main Row**. The other two start empty, and a row with no columns, or only empty ones, takes no space on the site. To take a filled row out for a while, click the cog on its title bar, then **Hide**.

A row is as tall as its **Min Height** (cog -> **Advanced** -> **Size**). In every template the **Main Row** is 140px on desktops, 110px on tablets and 85px on phones, and the **Top Row** is 45px once it holds a column.

### The Top Row

The **Top Row** is the header's top bar. Its text is smaller than the rest of the header, a **Button** in it is small, and the icons of **Search**, **Cart**, **Wishlist**, **Compare**, **My Account** and **Dark Mode** take the row's text size unless you set their **Icon Size**.

To fill it, click **+** on its title bar to add a column, then add elements to the column. Or start from the **Top Bar** template. In that template and in **Shop**, the **Top Row** shows on **Desktop** and **Tablet** only. Change that in the row's **Visible On**.

{% hint style="warning" %}
Screenshot needed: apply the Top Bar template to the Global Header and open the site's front page on a desktop. Show: the header only, with the Top Row (date and text left, social icons right) above the Main Row; crop out the page below. Caption: "A Top Row above the Main Row".
{% endhint %}

### Columns

Columns sit side by side in a row, and a column lays out its elements side by side, centered vertically. Click a column's cog for its settings:

* **Width**: **Auto**, **Content Fit**, a span of the twelve, or **Custom** with a **Custom Width**.
* **Gap**: the space between the column's elements.
* **Horizontal Alignment** and **Vertical Alignment**.
* **Direction**: stacks the elements.
* **Background**.

To split a column, add a **Row** inside it. To keep a few elements together, add a **Group**.

### Spacing between items

The header spaces its items 24px apart: columns, the elements in a column, the items of a **Menu** and **Social Icons**. Change it at any of three levels, and a level you leave empty takes the one above:

1. The row's **Horizontal Gap**, for everything in the row.
2. A column's **Gap**, for its elements.
3. A **Menu**'s or a **Social Icons** element's **Gap**, for its own items.

### Row settings

Click the cog on a row's title bar.

{% tabs %}
{% tab title="Content" %}
* **Horizontal Gap** and **Vertical Gap**, per device.
* **Container Width** and **Max Container Width**: how wide the row's content runs. **Full Width** runs it across the window, and **Edge to Edge** drops the side padding too.
* **Visible On**: the devices the row shows on.
{% endtab %}

{% tab title="Style" %}
* **Colors**: **Text**, **Headings**, **Links** and **Menu Links**. **Menu Links** colors the row's **Menu**, **Language Switcher**, **Dark Mode**, **Cart**, **Wishlist**, **Compare** and **My Account** elements. [Styling](../styling.md) explains which color wins.
* **Background**: a color, gradient or image, per device.
* **Sticky Header** and **Transparent Header**: the row's look in those states, shown while the header's switch for that state is on. See [Sticky Header](../sticky-header.md) and [Transparent Header](../transparent-header.md).
{% endtab %}

{% tab title="Advanced" %}
The settings every element has, from **Margin** and **Padding** to **Custom CSS**. See [Element Settings](../../../builder/element-settings.md).
{% endtab %}
{% endtabs %}

<figure><img src="../../../.gitbook/assets/header-layout-row-colors.png" alt="The Main row's settings in the dock, Style tab, with the Colors section open showing Text, Headings, Links and Menu Links"><figcaption><p>A header row's Style tab, Colors section</p></figcaption></figure>

### Other devices

A setting with a device icon beside its name holds a value per device. [Responsive Settings](../../../other/responsive-settings.md) explains how the values fall back. To show a row, a column or an element on some devices only, use its **Visible On**.

On small screens the header hands its menu over to the mobile menu: the **Menu** hides and a toggle takes its place. See [Mobile Menu](../mobile-menu.md).

Next, the elements a column can hold: [Elements](elements.md).
