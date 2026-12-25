---
description: >-
  Add another header for some pages, such as the shop or a landing page: what
  a new header starts from, where it shows and which header wins.
---

# Custom Headers

A custom header is another header, shown only on the pages its **Display Conditions** match. A shop can have its own header with the cart and the account link, and a landing page one with just the logo.

**Appearance** -> **Customize** -> **Header** lists the **Global Header** first, then each custom header with its switch, then **Add Header**. Each header is complete on its own: it has its own layout, sticky and transparent settings, menu panels and **Style** tab.

<figure><img src="../../.gitbook/assets/custom-headers-list.png" alt="The Header section of the Customizer, listing Global Header, two custom headers named Page Header (4.x) and Shop Header with their switches, and the Add Header button"><figcaption><p>Appearance -> Customize -> Header</p></figcaption></figure>

Custom headers work like the views of a page layout. Adding, duplicating, reordering, renaming, switching off and deleting are described once, on [Views](../../builder/views.md). What follows is the header's own.

### Add a header

1. Go to **Appearance** -> **Customize** -> **Header** and click **Add Header**.
2. Enter a **Title**, for example "Shop Header".
3. In **Start from**, choose **Blank**, **Global Header** or one of your custom headers.
4. Click **Create**. The Customizer reloads into the new header.
5. Set its **Display Conditions**, change its layout and click **Publish**.

<figure><img src="../../.gitbook/assets/custom-headers-add-header-dialog.png" alt="The Add Header dialog with Shop Header entered as the Title and Global Header chosen in Start from, with Title, Start from and the Create button marked 1 to 3"><figcaption><p>The Add Header dialog</p></figcaption></figure>

What the new header starts from:

* **Blank** starts on the **Standard** template, with every other setting at its default.
* A header you pick is copied whole: its layout, its sticky and transparent settings, its mobile menu, its panels and its **Style** tab. Its switch and its conditions aren't copied.
* **Copy display conditions** shows when you start from a custom header, and is off to begin with. Turn it on and the copy goes live at once on the same pages. The **Global Header** has no conditions to copy.

**Duplicate**, the copy icon in a header's title bar, makes the same kind of copy. Its dialog has **Copy display conditions** too, for a custom header.

{% hint style="warning" %}
A new header saves at once, without **Publish**, and copies the published settings of the header you start from. Publish that header's pending changes first.
{% endhint %}

### Set where a header shows

A custom header shows nowhere until it has at least one condition.

1. Open the header from the **Header** list.
2. In the **General** tab, scroll to **Display Conditions**, at the end.
3. Click **Add Condition** and build the rule, for example **WooCommerce**, **Is**, **Shop Archive**.
4. Click **Publish**.

<figure><img src="../../.gitbook/assets/custom-headers-display-conditions.png" alt="The General tab of a custom header named Shop Header, with one display condition set to WooCommerce, Is, Shop Archive; the Add Condition button is marked 1 and the three fields of the rule 2 to 4"><figcaption><p>Display Conditions of a custom header</p></figcaption></figure>

A header's conditions are checked on every page of the site, so the starting rule, **General Page** **Is** **Entire Site**, matches everywhere. [Display Conditions](../../builder/display-conditions.md) lists every rule.

**Transparent Header** has **Display Conditions** of its own. Those set where the header is transparent, and have no say in where it shows.

### Which header shows

On each page, Kalium picks the header in this order:

1. A **Header** template part whose conditions match. It replaces every header there.
2. The custom headers, in the order of the list. The last one that is switched on and matches wins.
3. The **Global Header**, while its switch is on.
4. No header.

So put broad headers higher in the list and narrow ones lower, and drag a header's switch to reorder. The new order saves at once and changes the live site.

A page also has no header when its own **Header** setting is **Hide**, when a **Page** template part with **Show Header** off replaces it, and while maintenance mode is on.

To see the header you're editing, browse the preview to a page its conditions match.

### The Global Header's switch

The **Global Header** has a switch too. Turn it off and click **Publish**, and every page no custom header matches has no header. Those pages lose the mobile menu and the menu panels with it, since both belong to the header. A page a custom header matches still shows that header.

The **Global Header** can't be renamed or deleted.

### A custom header's mobile menu

A custom header's **Mobile Menu** starts with **Inherit from Global Header** on, so it shows the Global Header's mobile menu. Turn it off to give the header one of its own. See [Mobile Menu](mobile-menu.md).

### Other ways to change the header on some pages

* One page can hide the header, or show the **Global Header** while it's switched off, with the **Header** setting in the block editor's **Kalium** sidebar. See [Header Settings for One Page](in-page-options.md).
* A header built in Elementor, WPBakery or the block editor replaces Kalium's header where its conditions match. See [Header and Footer Template Parts](../../template-parts/creating-template-parts/header-and-footer-template-parts.md).

### Moving headers to another site

An export of the Customizer's options carries your custom headers, with their layouts, switches and conditions. An import replaces the ones a site has, and resetting the options deletes them all. See [Manage Options](../../getting-started/manage-options.md).

Next, the header settings a single page can change: [Header Settings for One Page](in-page-options.md).
