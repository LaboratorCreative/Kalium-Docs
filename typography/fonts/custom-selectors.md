---
description: Apply a font to the parts of the page you name, with its own sizes per device.
---

# Custom Selectors

**Custom Selectors**, on a font's edit screen, apply the font to the parts of the page you name: a predefined entry or a CSS selector of your own. Each row can also set text transform, size, line height and letter spacing, per device. This page covers adding rows, the predefined entries, and which style wins when a font and a Customizer setting meet.

{% hint style="info" %}
For most text you don't need a custom selector. **Appearance** -> **Customize** -> **Styling** -> **Typography** sets the site's base font, headings, buttons and form text, and each builder element has its own **Typography**. Use custom selectors for anything those don't reach.
{% endhint %}

***

### Add a custom selector

{% stepper %}
{% step %}
#### Open the font

1. Go to **Kalium** -> **Typography**.
2. Click the font's name to open it.
{% endstep %}

{% step %}
#### Add a row and its selector

1. Under **Custom Selectors**, click **Add New Selector**.
2. Click the **CSS Selector** field of the new row.
3. Choose a predefined entry from the list, or type a CSS selector, such as `.my-class`, and press Enter.
{% endstep %}

{% step %}
#### Set the variant and sizes

1. In **Font Variant**, choose the variant to apply.
2. Optional: set **Text Transform**, **Font Size**, **Line Height** and **Letter Spacing**.
{% endstep %}

{% step %}
#### Save the font

Click **Save Changes**.
{% endstep %}
{% endstepper %}

<figure><img src="../../.gitbook/assets/custom-selectors-row.png" alt="Custom Selectors with one row; Add New Selector (1), the CSS Selector holding Headings and .my-class (2), the Font Variant (3) and the Font Size (4) are marked"><figcaption><p>Custom Selectors</p></figcaption></figure>

One row can hold several selectors. A row whose **CSS Selector** is empty is dropped when you save.

#### The row's fields

* **CSS Selector**: predefined entries and your own selectors. A comma-separated list you type is split into one selector each.
* **Font Variant**: the variant the row applies. **- Inherit -** applies no font: the row then sets only its sizes and transform, and the text keeps the font it already had.
* **Text Transform**: **TT** (Uppercase), **Tt** (Capitalize) or **tt** (Lowercase). Click the selected one again to clear it.
* **Font Size**, **Line Height** and **Letter Spacing**: a number and a unit, **PX**, **EM**, **REM**, **PT**, **VW** or **%**. New fields start on the **Default Unit** set in **Kalium** -> **Settings** -> **Typography**.

Drag a row by its handle to change its order. Rows print in that order, so a later row wins over an earlier one where both style the same thing.

#### Sizes per device

The device buttons above the table switch between **General**, **Tablet** and **Mobile**. **Text Transform**, **Font Size**, **Line Height** and **Letter Spacing** keep one value per device:

* **General** applies everywhere.
* **Tablet** applies at 992px wide and below. An empty field takes the General value.
* **Mobile** applies at 768px wide and below. An empty field takes the Tablet value.

***

### Predefined entries

The **CSS Selector** list offers named entries, so you don't need to know the theme's markup:

| Entries | What they cover |
| --- | --- |
| **:root**, **Paragraphs**, **Headings**, **Bold**, **Blockquotes**, **Form Inputs** | General page parts. **Headings** is H1 to H6 together. |
| **Base Font**, **Headings - H1** to **Headings - H6** | The page body, and one heading level each. |
| **Button - Standard**, **Button - Extra Small**, **Button - Small**, **Button - Large**, **Button - Extra Large** | Theme buttons, all sizes or one. |
| **Sidebars - Widgets Title**, **Sidebars - Widgets Content** | Widgets in the page sidebar. |
| **Page Title - Page Title**, **Page Title - Page Description**, **Page Title - Breadcrumbs** | Page titles, their descriptions, and breadcrumb trails. |
| **Search Results - Title**, **Search Results - Description** | The search results page's cards. |
| **Blog Page - Card Title**, **- Card Excerpt**, **- Card Meta** | Blog post cards. |
| **Post Page - Title**, **- Meta**, **- Author Info Title**, **- Author Info Description**, **- Related Posts Title**, **- Post Navigation**, **- Comments Title**, **- Commenter Name** | Parts of a single post. |
| **Shop Page - Card Title**, **- Card Price**, **- Card Description**, **- Category Title** | Product and category cards. |
| **Product Page - Title**, **- Price**, **- Related Title**, **- Tabs**, **- Tabs Titles** | Parts of a single product. |
| **Portfolio Page - Card Title**, **- Card Subtitle**, **- Category Filter** | Portfolio cards and filters. |
| **Project Page - Title**, **- Subtitle**, **- Description**, **- Checklist Title**, **- Navigation** | Parts of a single project. |

**:root** sets values on the page root. Body text doesn't take its font from there, since the page body sets its own. For the site's main font, use **Base Font** in the Customizer, or **Sitewide** under **Apply Font**.

{% hint style="info" %}
**Entries marked "(removed)".** Nineteen header and footer entries, such as **Header - Menu (removed)** and **Footer - Widgets Title (removed)**, name parts of the old header and footer, which Kalium 5 no longer prints. They apply to nothing. They're listed only on a row that already uses one, so you can see what the row used to style. Style the header and footer with their elements' **Typography** instead. See [Element Settings](../../builder/element-settings.md).
{% endhint %}

***

### How fonts and Customizer settings meet

Your fonts' styles print first. The settings in **Appearance** -> **Customize** -> **Styling** -> **Typography** print after them, so where both style the same selector, the setting wins once it holds a value of its own:

* A **Sitewide** font gives way to **Base Font**.
* A **Headings** font, or a row on **Headings**, gives way to **Headings Font**.
* A row on **Headings - H2** or `h2` gives way to **H2**, and the same for the other levels.

**A setting left at its default prints nothing, so your font wins there.** For example, a font on **Headings** shows its own weight over the theme's default heading weight, and a row on `h2` shows its own size over the default H2 size.

**The first change to a setting takes over all of it.** Change only **Headings Font**'s letter spacing, and the Customizer saves that setting whole, with its default weight and line height. From then on those print too, over the font's own. Check the preview as you change a setting.

**A row on Button - Standard wins whatever the order.** It also sets the values the theme's buttons read, on the buttons themselves, so the **Buttons** setting reaches only what the row leaves unset.

Between two of your fonts, the one printed later wins. Fonts print in order of source (Google, Premium, Adobe, Self-Hosted, External, then System fonts), then by name. A font placed **After page renders (Inside &lt;body&gt;)** prints after the rest.

{% content-ref url="../../styling/typography.md" %}
[typography.md](../../styling/typography.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>My font doesn't show</summary>

Check that the font is **Active**, that the row's **Font Variant** isn't **- Inherit -**, and that a Customizer setting isn't styling the same text. Then clear your caches.

</details>

<details>

<summary>My size is ignored</summary>

A Customizer setting you changed, another row, or an element's own **Typography** is styling the same text after it. An element's **Typography** in the builder is the simpler place to change that element.

</details>

<details>

<summary>Mobile sizes don't apply</summary>

Switch to **Mobile** with the device buttons and set the value there. An empty Mobile field takes the Tablet value, and an empty Tablet field the General one.

</details>
