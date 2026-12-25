---
description: >-
  Give part of the site a footer of its own with a custom footer, and see
  which footer a page gets.
---

# Custom Footers

A custom footer takes the **Global Footer**'s place on the pages its Display Conditions match: a bare footer on the checkout, for example, or a fuller one for the shop.

Custom footers work like the views of a page layout. Duplicating, reordering, renaming, switching off and deleting are the same and are described on [Views](../../builder/views.md), and the rules a condition can use are on [Display Conditions](../../builder/display-conditions.md).

### Add a custom footer

1. Go to **Appearance** -> **Customize** -> **Footer** and click **Add Footer**.
2. Enter a **Title**, for example "Shop Footer".
3. In **Start from**, pick **Blank**, **Global Footer** or another custom footer.
4. Click **Create**. The Customizer reloads into the new footer.
5. Under **Display Conditions**, at the end of the **General** tab, click **Add Condition** and build the rule, for example **WooCommerce**, **Is**, **Checkout Page**.
6. Change the footer's layout in the dock.
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/custom-footers-add-footer-dialog.png" alt="The Add Footer dialog with the Title "Shop Footer", Start from set to Blank, and the Cancel and Create buttons"><figcaption><p>Add Footer</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/custom-footers-display-conditions.png" alt="A custom footer named Shop Footer, General tab, with Display Conditions holding one rule: WooCommerce, Is, Checkout Page, and the Add Condition button below it"><figcaption><p>Display Conditions</p></figcaption></figure>

A custom footer with no condition shows nowhere. Footers differ from views in three ways:

* **Blank** starts from the **Standard** template with the default colors. To start from your current footer, pick **Global Footer**.
* A copy takes the layout, the **Fixed Footer** settings and the **Style** tab of the footer it starts from.
* The **Global Footer** has a switch but no conditions, and can't be renamed, deleted or moved from the top of the list.

### Which footer a page gets

Kalium picks one footer for each page, in this order:

1. A Footer template part whose conditions match the page. It replaces every footer of the Customizer.
2. The last custom footer in the list that is switched on and whose conditions match.
3. The **Global Footer**, while its switch is on.
4. No footer.

A page's own **Footer** setting changes steps 2 and 3. **Hide** removes the Customizer's footer from that page, and **Show** brings the **Global Footer** back while its switch is off. A matching Footer template part shows either way. The steps are on [Footer](README.md#hide-the-footer-on-one-page), and [Header and Footer Template Parts](../../template-parts/creating-template-parts/header-and-footer-template-parts.md) covers footers built as content.

The preview shows the footer that wins on the page it displays, so browse it to a page your conditions match to see the footer you're editing.

### Reset and import

Resetting the Customizer's options deletes your custom footers, and an import replaces them with the footers in the file. Export first: see [Manage Options](../../getting-started/manage-options.md).

When the wrong footer shows, or none, see [Footer and Sidebar Problems](../../troubleshooting/footer-and-sidebar-problems.md).
