---
description: >-
  Put a section inside a builder layout with the Section element, such as on a
  product page, and choose whether its display conditions apply.
---

# Placing a Section with the Builder

The builder's **Section** element prints a section at its spot in a layout. This page covers its settings, where it's offered, and placing a section on the product page.

<figure><img src="../../../.gitbook/assets/placing-a-section-with-the-builder-product-page.png" alt="The Product Page layout in the builder dock with a Section element below Add to Cart (2) and its settings open, the chosen section marked (1), with Respect Its Conditions and Use Its Container"><figcaption><p>Appearance -> Customize -> WooCommerce -> Product Page</p></figcaption></figure>

***

### Place a section on the product page

This example adds a section, such as a delivery notice, below **Add to Cart** on every product.

{% stepper %}
{% step %}
#### Create the section

Create and publish the section in **Kalium** -> **Template Parts**. See [Creating a Section](README.md). It needs no Placement, and no display conditions unless you turn on **Respect Its Conditions**.
{% endstep %}

{% step %}
#### Open Product Page

1. Go to **Appearance** -> **Customize** -> **WooCommerce**.
2. Click **Product Page**.
{% endstep %}

{% step %}
#### Add the Section element

1. In the dock, click the **+** at the top of the column that holds **Add to Cart**.
2. Click **Section**. It's added at the end of the column, and its settings open.
3. In **Section**, choose your section.
{% endstep %}

{% step %}
#### Move it and publish

1. Drag the element to just below **Add to Cart**.
2. Click **Publish**.
{% endstep %}
{% endstepper %}

The section now shows below **Add to Cart** on every product that uses this layout. In the dock, the element takes the name of the section it shows.

[How the Builder Works](../../../builder/README.md) covers adding, moving and removing elements.

***

### The Section element's settings

* **Section**: the section it prints. The list holds your published sections by title. **None** is the default and prints nothing.
* **Respect Its Conditions**: the section's own display conditions decide where it shows. Off by default, so the section shows wherever the element does.
* **Use Its Container**: wraps the section in its own container, with the tag, classes and device visibility from its **Container Settings**. On by default.

The element also has the settings every element shares, including its own **Display Conditions** on the **Advanced** tab. See [Element Settings](../../../builder/element-settings.md).

{% content-ref url="../../../builder/elements.md#section" %}
[#section](../../../builder/elements.md#section)
{% endcontent-ref %}

#### Show it to some visitors only

Turn **Respect Its Conditions** on to let the section decide. For example:

1. Edit the section in **Kalium** -> **Template Parts**.
2. Under **Display Conditions**, click **Add Condition**.
3. Set the condition to **User** -> **Is** -> **Logged Out**.
4. Save the section.
5. In the layout, select the Section element and turn **Respect Its Conditions** on.
6. Click **Publish**.

The section now shows only to visitors who aren't logged in. With **Respect Its Conditions** off, the section ignores its conditions and shows to everyone.
***

### Where the element is offered

The **Section** element is in the **Core** group of every builder layout:

* **Pages**: Page Layout and its views. See [Pages](../../../post-types/pages.md).
* The blog's pages and your custom post types' pages.
* **Search Page**. See [Search Page](../../../post-types/search-page.md).
* The store's pages: the shop, **Product Page**, the cart, checkout and the account pages. See [WooCommerce](../../../post-types/woocommerce/README.md).
* The header, the footer and their panels, such as the mobile menu. See [Custom Headers](../../../general/header/custom-headers.md).

It isn't offered in cards, such as the **Post Card** or the **Grid Product Card**.

{% hint style="info" %}
The element needs **Template Parts Extension** on in **Kalium** -> **Settings** -> **Template Parts**. While it's off, the element is disabled and says *Template Parts is not enabled.*
{% endhint %}

***

### Placement or the Section element

Use **Placement** for a location outside the layouts, such as **Header After**, and the Section element for a spot inside one.

On the store's pages, the Section element is the only way in. Their layouts don't print a section placed at a WooCommerce location they lay out, so the Placement list doesn't offer those locations to sections. A product's [size guide](../../../post-types/woocommerce/general-settings/size-guide.md) is an exception: it's a section placed at **Size Guide**, and opens from a link on the product's page.
