---
description: >-
  Fixes for a sidebar that doesn't show, sits in the wrong place, shows the
  wrong widgets, or ignores its sidebar style.
---

# Troubleshooting Sidebar

This page lists the common sidebar problems, each with its cause and fix. A sidebar is a **Widget Area** element in a layout, so most fixes are in the layout's builder. See [Sidebars](README.md) for how the parts fit together.

***

### The sidebar doesn't show

Work through these causes in order.

<details>

<summary>The layout has no Widget Area element</summary>

**Cause:** **Sidebars** in the Customizer only styles sidebars. A page shows a sidebar only when its layout holds a **Widget Area** element. The default templates, such as **Standard** for the blog's **Archive Page** and **Single Page**, have none.

**Fix:**

1. Go to **Appearance** -> **Customize** and open the layout, for example **Blog** -> **Archive Page**.
2. Click **Templates**.
3. Click a template with a sidebar, for example **Sidebar**.
4. Confirm *Replace current builder content?*.
5. Click **Publish**.

Applying a template replaces the whole layout. To keep your layout, add a **Widget Area** element to it instead. See [Place a widget area in a layout](widget-areas.md#place-a-widget-area-in-a-layout).

</details>

<details>

<summary>The widget area has no widgets</summary>

**Cause:** a **Widget Area** whose area has no widgets prints nothing, and a column holding nothing else isn't printed either.

**Fix:** add widgets to the area the element shows, in **Appearance** -> **Widgets**. With **Widget Area** on **Default**, that's the page's own area, for example **Blog Archive** on the blog. See [Add widgets to a widget area](widget-areas.md#add-widgets-to-a-widget-area).

</details>

<details>

<summary>The Widget Area is on Default where the page has no widget area</summary>

**Cause:** **Default** shows the page layout's own widget area. **Pages**, the store's Cart, Checkout and My Account pages, the footer and the menu panels have none, and a custom post type has one only after you switch it on. There, **Default** shows nothing.

**Fix:** open the element's settings and pick an area in **Widget Area**. For a custom post type, you can instead turn on **Archive Widget Area** or **Single Widget Area** in **Kalium** -> **Settings** -> **Custom Post Types**. See [Custom post type widget areas](widget-areas.md#custom-post-type-widget-areas).

</details>

<details>

<summary>The element or its column is hidden</summary>

**Cause:** one of these hides it:

* **Hide**, in the settings of the element, its column or its row. A hidden element isn't printed at all. In the builder, its name is grayed out, with a crossed-out eye at the end of its line.
* **Visible On** has the device turned off, on the element, its column or its row.
* **Show When** has rules that don't match the page.

**Fix:** check the element, its column and its row for each of these. A funnel beside an element's name in the dock means it has **Show When** rules. See [Element Settings](../../builder/element-settings.md#visibility-per-device).

</details>

<details>

<summary>Another view shows on that page</summary>

**Cause:** a page can have more than one view, each with its own layout. The view that wins on that page may have no **Widget Area**.

**Fix:** browse the Customizer preview to the page, then open its section. Open the view whose conditions match the page and add the **Widget Area** there. See [Views](../../builder/views.md#which-view-shows).

</details>

<details>

<summary>The shop's sidebar is hidden behind Show Filters</summary>

**Cause:** on the **Product Catalog**, a **Filters Toggle** element shows and hides the layout's Widget Area, or its **Filters** where it has them:

* With **Default State** set to **Hide Sidebar**, the widget area starts hidden.
* On tablets and phones the widget area always opens off-canvas, from the **Show Filters** button, whatever **Toggle Action** says.

**Fix:** this is expected on tablets and phones. On desktops, set the Filters Toggle's **Default State** to **Show Sidebar**, or remove the Filters Toggle to show the widget area all the time.

</details>

***

### The sidebar shows below the content on phones

**Cause:** the templates set the content and sidebar columns to **12/12** on phones, so they stack in their order in the row, sidebar last.

**Fix:** to show the sidebar above the content on phones:

1. Open the layout in the Customizer.
2. Open the sidebar column's settings.
3. Click the **Mobile** icon beside **Order**.
4. Set **Order** to **-1**, which puts the column first.
5. Click **Publish**.

To hide the sidebar on phones instead, turn off **Mobile** in the column's **Visible On**.

***

### The sidebar is on the wrong side, or the wrong width

**Cause:** the sidebar's side is the order of the columns in its row, and its width is its column's **Width**.

**Fix:**

* **Side:** drag the sidebar's column before or after the content's column in the dock. To change the side on one device only, use the column's **Order** for that device.
* **Width:** set the sidebar column's **Width**, for example **3/12**, and the content column's, for example **9/12**.
* **Gap:** set the row's **Horizontal Gap**.

***

### The sidebar shows the wrong widgets

**Cause:** the element shows another area than you expect. **Default** shows the page's own area: **Blog Archive** on the blog's archives and on the search page, **Single Post** on posts, **Shop Archive** and **Single Product** in the store.

**Fix:** open the element and pick the area in **Widget Area**. In the dock, the element is named by the area it shows.

***

### The sidebar ignores the Sidebars settings

#### Sidebar Style is off on the element

**Cause:** a **Widget Area** with **Sidebar Style** off prints its widgets without a sidebar style.

**Fix:** open the element and turn on **Sidebar Style**, in its **Content** tab.

#### Another sidebar style applies on that page

**Cause:** with more than one sidebar style, the last style switched on whose Display Conditions match the page applies. **Global Sidebar Style** applies only where no other style matches.

**Fix:** point at the sidebar in the Customizer preview and click its edit button, for example **Edit Global Sidebar Style**, to open the style that applies. Change that style, or change the styles' conditions or order. See [Sidebar Styles](sidebar-styles.md#which-style-a-sidebar-takes).

#### The option needs Type 2

**Cause:** **Inner Spacing**, **Separate Widgets** and the **Container** options (**Background**, **Border**, **Shadow** and **Border Radius**) apply to **Type 2** only.

**Fix:** set **Type** to **Type 2**.

#### The widget area is in the footer or a menu panel

**Cause:** sidebar styles apply to page layouts only. A **Widget Area** in the footer or a menu panel never takes one.

**Fix:** style it with its row's or panel's colors and the element's own settings, such as **Typography** and **Padding** on the **Advanced** tab.

***

### A sidebar style I added doesn't apply anywhere

**Cause:** one of these:

* It has no Display Conditions. A style with none applies nowhere.
* Its switch in the **Sidebars** list is off.
* A style lower in the list also matches the page, and the lower one wins.

**Fix:** open the style and add at least one condition under **Display Conditions**, turn its switch on, or drag it below the other style. Then click **Publish**.

***

### A new sidebar style lost the look of the global style

**Cause:** a style stands on its own. A style started from **Blank** takes the theme's defaults, not the values of **Global Sidebar Style**.

**Fix:** set the options in the new style, or delete it and add it again with **Start from** set to **Global Sidebar Style**.

***

### The sticky sidebar doesn't stick

**Cause:** one of these:

* The screen is narrower than 992px. The sidebar sticks on wider screens only.
* **Sticky Sidebar** is on in another style than the one that applies on the page.
* **Sidebar Style** is off on the **Widget Area**, so no sidebar style applies.
* The content beside the sidebar is no taller than the sidebar, so there's no room to stick.

**Fix:** check the style that applies on the page (see [Another sidebar style applies on that page](#another-sidebar-style-applies-on-that-page)), and that **Sticky Sidebar** is on in it. TODO(verify): whether a sidebar column built by hand needs **Direction** set to **Stack**, as the templates set it, for the sidebar to stick.

***

### Adding Widgets to Your Sidebar

Adding widgets, on the Widgets screen or in the Customizer, is covered on Widget Areas:

{% content-ref url="widget-areas.md" %}
[widget-areas.md](widget-areas.md)
{% endcontent-ref %}
