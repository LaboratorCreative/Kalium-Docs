---
description: >-
  The Header section of the Customizer: the Global Header, custom headers, and
  what each header's settings hold.
---

# Header

Every header in Kalium is built in the Customizer with the builder. This page shows how the **Header** section is organized and points you to the page for each part of it.

To open it, go to **Appearance** -> **Customize** -> **Header**.

<figure><img src="../../.gitbook/assets/header-list.png" alt="The Header section of the Customizer, listing Global Header, a custom header named Page Header (4.x) with its switch, and the Add Header button"><figcaption><p>Appearance -> Customize -> Header</p></figcaption></figure>

***

### The list of headers

The **Header** section is a list:

* **Global Header**, always first. It shows on every page that no other header takes.
* **Custom headers** you add, each with its own switch. A custom header shows only where its Display Conditions match.
* **Add Header**, at the end, which creates a new custom header.

Click a header's name to open its settings. Each header has its own layout, sticky and transparent behavior, mobile menu, menu panels and style, so two headers can look and behave differently.

{% content-ref url="custom-headers.md" %}
[custom-headers.md](custom-headers.md)
{% endcontent-ref %}

***

### Inside a header

A header's settings have two tabs, **General** and **Style**.

#### General

* **Header Layout**: the header's rows, columns and elements, edited in the builder along the bottom of the preview. See [Header Layout](header-layout/README.md).
* **Templates**: ready-made layouts to start from, under **Header Layout** and in the dock's **Templates** tab. See [Templates](templates.md).
* **Sticky Header**: keeps the header on screen as the page scrolls. See [Sticky Header](sticky-header.md).
* **Transparent Header**: lays the header over the top of the page's content. See [Transparent Header](transparent-header.md).
* **Mobile Menu**: what the header shows at and below its mobile breakpoint. See [Mobile Menu](mobile-menu.md).
* **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu**, under **Off-Canvas**: the panels a **Menu Trigger** opens. Each one is listed only while the header's layout holds a Menu Trigger that opens it. See [Menu Panels](menu-panels.md).
* **Display Conditions**, on custom headers only: where the header shows. See [Custom Headers](custom-headers.md).

#### Style

The **Style** tab styles the header as a whole: **Background**, **Text**, **Links**, **Border**, **Box Shadow** and **Margin Bottom**. Rows and elements have style settings of their own. See [Styling](styling.md).

***

### The logo

The logo is the **Logo** element in **Header Layout**. It shows the logo set in **Appearance** -> **Customize** -> **General** -> **Brand**, or an image of its own. See [Brand and Logo](../../styling/brand-and-logo.md) and [Elements](header-layout/elements.md).

***

### Per-page settings

Each page, post and portfolio item can hide the header or show the Global Header, and change its transparent and sticky behavior and its logo. These settings are in the **Header** panel of the Kalium sidebar in the block editor. See [In-Page Options](in-page-options.md).

{% hint style="info" %}
Updating from Kalium 4? The update rebuilds your Kalium 4 header as the **Global Header**. See [What Changes](../../getting-started/migrating-from-kalium-4-to-5/what-changes.md).
{% endhint %}
