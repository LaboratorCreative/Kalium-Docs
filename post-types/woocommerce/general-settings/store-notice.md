---
description: Show one message on every page of the store, and what to use when you need more than one line.
---

# Store Notice

The Store Notice is WooCommerce's one-line message, shown on every page of your site as a bar along the bottom of the window: a sale, a shipping delay, your holiday closing dates.

### Turn on the Store Notice

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Store Notice**.
2. Enter your message in **Store notice**. It takes simple HTML, such as a link to your sale page.
3. Tick **Enable store notice**.
4. Click **Publish**.

<figure><img src="../../../.gitbook/assets/store-notice-section.png" alt="The Store Notice section: 1 marks the Store notice text, 2 Enable store notice, ticked, 3 the notice bar along the bottom of the preview"><figcaption><p>WooCommerce -> General Settings -> Store Notice</p></figcaption></figure>

The preview shows the notice as you type, in your theme's colors, with a close button on the right. Left empty, **Store notice** shows WooCommerce's default text, *This is a demo store for testing purposes*.

A visitor who closes the notice doesn't see it again until you change its text. To check it after closing it yourself, use a private browsing window. The notice doesn't show on the [Maintenance Mode](../../../other/maintenance-mode.md) page.

### When you need more than one line

The notice is one message, the same everywhere. For images and buttons, for some pages only, for a set time or for some visitors only, use a Section template part:

* To show it below the header, place the section at the **Header After** location and give it Display Conditions for the pages it belongs on. See [Placement](../../../template-parts/settings/placement.md).
* To show it inside a store page, for example above the cart's table, add a **Section** element to that page's layout and pick the section in it. Turn on **Respect Its Conditions** to let the section's own Display Conditions decide where it shows. See [Inserting a Section](../../../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).

For something that needs the visitor's attention, a [popup](../../../template-parts/creating-template-parts/popups.md) may suit better.

### For developers

The notice's class is `.woocommerce-store-notice`. Restyle it with CSS in a snippet or in **Appearance** -> **Customize** -> **Additional CSS**. See [Adding Custom Code](../../../other/custom-code.md).
