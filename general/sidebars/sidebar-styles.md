---
description: >-
  Style your sidebars from Customize -> Sidebars, add more sidebar styles with
  Display Conditions, and see which style a sidebar takes.
---

# Sidebar Styles

A sidebar style sets how a sidebar looks and whether it sticks while the page scrolls. This page covers the global style, every style option, adding more styles with their own Display Conditions, and how a **Widget Area** element takes a style.

***

### The global style

Every site starts with one style, the global one. Go to **Appearance** -> **Customize** -> **Sidebars** to edit it.

While it's the only style, the **Sidebars** section shows its options directly, with **Duplicate** (the copy icon) in the title bar. Once you add a style, the section lists the styles instead, and the global one is named **Global Sidebar Style**.

**Global Sidebar Style** applies on every page that no other style matches. It has no switch and no Display Conditions, and you can't rename or delete it.

***

### Style options

Each style has the same options, on a **General** tab and a **Style** tab. **Type** decides which of the others show: options marked *(Type 2)* below show only when **Type** is **Type 2**.

#### General tab

<figure><img src="../../.gitbook/assets/sidebars-1.jpg" alt="" width="321"><figcaption><p>Type</p></figcaption></figure>

* **Type**: **Type 1**, the default, is a plain sidebar with no background or border. **Type 2** puts the sidebar in a box you style in the **Container** options.
* **Inner Spacing** *(Type 2)*: the padding inside the box, from 5 to 100px. It starts on the **L** spacing token.
* **Widgets Vertical Spacing**: the space between widgets, from 0 to 100px. It starts on the **L** spacing token.
* **Separate Widgets** *(Type 2)*: gives each widget a box of its own, instead of one box around them all.

Inner Spacing, Widgets Vertical Spacing, Shadow and Border Radius can follow a style token instead of a typed value. See [Style Tokens](../../styling/style-tokens/README.md).

#### Sticky Sidebar

<figure><img src="../../.gitbook/assets/sidebars-3.jpg" alt="" width="329"><figcaption><p>Sticky Sidebar</p></figcaption></figure>

**Sticky Sidebar**, off by default, keeps the sidebar in view while the content beside it scrolls. Turn it on to show:

* **Sticky Behavior**: **Entire Sidebar** keeps the whole sidebar in view. **Widgets** keeps only the last widgets in view, and shows **Last Widgets**.
* **Last Widgets**: how many of the bottom widgets stick, from 1 to 10. It starts at 1.
* **Offset From Top**: the distance from the top of the window, or from the sticky header when there is one, from 0 to 300px.

The sidebar sticks on screens 992px wide and wider. On tablets and phones it scrolls with the page.

#### Display Conditions

