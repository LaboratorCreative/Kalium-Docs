---
description: The button that returns visitors to the top of a long page.
---

# Scroll to Top

The **Scroll to Top** button takes visitors back to the top of a page with one click.

{% hint style="warning" %}
Screenshot needed: a page of the site scrolled down to the footer, with the Scroll to Top button showing at the bottom right. Show: the button and enough of the footer to place it. Crop out the rest of the page. Caption: "The Scroll to Top button".
{% endhint %}

### Turn it on

1. Go to **Appearance** -> **Customize** -> **General**.
2. Turn on **Scroll to Top**.
3. Click the arrow beside the switch to open its settings.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/scroll-to-top-switch.png" alt="The General panel with the Scroll to Top switch turned on, marked 2, and the arrow beside it, marked 3"><figcaption><p>Appearance -> Customize -> General</p></figcaption></figure>

Once it's on, the button shows across the whole site whenever its trigger is met.

### Trigger

Two settings decide when it appears:

1. **Show on Footer**, on by default, waits until the visitor reaches the footer.
2. Turn that off and **Scroll Position** takes over, in either `%` of the page or `px` scrolled. It starts at `50%`.

<figure><img src="../.gitbook/assets/Scroll to Top Trigger.jpg" alt="" width="327"><figcaption><p>When to show the <strong>Scroll to Top</strong> button</p></figcaption></figure>

### Position and icon

* **Position**: **Bottom Right** (the default), **Bottom Left**, **Bottom Center**, **Top Right**, **Top Left** or **Top Center**.
* **Icon**: opens the icon picker. It starts on an up arrow. Pick any icon, or **Custom** for an SVG from your Media Library.
* **Visible On**, in the **Responsive** section: **Desktop**, **Tablet** and **Mobile**, all on by default.

### Style

The **Style** tab groups the button's look into four sections:

* **Color**: **Icon** and **Background**, each with a **Normal** and a **Hover** color.
* **Size & Spacing** (per device): **Size** of the button, 40px by default. **Icon Size**, **Auto** by default, which is 45% of the button. **Spacing**, the distance from the edges of the screen, which starts on the **M** spacing [style token](../styling/style-tokens/README.md).
* **Border**: **Border** and **Border Radius**. The radius starts on the **Circle** token, 50%, so the button is round.
* **Box Shadow**: **Normal** and **Hover**. A **Normal** shadow stays on hover until **Hover** sets its own.

<figure><img src="../.gitbook/assets/scroll-to-top-style-tab.png" alt="The Scroll to Top Style tab with the Color, Size & Spacing, Border and Box Shadow sections"><figcaption><p>General -> Scroll to Top -> Style</p></figcaption></figure>
