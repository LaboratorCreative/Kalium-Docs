---
description: >-
  Put a section inside a Kalium layout, a page or a widget with the Section
  element, the Content Section block, widget or element, or a shortcode.
---

# Inserting a Section

A section you insert shows exactly where you put it: in a Kalium layout, in a page's content, or anywhere a shortcode runs. It needs no Placement and no display conditions.

[Create and publish the section](README.md) first.

### Insert it

{% tabs %}
{% tab title="Kalium layout" %}
The builder's **Section** element puts a section inside a layout, a header, a footer or a menu panel. This example adds a delivery notice below **Add to Cart** on every product.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. In the dock, click the **+** at the top of the column that holds **Add to Cart**.
3. Click **Section**, in the **Core** group. It's added at the end of the column and its settings open.
4. In **Section**, choose your section.
5. Drag the element to just below **Add to Cart**.
6. Click **Publish**.

<figure><img src="../../../.gitbook/assets/placing-a-section-with-the-builder-product-page.png" alt="The Product Page layout in the builder dock with a Section element below Add to Cart (2) and its settings open, the chosen section marked (1), with Respect Its Conditions and Use Its Container"><figcaption><p>Appearance -> Customize -> WooCommerce -> Product Page</p></figcaption></figure>

In the dock, the element takes the name of the section it shows. [Building a Layout](../../../builder/building-a-layout.md) covers adding and moving elements.
{% endtab %}

{% tab title="Block editor" %}
1. Edit a page or post.
2. Click **+** and add the **Content Section** block.
3. In the block's **Select Section** panel, choose the section in **Display Section**.
4. Save the page.

<figure><img src="../../../.gitbook/assets/gutenberg-1.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/creating-a-section-content-section-block.png" alt="The Content Section block selected in the block editor, with Display Section (1) and Check Conditions (2) marked and the Edit Section button"><figcaption><p>Content Section block</p></figcaption></figure>

**Edit Section** opens the chosen section in a new tab.
{% endtab %}

{% tab title="Elementor" %}
1. Edit a page with Elementor.
2. Search the elements panel for **Content Section**. It's in the **Kalium** category.
3. Drag it into the layout.
4. In **Display Section**, choose the section.
5. Click **Publish**.

<figure><img src="../../../.gitbook/assets/elementor-2.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/creating-a-section-with-elementor-widget.png" alt="The Content Section widget panel in Elementor, with Display Section (1) and Check Display Conditions (2) marked and the Edit Section button"><figcaption><p>Content Section widget in Elementor</p></figcaption></figure>

**Edit Section** shows once a section is chosen and opens it in a new tab.
{% endtab %}

{% tab title="WPBakery" %}
1. Edit a page with WPBakery.
2. Click **Add Element**.
3. Open the **Laborator** tab and click **Content Section**.
4. In **Display Section**, choose the section.
5. Click **Save Changes**, then **Update**.

<figure><img src="../../../.gitbook/assets/creating-a-section-with-wpbakery-add-element.png" alt="WPBakery Add Element dialog with the Laborator tab (1) and the Content Section element (2) marked"><figcaption><p>WPBakery -> Add Element -> Laborator</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wpb-1.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Shortcode" %}
```
[kalium_section id="123"]
```

The **Shortcode** column of **Kalium** -> **Template Parts** shows each section's shortcode with its ID. Paste it into a widget or any field that runs shortcodes. [Shortcodes](../../../other/shortcodes.md) lists its attributes.
{% endtab %}
{% endtabs %}

Only sections can be inserted. A header, footer or page template part replaces part of the site instead.

### Let the section's conditions decide

An inserted section ignores its own display conditions and shows to everyone who sees that spot. To make the conditions count, turn on the switch where you inserted it:

| Inserted with | Switch |
| --- | --- |
| The **Section** element | **Respect Its Conditions** |
| The **Content Section** block | **Check Conditions** |
| The **Content Section** widget or WPBakery element | **Check Display Conditions** |
| The shortcode | `check_conditions="yes"` |

All of them are off by default. Turned on, a section with no conditions shows nowhere.

For example, to show a notice to logged-out visitors only: edit the section, add the condition **User** -> **Is** -> **Logged Out** and save. Then turn the switch on where the section is inserted.

### The Section element

| Setting | What it does | Default |
| --- | --- | --- |
| **Section** | The section it prints, picked from your published sections | **None**, which prints nothing |
| **Respect Its Conditions** | The section's own display conditions decide where it shows | Off |
| **Use Its Container** | Wraps the section in its own container, with the tag, classes and device visibility from its [Container Settings](README.md) | On |

It also has the settings every element shares, including **Show When**: [Element Settings](../../../builder/element-settings.md).

You'll find the element in every page layout (Pages, the blog, your custom post types, the search page and the store's pages) and in the header, the footer, the menu panels and mega menus. Cards, such as the **Post Card**, don't offer it.

While **Template Parts Extension** is off in **Kalium** -> **Settings** -> **Template Parts**, the element is grayed out and reads *Template Parts is not enabled.*

### Placement or the Section element

Use [Placement](../../settings/placement.md) for a spot outside the layouts, such as **Header After**, and the **Section** element for a spot inside one. On the store's pages the element is the way in, because most WooCommerce locations aren't offered to sections.
