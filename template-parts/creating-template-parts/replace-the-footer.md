---
description: >-
  Build a footer in the block editor, Elementor or WPBakery and use it on the
  pages you choose, in place of the footers from the Customizer.
---

# Replace the Footer

A **Footer** template part is a footer you build like a page and show on the pages its Display Conditions match, such as a landing page with nothing but a copyright line. This page covers building one, its **Footer Settings**, and how it relates to the Customizer's footers and a page's own Footer setting.

Where a Footer template part matches, it **replaces** the Customizer's footer: the **Global Footer** and every footer you added in **Appearance** -> **Customize** -> **Footer**.

{% hint style="info" %}
To build a footer with Kalium's builder instead, add a custom footer in the Customizer. It can show on the pages you choose too. See [Custom Footers](../../general/footer/custom-footers.md).
{% endhint %}

***

### Build a footer

{% stepper %}
{% step %}
#### Create the footer

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Footers** tab.
3. Click **Add New**. **Footer** is already selected in the dialog.
4. Click **Create Footer**.
{% endstep %}

{% step %}
#### Name and build it

1. Enter a title that says where it's used, for example *Minimal Landing Footer*.
2. Build the footer in the block editor, Elementor or WPBakery: columns of links, a newsletter form, a logo, a copyright line.

<figure><img src="../../.gitbook/assets/footer-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Set conditions and settings

1. Click the Kalium icon at the top right of the editor. The **Footer Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition** and set where the footer shows.
3. Set the **Footer Settings** you need. See [Footer Settings](#footer-settings).
{% endstep %}

{% step %}
#### Publish

Click **Publish**.
{% endstep %}
{% endstepper %}

Visit a page your conditions match to see the new footer.

{% hint style="info" %}
To keep a copyright year current, use `[date format="Y"]`. See [Shortcodes](../../other/shortcodes.md).
{% endhint %}

A footer with no display conditions shows nowhere. Some common conditions:

* **One landing page**: **Singular Content** -> **Is** -> **Single Page**, then choose the page.
* **Every blog post**: **Singular Content** -> **Is** -> **Single Post**.
* **The whole shop**: **WooCommerce** -> **Is** -> **Shop Archive**, and a second condition **WooCommerce** -> **Is** -> **Product Page**, joined with **OR**.

<figure><img src="../../.gitbook/assets/footer-2.jpg" alt=""><figcaption></figcaption></figure>

{% content-ref url="../settings/display-conditions.md" %}
[display-conditions.md](../settings/display-conditions.md)
{% endcontent-ref %}

***

### Footer Settings

The **Footer Settings** panel shows while **Wrap with Container** is on in **Container Settings**, which it is for a new footer.

<figure><img src="../../.gitbook/assets/footer-3.jpg" alt=""><figcaption></figcaption></figure>

* **Fixed Footer**: the footer stays in place and the page content slides up off it as visitors scroll, so the footer is revealed underneath. It's fixed on every device. Best on short pages.
* **Effect**: shows while **Fixed Footer** is on. The animation as the footer is revealed: **None**, **Fade** or **Slide**.

***

### A page's Footer setting

The **Footer** setting in a page's Kalium sidebar (**Inherit**, **Show** or **Hide**) acts on the Customizer's footers only. **A Footer template part that matches the page still shows when the page is set to Hide.** To keep the template part off that page, change its display conditions.

See [A page's Footer setting](../../general/footer/custom-footers.md#a-pages-footer-setting) and [Kalium Sidebar](../../other/kalium-sidebar.md).

A **Page** template part can hide it: a matching Page part with **Show Footer** off shows no footer, a Footer template part included. See [Replace a Page](replace-a-page.md).

***

### Things to know

<details>

<summary>Your Customizer footer stops applying on those pages</summary>

If a footer change in the Customizer doesn't show on some pages, a Footer template part is very likely matching them.

</details>

<details>

<summary>The footer shows on more pages than expected</summary>

Conditions joined with **OR** widen the match; **AND** narrows it. Check which one joins your conditions.

</details>

<details>

<summary>The wrong footer shows</summary>

When more than one Footer template part matches a page, only the first one shows.

</details>

<details>

<summary>Nothing shows</summary>

Check that the part is published, not **Disabled**, and has at least one condition.

</details>

To stop a footer without deleting it, point at it in the Template Parts list and click **Disable**. **Enable** turns it on again.
