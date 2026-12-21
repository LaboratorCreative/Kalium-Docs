---
description: A single message shown across the whole store, and what to use when you need more than one line.
---

# Store Notice

The Store Notice is WooCommerce's one-line message shown on every page of your site, the place for something everyone needs to know: a sale, a shipping delay, holiday closing dates. This page covers turning it on, writing it, and placing a section when one line isn't enough.

***

### Turn on the Store Notice

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings**.
2. Click **Store Notice**.
3. Enter your message in **Store notice**.
4. Tick **Enable store notice**.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/store-notice-section.png" alt="The Store Notice section: 1 marks the Store notice text, 2 Enable store notice, ticked, 3 the notice bar along the bottom of the preview"><figcaption><p>WooCommerce -> General Settings -> Store Notice</p></figcaption></figure>

The preview shows the notice as you type. Both settings are WooCommerce's own. Kalium opens them from **General Settings**, beside WooCommerce's **Product Images** and **Checkout**.

Kalium shows the notice as a bar along the bottom of the window, in your theme's colors, with a close button on the right.

{% hint style="info" %}
**Visitors can dismiss the notice**, and it then stays hidden for them. Change the text and it shows again, even to visitors who dismissed the old one. To check it after dismissing it yourself, use a private browsing window.
{% endhint %}

***

### Writing a good notice

**Keep it to one line.** The notice is a single bar. "Free shipping on orders over $50" works; three sentences about your shipping policy don't.

**Say what it means for the customer**, not what happened internally. "Orders placed after 20 December ship in January" beats "Our warehouse is closed for the holidays."

**Turn it off when it's no longer true.** A notice about a sale that ended last month makes a shop look neglected. Untick **Enable store notice**.

The notice takes simple HTML, such as a link to your sale page.

***

### Styling it

To change how the notice looks, add CSS in a snippet or in **Appearance** -> **Customize** -> **Additional CSS**. The notice has its own class, `.woocommerce-store-notice`, so you can style it without affecting anything else.

{% content-ref url="../../other/custom-code.md" %}
[custom-code.md](../../other/custom-code.md)
{% endcontent-ref %}

***

### When you need more than one line

The Store Notice is one message, everywhere. When that isn't enough, a Template Part of type **Section** gives you the full editor and more control:

* **Rich content**: images, buttons, several lines, your own layout.
* **Chosen pages only**: the shop but not the blog, the cart but not the checkout.
* **A chosen time**: a weekend sale banner that shows on Saturday and goes on Sunday night.
* **Some visitors only**: logged-in customers, or first-time visitors.

Where you place the section depends on where it should show.

{% tabs %}
{% tab title="Above every page's content" %}
Place the section at the **Header After** location, with Display Conditions for the pages it belongs on, for example **WooCommerce** -> **Cart Page**. It shows below the header, outside the page's layout, on the store's pages and everywhere else alike.

{% content-ref url="../../template-parts/settings/placement.md" %}
[placement.md](../../template-parts/settings/placement.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Inside a store page" %}
To show the section inside the Product Catalog, a product page, the cart, the checkout or the account, for example right above the cart's table, add a **Section** element to that page's layout and pick the section in it. Turn on **Respect Its Conditions** to let the section's own Display Conditions decide where it shows.

A section placed at a WooCommerce location inside these layouts, such as **Cart Before**, doesn't show while the layout is in use. The **Section** element is the way in.

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}
{% endtab %}
{% endtabs %}

For something that needs the visitor's attention, a popup may suit better:

{% content-ref url="../../template-parts/creating-template-parts/popups.md" %}
[popups.md](../../template-parts/creating-template-parts/popups.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>The notice doesn't appear.</summary>

Check that **Enable store notice** is ticked. If you dismissed the notice yourself, try a private browsing window. The notice doesn't show on the Maintenance Mode page.

</details>

<details>

<summary>The notice shows "This is a demo store for testing purposes".</summary>

**Store notice** is empty, so WooCommerce shows its default text. Enter your own message.

</details>

<details>

<summary>The WooCommerce section is missing from the Customizer.</summary>

WooCommerce isn't active.

</details>

<details>

<summary>I want a different notice on different pages.</summary>

The Store Notice shows one message everywhere. Use a Section template part instead, as described above.

</details>
