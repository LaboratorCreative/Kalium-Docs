---
description: >-
  Replace a whole page, such as the 404 page or an archive, with a page you
  design yourself, and choose whether it keeps the header and footer.
---

# Replace a Page

A **Page** template part replaces the whole content of the pages its Display Conditions match, with a page you design. This page covers building one, its **Page Settings**, and when a builder view is the better choice.

It suits pages WordPress generates and that have no entry in **Pages** to edit: the 404 page, category and tag archives, author archives. The most common use is a 404 page with your branding, a search box and a few links.

A Page template part replaces the content completely, where a Section adds to it.

***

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

Click **Publish**.
{% endstep %}
{% endstepper %}

To test it, open an address on your site that doesn't exist, such as `yoursite.com/this-page-is-not-real`.

Until the part has a display condition, the sidebar warns *Requires Display Conditions to take effect.* A Page part with no conditions replaces nothing.

***

### Choose which pages it replaces

For a Page part, the display condition is the choice of page:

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
Set conditions carefully: a Page part replaces every page they match, including pages laid out with the builder, such as the Search Page or the store's pages.
{% endhint %}

{% content-ref url="../settings/display-conditions.md" %}
[display-conditions.md](../settings/display-conditions.md)
{% endcontent-ref %}

***

### Page Settings

<figure><img src="../../.gitbook/assets/replace-page-2.jpg" alt=""><figcaption></figcaption></figure>

* **Show Header**: keeps the site header above the page. On by default.
* **Show Footer**: keeps the site footer below the page. On by default.

Turn both off for a blank canvas with only your content, such as a landing page or a "coming soon" page.

Turned off, they hide every header or footer on the matched pages: the Customizer's, and a Header or Footer template part that matches the same page. See [Replace the Header](replace-the-header.md) and [Replace the Footer](replace-the-footer.md).

***

### A Page part or a builder view

Pages, the blog, your custom post types, the Search Page and the store are laid out with the builder. To give some of those pages a different layout, add a view with its own Display Conditions. A view keeps Kalium's elements, such as the Posts Loop, and is edited in the Customizer. See [Views](../../builder/views.md).

Use a Page template part for a page you'd rather design in the block editor, Elementor or WPBakery, or for one no layout covers, such as the 404 page.

The Search Page has its own layout and settings in **Appearance** -> **Customize** -> **Search Page**. See [Search Page](../../post-types/search-page.md).

***

### Things to know

<details>

<summary>Nothing changed</summary>

Check that the part is published, not **Disabled**, its **Type** is **Page**, and it has a condition.

</details>

<details>

<summary>The page still shows its old content under yours</summary>

The **Type** is **Section**, which adds to a page. Set it to **Page**.

</details>

<details>

<summary>Two Page parts match the same page</summary>

Only the first one shows. Narrow the conditions so each one matches its own pages.

</details>