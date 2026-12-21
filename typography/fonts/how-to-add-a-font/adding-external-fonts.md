---
description: Add a font from another service by pasting the URL of its stylesheet.
---

# Adding External Fonts

An External font comes from a stylesheet another service hosts, one that holds `@font-face` rules. This page adds one by its URL and sets up its variants.

***

### Add the font

{% stepper %}
{% step %}
#### Choose External Fonts

1. Go to **Kalium** -> **Typography**.
2. Click **Add Font**.
3. Under **Font Source**, choose **External Fonts**.
4. Click **Continue**.
{% endstep %}

{% step %}
#### Paste the stylesheet URL

1. Paste the stylesheet's address into **Font Stylesheet URL:**.
2. Check the variants that appear below the field. Kalium reads them from the stylesheet as soon as you paste a URL.

<figure><img src="../../../.gitbook/assets/adding-external-fonts-edit.png" alt="Edit Font for an External font with Font Stylesheet URL filled, two Font Variant boxes, the Fetch font variants and Add font variant buttons, and the preview"><figcaption><p>Edit Font: External</p></figcaption></figure>

For example, to add Merriweather from Google's own stylesheet, the URL is `https://fonts.googleapis.com/css2?family=Merriweather`.
{% endstep %}

{% step %}
#### Save the font

1. Optional: under **Apply Font**, tick where the font applies.
2. Click **Save Changes**.
{% endstep %}
{% endstepper %}

Then pick the font in **Appearance** -> **Customize** -> **Styling** -> **Typography** or a builder element's **Typography**, where it's listed under **Theme Fonts**. See [How to Add a Font](README.md#use-the-font-on-your-site).

***

### Variants

Each variant is a **Font Variant** box with three fields:

* **Font Family:** the family name, as the stylesheet's `@font-face` rules write it.
* **Font Style:** **Normal** or **Italic**.
* **Font Weight:** from **Thin (100)** to **Black (900)**.

The buttons below the boxes:

* **Fetch font variants** reads the stylesheet again and replaces the variants. Kalium asks you to confirm when there are variants already.
* **Add font variant** adds an empty box, for a variant you fill in by hand.

**Remove**, in a box's title bar, deletes that variant. Drag the boxes to change their order.

{% hint style="info" %}
Variants are read only when the URL is the first thing you enter. If you change the URL of a font that has variants, click **Fetch font variants**.
{% endhint %}
