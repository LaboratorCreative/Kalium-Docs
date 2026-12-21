---
description: >-
  See your site's colors, type, links, buttons, forms, spacing and logo on one
  page, and open the Customizer section behind each.
---

# Style Guide

The Style Guide is a page on your site that shows your styling in one place, as your **Styling** settings render it. This page covers what it shows, how to open it, and who can see it.

<figure><img src="../.gitbook/assets/style-guide-page.png" alt="The Style Guide page with its menu of sections and the Colors and Typography sections"><figcaption><p>The Style Guide page</p></figcaption></figure>

***

### Open the Style Guide

{% tabs %}
{% tab title="From the dashboard" %}
1. Go to **Kalium** -> **Home**.
2. Under **Quick Links**, click **Style Guide**.
{% endtab %}

{% tab title="From the Customizer" %}
1. Go to **Appearance** -> **Customize** -> **Styling**.
2. Open a section, for example **Typography**.
3. Click **Preview Style Guide** (the book icon) in the section's title bar.

The preview loads the Style Guide at that section, so you see your changes there as you make them. The button is on **Styling** itself and on these sections:

* **Style Tokens** and its groups
* **Colors**
* **Typography**
* **Links**
* **Buttons**
* **Forms**
* **Layout**
* **General** -> **Brand**

<figure><img src="../.gitbook/assets/style-guide-preview-button.png" alt="The Typography section's title bar in the Customizer, with the Preview Style Guide button marked 3"><figcaption><p>Styling -> Typography, Preview Style Guide</p></figcaption></figure>
{% endtab %}

{% tab title="By its address" %}
You can also type the address yourself: your site's address followed by `/?style-guide`, for example `https://example.com/?style-guide`. Add a section name to open the page there, for example `/?style-guide=buttons`.
{% endtab %}
{% endtabs %}

***

### What it shows

The page has a menu at the top that stays in view as you scroll. It links to each section and marks the one you're reading. The house icon takes you back to your site's home page.

| Section | Shows |
| --- | --- |
| **Colors** | **Palette**, your base colors, and **In Use**, the colors of **Text**, **Links**, **Headings**, **Borders** and **Background** |
| **Typography** | **Headings** H1 to H6, **Body** text with bold, italic, a link, inline code, a list and small text, and a **Quote** |
| **Links** | The same links as **Styled Links** and **Plain Links**: in a paragraph, in a list and in a title |
| **Buttons** | **Variants** (Primary, Secondary, Outline, Link), **States** (Hover, Active, Focus, Disabled) and **Sizes** (Large, Standard, Small) |
| **Forms** | A sample **Form** with text fields, a select, a text area, a checkbox, radio buttons and a button, and field **States** (Focus, Valid, Invalid, Disabled) |
| **Layout** | **Block Spacing**: blocks with the space between them shaded |
| **Logo** | Your site logo |

Each section has a **Customize** link that opens the Customizer at the section that edits it, with the Style Guide in the preview. The links are hidden when the Style Guide is already in the Customizer preview.

The page shows no header or footer. Its sample form doesn't send anything.

***

### Who can see it

Only users who can manage options, administrators on a standard site, can open the Style Guide. Anyone else who loads the same address sees your site's home page as usual.

The page tells search engines not to index it, and it isn't cached.

{% hint style="info" %}
The **Style Guide** quick link shows to every user who can open the Kalium dashboard. A user who can edit theme options but isn't an administrator gets the home page from it.
{% endhint %}

The Style Guide works with or without pretty permalinks.

{% content-ref url="typography.md" %}
[typography.md](typography.md)
{% endcontent-ref %}

{% content-ref url="../getting-started/customizer.md" %}
[customizer.md](../getting-started/customizer.md)
{% endcontent-ref %}
