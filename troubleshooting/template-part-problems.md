---
description: Fix a section, popup, header, footer or page template part that doesn't appear, appears in the wrong place, or shows on the wrong pages.
---

# Template Part Problems

A template part shows where its **Display Conditions** match, and a section also needs a place on the page. Most parts that don't appear are missing one of the two. For snippets, see [When a Snippet Goes Wrong](../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md).

### A template part doesn't show

1. Go to **Kalium** -> **Template Parts** and read the part's **Conditions** column. "No display conditions set" means it shows nowhere. Edit the part and add a condition.
2. Check that the part isn't **Disabled**. Click **Enable** under its name.
3. Check its **Type**. A part meant to replace a page but set to **Section** adds to the page instead.
4. For a section, check **Placement**. It needs a **Location**, and the page has to reach it: a **Single Page** location doesn't print on a product.
5. For a popup, check **Popup Triggers**. It needs at least one.
6. If it shows on one device and not another, check **Visibility** in **Container Settings**, or in a popup's **Responsive** panel.

See [What are Template Parts?](../template-parts/what-are-template-parts.md).

### The Template Parts menu is missing

1. Go to **Kalium** -> **Settings** -> **Template Parts** and turn on **Template Parts Extension**.
2. If it's on, check **Hide Template Parts** in the White Label settings. See [White Label](../getting-started/theme-settings/white-label.md).

### A section doesn't show on a product, cart or checkout page

The store's pages are layouts, so most WooCommerce locations aren't offered to sections, and the ones that are print only while the layout holds their element. Insert the section in the layout instead.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** and open the page's layout.
2. Add a **Section** element where the section should show, and pick your section in it.
3. Click **Publish**.

See [Inserting a Section](../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).

### A section I inserted shows on every page

A section inserted with the builder's **Section** element shows wherever that layout does, whatever its own conditions say. Open the element and turn on **Respect Its Conditions**.

### A section prints above something it should be below

Both sit at the same location, and the lower **Priority** prints first. Edit the section and raise its **Priority** under **Placement**, for example from 10 to 20. See [Placement](../template-parts/settings/placement.md).

### A section isn't full width

The section is wrapped in the site's container. Edit it and turn off **Wrap with Container**, in **Container Settings** in the Kalium sidebar.

### A popup opened once and not again

**Show Popup**, under **Display Frequency**, limits how often one visitor sees it. Once it has shown, it waits out that period.

To test, open the site in a private browser window. If the popup opens too often, pick a longer period, such as **Once Per Week**. See [Popups](../template-parts/creating-template-parts/popups.md).

### Header changes in the Customizer don't show on some pages

A Header template part matches those pages and replaces the Customizer's header there. Footers work the same way.

1. Go to **Kalium** -> **Template Parts** and click the **Headers** tab.
2. Read each header's **Conditions** to find the one that matches the page.
3. Change its conditions, or click **Disable** under its name.

See [Header and Footer Template Parts](../template-parts/creating-template-parts/header-and-footer-template-parts.md).

### The wrong header, footer or page template part shows

Two parts of the same type match the page. Kalium shows one of them, and no setting picks which.

1. Open each part and read its **Display Conditions**.
2. Narrow them so each part matches its own pages.

See [Display Conditions](../builder/display-conditions.md).

### `[kalium_section]` or `[kalium_snippet]` shows nothing

1. Check that **Template Parts Extension** is on in **Kalium** -> **Settings** -> **Template Parts**.
2. Check the ID in the shortcode.
3. Check that the template part has the right **Type** and isn't **Disabled**.

A PHP snippet that prints nothing shows nothing, which isn't an error. See [Shortcodes](../other/shortcodes.md).
