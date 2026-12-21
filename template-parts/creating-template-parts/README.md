---
description: Where template parts live, how the Add New dialog creates one, and how the list is organized.
---

# Creating Template Parts

Every template part is created and managed in **Kalium** -> **Template Parts**. This page covers creating one with the **Add New** dialog, the list and its tabs, and where each type is covered in detail.

***

### Create a template part

1. Go to **Kalium** -> **Template Parts**.
2. Click **Add New**, next to the page title.
3. In the **Add New Template Part** dialog, click the type you want, for example **Section**.
4. Click **Create Section**. The button is named after the type you picked.
5. Enter a title, build the content and set the part's settings in the editor.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/creating-template-parts-add-new-dialog.png" alt="The Add New Template Part dialog with its six type cards, the Section card (1) and the Create Section button (2) marked"><figcaption><p>Kalium -> Template Parts -> Add New</p></figcaption></figure>

The dialog shows the six types as cards, each with a picture and one line on what it does. When you open it from a type's tab, such as **Headers**, that type is already selected. Otherwise **Section** is.

You can change the type later in the editor, in the **Type** setting at the top of the Kalium sidebar.

{% hint style="info" %}
**New** -> **Template Part** in the admin bar skips the dialog. A part created that way starts as a **Section**.
{% endhint %}

***

### The six types

* **Section**: content placed at a theme location, or anywhere with a shortcode or the builder's **Section** element.
* **Header**: replaces the site header wherever its conditions match.
* **Footer**: replaces the site footer wherever its conditions match.
* **Page**: replaces the whole page wherever its conditions match, such as the 404 page or a category archive.
* **Popup**: opens over the page on load, scroll, click, exit intent and more.
* **Snippet**: runs your own PHP, JavaScript or CSS on the site.

{% content-ref url="../settings/type.md" %}
[type.md](../settings/type.md)
{% endcontent-ref %}

***

### The Template Parts list

The tabs at the top of the list filter it by type: **All**, **Sections**, **Headers**, **Footers**, **Pages**, **Popups** and **Snippets**, each with its count.

<figure><img src="../../.gitbook/assets/creating-template-parts-list.png" alt="Kalium -> Template Parts on the All tab, listing template parts with their type, conditions and shortcode"><figcaption><p>Kalium -> Template Parts</p></figcaption></figure>

The columns are:

* **Type**, on **All** only: the type's picture and name. For a section or a snippet, its placement shows below it.
* **Placement**, on **Sections** and **Snippets**: where the part is placed.
* **Conditions**: the part's Display Conditions in words, or *No display conditions set*.
* **Shortcode**, on **All**, **Sections** and **Snippets**: the shortcode that prints the part.

Point at a part to see its actions. **Disable** stops it from showing without deleting it, and its status reads **Disabled**. **Enable** turns it back on. **Duplicate** makes a copy.

***

### Where each type is covered

{% content-ref url="creating-a-section/" %}
[creating-a-section](creating-a-section/)
{% endcontent-ref %}

{% content-ref url="replace-the-header.md" %}
[replace-the-header.md](replace-the-header.md)
{% endcontent-ref %}

{% content-ref url="replace-the-footer.md" %}
[replace-the-footer.md](replace-the-footer.md)
{% endcontent-ref %}

{% content-ref url="replace-a-page.md" %}
[replace-a-page.md](replace-a-page.md)
{% endcontent-ref %}

{% content-ref url="popups.md" %}
[popups.md](popups.md)
{% endcontent-ref %}

{% content-ref url="code-snippets/" %}
[code-snippets](code-snippets/)
{% endcontent-ref %}
