---
description: >-
  The ready-made header layouts, what applying one replaces, and how to start
  a header from a template.
---

# Templates

A header can start from one of Kalium's ready-made layouts, called templates. This page lists them, shows how to apply one and explains what applying one replaces.

***

### Apply a template

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to change.
3. In the **Header Layout** card, click **All Templates**. The first four are in the card itself.
4. Click a template.
5. Confirm *Replace current builder content?*.
6. Change anything you like in the **Builder** tab, which opens by itself.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/templates-header-templates.png" alt="The dock's Templates tab for the Global Header, showing nine templates: Standard, Centered, Fullscreen, Off-Canvas Side, Off-Canvas Top, Top Bar, Stacked, Shop and Call to Action"><figcaption><p>Global Header, Templates tab</p></figcaption></figure>

Until you click **Publish**, the site keeps the old layout.

***

### The templates

| Template | What it holds |
| --- | --- |
| **Standard** | The **Logo** on the left and a **Menu** on the right. A new header starts from this one. |
| **Centered** | The **Logo** centered between two **Menu** elements. |
| **Fullscreen** | The **Logo** and a **Menu Trigger** that opens the **Fullscreen Menu**. |
| **Off-Canvas Side** | The **Logo** and a **Menu Trigger** that opens the **Off-Canvas Side Menu**. |
| **Off-Canvas Top** | The **Logo** and a **Menu Trigger** that opens the **Off-Canvas Top Menu**. |
| **Top Bar** | A **Top Row** with **Date** and a line of text on the left and **Social Icons** on the right, above the **Logo**, a **Menu** and a **Search** icon. |
| **Stacked** | The **Logo** centered in the **Main Row**, above a centered **Menu** in the **Bottom Row**. |
| **Shop** | A **Top Row** with a line of text and **Cart Totals** on the left and **My Account** on the right, above the **Logo**, a **Menu**, **Search** and **Cart**. Listed only while WooCommerce is active. |
| **Call to Action** | The **Logo**, a **Menu** whose **Display** is **Buttons**, and a **Button** labeled *Get Started*. |

The text in **Top Bar**, **Shop** and **Call to Action** is placeholder text, such as a phone number. Replace it with your own.

#### On phones

* **Top Bar**, **Shop** and **Call to Action** end the main row with a **Menu Trigger** that opens the **Mobile Menu**. It shows only at and below the mobile breakpoint, as the last item on the right.
* In **Top Bar** and **Shop**, the **Top Row** shows on desktops and tablets only. In **Shop**, **Search** is hidden on phones too.
* In **Standard**, **Centered** and **Stacked**, a **Menu** turns into the mobile menu's toggle at and below the mobile breakpoint.
* In **Fullscreen**, **Off-Canvas Side** and **Off-Canvas Top**, the **Menu Trigger** shows on every device and opens its panel on phones too.

See [Mobile Menu](mobile-menu.md).

***

### What applying a template replaces

{% hint style="warning" %}
A template replaces the whole **Header Layout**: every row, column and element, and all their settings. That includes the sticky and transparent looks set on the rows and elements.
{% endhint %}

It doesn't change the header's other settings:

* **Sticky Header**, **Transparent Header** and **Mobile Menu**.
* The **Style** tab.
* The content of the **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu** panels. Each panel has its own layout and templates. See [Menu Panels](menu-panels.md).
* **Display Conditions**, on a custom header.

{% hint style="info" %}
The **Fullscreen**, **Off-Canvas Side** and **Off-Canvas Top** templates give you a **Menu Trigger**. Once the layout holds one, the panel it opens is listed under **Off-Canvas** in the header's settings, where you set its content.
{% endhint %}

To start a new custom header from a template, create it with **Start from** set to **Blank**, which uses the **Standard** template, then apply the template you want. See [Custom Headers](custom-headers.md).

For how templates work in every layout, see [How the Builder Works](../../builder/README.md#templates).