A style you add has **Display Conditions** at the end of its **General** tab. See [Set where a style applies](#set-where-a-style-applies).

#### Style tab

<figure><img src="../../.gitbook/assets/sidebars-5.jpg" alt="" width="331"><figcaption><p>Text</p></figcaption></figure>

**Text**

* **Title & Text**: the color of the widget titles and of the text. They start on the site's heading and text colors, from **Styling** -> **Colors**.
* **Links**: the **Normal** and **Hover** link colors. They start on the theme's link colors.

**Typography**

* **Widgets Title** (per device): the font of each widget's title.
* **Widgets Content** (per device): the font of the widgets' content.

**Container** *(Type 2)*

* **Background**: the box's color. It starts on the **Borders** theme color.
* **Border**: the width, style and color of the box's border.
* **Shadow**: the box's shadow.
* **Border Radius**: the box's corners. It starts on the **Base** radius token.

With **Separate Widgets** on, the **Container** options and **Inner Spacing** apply to each widget's box.

<figure><img src="../../.gitbook/assets/sidebar-styles-style-tab.png" alt="A sidebar style's Style tab showing Text, Typography and the Container options Background, Border, Shadow and Border Radius"><figcaption><p>Sidebar style, Style tab</p></figcaption></figure>

***

### Add a style

{% tabs %}
{% tab title="Your first style" %}
1. Go to **Appearance** -> **Customize** -> **Sidebars**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title**, for example "Shop Sidebar".
4. Click **Duplicate**.
5. Set the new style's Display Conditions (see [Set where a style applies](#set-where-a-style-applies)).
6. Change its options.
7. Click **Publish**.

The Customizer reloads into the new style's section. **Sidebars** now lists:

* **Global Sidebar Style** first, as a link.
* Each style you added, with its on/off switch.
* **Add Sidebar Style**.

<figure><img src="../../.gitbook/assets/sidebar-styles-list.png" alt="The Sidebars section listing Global Sidebar Style, an added style named Shop Sidebar with its switch, and the Add Sidebar Style button"><figcaption><p>Appearance -> Customize -> Sidebars</p></figcaption></figure>
{% endtab %}

{% tab title="Another style" %}
1. Go to **Appearance** -> **Customize** -> **Sidebars**.
2. Click **Add Sidebar Style**.
3. Enter a **Title**.
4. In **Start from**, choose **Blank**, or the style to copy.
5. Optional: turn on **Copy display conditions** to give the new style the conditions of the one you copy.
6. Click **Create**.
7. Set the new style's Display Conditions.
8. Change its options.
9. Click **Publish**.

**Blank** starts every option at the theme's default. **Copy display conditions** shows only when you start from a style you added, since **Global Sidebar Style** has none.

To copy a style, you can also open it and click **Duplicate** in its title bar.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Adding and duplicating save at once, without **Publish**. The new style copies the **published** options of the style you start from, so publish any changes to that style first.
{% endhint %}

{% hint style="info" %}
**A style stands on its own.** An option you leave untouched in a style takes the theme's default, not the value of **Global Sidebar Style**.
{% endhint %}

***

### Set where a style applies

A style you add applies nowhere until it has at least one condition. Its section says *No display conditions set. Add at least one condition to apply this sidebar style.*

1. Open the style from the **Sidebars** list.
2. On the **General** tab, scroll to **Display Conditions**.
3. Click **Add Condition**. A new condition starts as **General Page**, **Is**, **Entire Site**, which matches every page.
4. In the first field, choose a group, for example **WooCommerce**.
5. In the second, choose **Is** or **Is Not**.
6. In the third, choose what to match, for example **Shop Archive**. Some choices add a field for a value, such as the category for **Category Archive**.
7. To add a rule, click **Add Condition** again, then pick **AND** (both must match) or **OR** (either can match).
8. Click **Publish**.

The rules are the ones a template part uses:

{% content-ref url="../../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

A style's conditions are checked on every page of the site, so a rule such as **General Page** **Is** **Entire Site** matches everywhere.

***

### Which style a sidebar takes

Kalium picks one style for each page, and every sidebar on that page takes it.

* It goes through the styles in the order of the list. **The last style that is switched on and whose conditions match wins.**
* When none matches, **Global Sidebar Style** applies.
* A style with no conditions, or switched off, never applies.

So put broad styles higher in the list and narrow ones lower. To change the order, drag a style's switch above or below another. The new order saves at once, without **Publish**, and changes your live site right away.

#### Rename, switch off or delete a style

* **Rename:** open the style, click **Rename** (the pencil) in its title bar, enter the **Title** and click **Save**.
* **Switch off:** turn off its switch in the **Sidebars** list, then click **Publish**. It keeps its options and conditions.
* **Delete:** open the style, click **Delete** (the bin) in its title bar, then confirm. Its options are removed with it.

Rename and delete save at once. The switch and the Display Conditions save with **Publish**.

***

### How a Widget Area takes a style

A **Widget Area** element in a page layout has **Sidebar Style** in its **Content** tab, on by default. It styles the widgets as set in **Sidebars**, with the page's style.

* **On:** the widgets print as a sidebar, with the style's type, spacing, sticky behavior, colors, typography and container.
* **Off:** the widgets print without a sidebar style, in the site's own colors and fonts. Use this for a widget area that isn't a sidebar, such as a row of widgets across the page.

A **Widget Area** in the footer or a menu panel has no **Sidebar Style** switch and never takes a sidebar style. Style it with the row's colors and the element's own settings.

The shop's **Filters** element has the same **Sidebar Style** switch, on by default, and each of its filters counts as one widget. See [Product Filters](../../post-types/woocommerce/product-catalog/product-filters.md).

{% content-ref url="widget-areas.md" %}
[widget-areas.md](widget-areas.md)
{% endcontent-ref %}

***

### Moving styles to another site

**Manage Options** carries your sidebar styles and their options when it exports, imports, resets or transfers the Customizer settings. See [Manage Options in Customizer](../../troubleshooting/manage-options-in-customizer.md).
