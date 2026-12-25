---
description: >-
  Apply a font from its own edit screen: to the whole site, to headings or
  paragraphs, or to the parts of the page you name, with sizes per device.
---

# Apply Font and Custom Selectors

A font can apply itself from its own edit screen. **Apply Font** puts it on the whole site, on headings or on paragraphs. **Custom Selectors** put it on the parts of the page you name, with sizes per device. Both are optional: most text is set in **Appearance** -> **Customize** -> **Styling** -> **Typography** and on builder elements, and these two are for what those don't reach.

### Apply Font

1. Go to **Kalium** -> **Typography** and click the font's name.
2. Under **Apply Font**, tick **Sitewide** (the default font for the page), **Headings** (H1 to H6) or **Paragraphs** (paragraphs and plain text).
3. Choose the variant that box uses from its list.
4. Click **Save Changes**.

<figure><img src="../../.gitbook/assets/how-to-add-a-font-apply-font.png" alt="Apply Font on a font's edit screen with its Optional subtitle and the Sitewide, Headings and Paragraphs boxes"><figcaption><p>Apply Font</p></figcaption></figure>

### Add a custom selector

{% stepper %}
{% step %}
#### Add a row and its selector

1. On the font's edit screen, under **Custom Selectors**, click **Add New Selector**.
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

#### The row's fields

* **CSS Selector**: predefined entries and your own selectors, as many as you need in one row. A row whose **CSS Selector** is empty is dropped when you save.
* **Font Variant**: the variant the row applies. **- Inherit -** applies no font: the row then sets only its sizes and transform, and the text keeps the font it already had.
* **Text Transform**: **TT** (Uppercase), **Tt** (Capitalize) or **tt** (Lowercase). Click the selected one again to clear it.
* **Font Size**, **Line Height** and **Letter Spacing**: a number and a unit, **PX**, **EM**, **REM**, **PT**, **VW** or **%**.

Drag a row by its handle to change its order. A later row wins over an earlier one where both style the same thing.

#### Sizes per device

The device buttons above the table switch between **General**, **Tablet** and **Mobile**. **Text Transform**, **Font Size**, **Line Height** and **Letter Spacing** keep one value per device:

* **General** applies everywhere.
* **Tablet** applies at 992px wide and below. An empty field takes the General value.
* **Mobile** applies at 768px wide and below. An empty field takes the Tablet value.

### Predefined entries

The **CSS Selector** list offers named entries, so you don't need to know the theme's markup.

{% hint style="warning" %}
Screenshot needed: Kalium -> Typography, open a font, add one Custom Selectors row and click its CSS Selector field. Show: the open list of predefined entries with a few groups visible; crop out Apply Font above and Advanced Options below. Caption: "The predefined entries".
{% endhint %}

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

**:root** sets values on the page root, and body text doesn't take its font from there. For the site's main font, use **Base Font** in the Customizer, or **Sitewide** under **Apply Font**.

A header or footer entry marked **(removed)**, such as **Header - Menu (removed)**, applies to nothing. It's listed only on a row that already uses it. Style the header and footer with their elements' **Typography** instead. See [Element Settings](../../builder/element-settings.md).

### When a font and a Customizer setting style the same text

Your fonts' styles print first and the settings in **Styling** -> **Typography** print after them, so a setting wins once it holds a value of its own:

* A **Sitewide** font gives way to **Base Font**.
* A **Headings** font, or a row on **Headings**, gives way to **Headings Font**.
* A row on **Headings - H2** or `h2` gives way to **H2**, and the same for the other levels.

A setting left at its default prints nothing, so your font shows there. A font on **Headings** shows its own weight over the theme's default heading weight, and a row on `h2` its own size over the default H2 size.

{% hint style="warning" %}
The first change to a setting saves all of it. Change only **Headings Font**'s letter spacing, and its default weight and line height are saved too, and print over the font's own. Set **Weight** and **Line Height** in the setting as well when the font's are the ones you want.
{% endhint %}

A row on **Button - Standard** is the exception: it wins whatever the order, and the **Buttons** setting reaches only what the row leaves unset.

Between two of your fonts, the one printed later wins. Fonts print in order of source (Google, Premium, Adobe, Self-Hosted, External, then System fonts), then by name. A font placed **After page renders (Inside &lt;body&gt;)** prints after the rest.

A font that applies itself loads on every page. [Font Loading](font-loading.md) covers where the others load, and how.
