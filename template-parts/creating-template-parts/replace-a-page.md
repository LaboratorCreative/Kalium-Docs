---
description: >-
  Replace a whole page, such as the 404 page or an archive, with one you
  design yourself, and choose whether it keeps the header and footer.
---

# Replace a Page

A **Page** template part takes the place of a whole page's content. It suits pages WordPress generates and that have no entry under **Pages** to edit: the 404 page, category and tag archives, author archives. The steps below build a 404 page.

### Build a 404 page

{% stepper %}
{% step %}
#### Create the page

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Pages** tab.
3. Click **Add New**. **Page** is already selected in the dialog.
4. Click **Create Page**.
{% endstep %}

{% step %}
#### Name and build it

1. Enter a title, for example *Custom 404 Page*.
2. Build the page in the editor: a heading, a line of text, a search form and a button back to the home page.

<figure><img src="../../.gitbook/assets/replace-page.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Set the display condition

1. Click the Kalium icon at the top right of the editor. The **Page Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition**.
3. Set the condition to **General Page** -> **Is** -> **404 Error Page**.

<figure><img src="../../.gitbook/assets/replace-page-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Publish

Click **Publish**, then open an address on your site that doesn't exist, such as `yoursite.com/this-page-is-not-real`.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Screenshot needed: the front end at an address that doesn't exist, with the custom 404 Page template part published. Show: the header, the built 404 content and the top of the footer. Crop out the admin bar. Caption: "The custom 404 page".
{% endhint %}

### Choose which pages it replaces

For a Page part, the condition is the choice of page. With no condition it replaces nothing.

| To replace | Condition |
| --- | --- |
| The 404 page | **General Page** -> **Is** -> **404 Error Page** |
| Search results | **General Page** -> **Is** -> **Search Page** |
| The blog listing | **General Page** -> **Is** -> **Blog Page** |
| Category archives | **Taxonomy** -> **Is** -> **Category Archive** |
| Tag archives | **Taxonomy** -> **Is** -> **Tag Archive** |
| Author archives | **Archive** -> **Is** -> **Author Archive** |
| A custom post type's archive | **Archive** -> **Is** -> **Custom Post Type Archive** |

{% hint style="warning" %}
A Page part replaces every page its conditions match, the store's pages and the pages you laid out in the Customizer included. A new condition starts as **Entire Site**, so change it before you publish.
{% endhint %}

When two Page parts match the same page, Kalium shows one of them and there's no setting for which. Give each its own pages. [Display Conditions](../../builder/display-conditions.md) lists every rule.

### Page Settings

<figure><img src="../../.gitbook/assets/replace-page-2.jpg" alt=""><figcaption></figcaption></figure>

* **Show Header**: keeps the site header above the page. On by default.
* **Show Footer**: keeps the site footer below the page. On by default.

Turn both off for a page with nothing but your content, such as a landing page or a "coming soon" page. Off, they hide every header or footer on the matched pages, a [Header or Footer template part](header-and-footer-template-parts.md) included.

### A Page part or a view?

Pages, the blog, your custom post types, the search page and the store are laid out in the Customizer. To give some of those pages a different layout, add a [view](../../builder/views.md): it keeps Kalium's elements, such as the posts list, and you edit it with a live preview.

Use a Page template part for a page you'd rather design in the block editor, Elementor or WPBakery, or for one no layout covers, such as the 404 page.
