---
description: >-
  The rules that decide which pages a template part applies to, the same rules
  the builder's Show When, views and custom headers and footers use.
---

# Display Conditions

This page covers Display Conditions: how to add them, every group and choice they offer, and how **AND** and **OR** combine them. The same rules decide where builder elements, views and custom headers and footers show.

You can create rules to include or exclude areas of your site based on the kind of page, the current post, the visitor, WooCommerce pages, the date and more, without writing any code.

Display Conditions work with every Template Part type: **Sections**, **Headers**, **Footers**, **Pages** and **Popups**. On a **Snippet** the same panel is called **Execute Conditions**, and it decides when the code runs.

***

### How to add conditions

While editing a Template Part:

1. Click the **Kalium icon** in the top-right corner to open the settings panel.
2. Scroll to the **Display Conditions** section.
3. Click **Add Condition**.\
   ![](../../.gitbook/assets/conditions.jpg)
4. In the first field of **Condition 1**, choose a group, for example **General Page**.\
   ![](../../.gitbook/assets/conditions-1.jpg)
5. In the second field, choose the operator, for example **Is** or **Is Not**.
6. In the third field, choose what to match, for example **Entire Site**.
7. If the choice asks for more, such as specific posts, a taxonomy or a date, fill in the fields that appear below it.
8. Publish or update the Template Part.

{% hint style="warning" %}
**A part with no conditions is never shown.** Add at least one. On a Snippet, an empty **Execute Conditions** list means the code runs everywhere it's allowed to. On a Section placed at **Size Guide**, it means the products no other [size guide](../../post-types/woocommerce/general-settings/size-guide.md) matches.
{% endhint %}

***

### Operators

Most conditions offer two operators:

* **Is**: the condition matches on the selected target.
* **Is Not**: the condition matches everywhere except the selected target.

Some conditions offer more:

* **Meta**, **URL Query String** and **Referrer URL** add **Starts With**, **Ends With**, **Matches Regex** and **Not Matches Regex**.
* **Specific Date** and **Specific Time** add **Before**, **After**, **On or Before** and **On or After**.
* The **Current Post** choices **Featured Image**, **Type**, **Format**, **Status**, **Author** and **Term** read **Has** and **Has Not** instead of **Is** and **Is Not**.

When you choose several items in one condition, for example three categories, the condition asks whether the page is any of them. So **Is Not** with three categories excludes all three.

{% hint style="info" %}
Example:

* **General Page** **Is** **Front Page**: only on the front page.
* **General Page** **Is Not** **Front Page**: everywhere except the front page.
{% endhint %}

***

### Condition groups

There are nine groups, listed here in the order the first field shows them.

{% tabs %}
{% tab title="General Page" %}
| **General Page** | **Where it applies** |
| --- | --- |
| Entire Site | Every page of your site |
| Front Page | The homepage of your WordPress site |
| Blog Page | The page that lists your latest posts |
| 404 Error Page | The "Page Not Found" screen |
| Search Page | Search results pages |
| Any Single Entry | Any single post, page, portfolio item, product or other entry. **Is Not** **Any Single Entry** matches every other page, such as archives, the search page and the 404 page |
| Maintenance Mode Page | The maintenance page, while Maintenance Mode is on |
{% endtab %}

{% tab title="Archive" %}
| **Archive** | **Where it applies** |
| --- | --- |
| Blog Archive | The blog page and the blog's category, tag, date and author archives |
| Date Archive | Archives by day, month or year |
| Author Archive | Pages listing posts by an author |
| Custom Post Type Archive | The archive of a post type you choose, for example Portfolio or Products |
{% endtab %}

{% tab title="Taxonomy" %}
| **Taxonomy** | **Where it applies** |
| --- | --- |
| Category Archive | Blog category archives. Choose categories, or leave the field empty for any category |
| Tag Archive | Blog tag archives. Choose tags, or leave the field empty for any tag |
| Custom Taxonomy Archive | Choose a taxonomy, such as Product Categories or Portfolio Categories, then the terms, or leave them empty for any term |
{% endtab %}

{% tab title="Singular Content" %}
| **Singular Content** | **Where it applies** |
| --- | --- |
| Single Post | Single blog posts. Choose posts, or leave the field empty for any post |
| Single Page | Single pages. Choose pages, or leave the field empty for any page |
| Custom Post Type Single | Choose a post type (for example Portfolio or Products), then specific entries, or leave them empty for any entry of that type |
| Attachment | Media attachment pages |

Singular Content only matches on a single entry. On an archive, a Singular Content rule doesn't match with either operator, so **Single Page** **Is Not** "Contact" doesn't match the blog's archive. Use **General Page** -> **Any Single Entry** when you need "every single entry" or "every page that isn't one".
{% endtab %}

{% tab title="Current Post" %}
| **Current Post** | **Where it applies** |
| --- | --- |
| Featured Image | Whether the current post has a featured image |
| Type | The post type of the current post |
| Meta | A custom field (meta key and value) on the current post |
| ID | A specific post ID |
| Format | The post format |
| Status | The post status |
| Author | The post's author |
| Term | A taxonomy term on the current post. A term also matches its child terms |
| Sticky | Whether the post is sticky |

**Current Post reads the post being shown at that moment, not the page.** On a single post or page, that's the page's own entry. Inside a list of posts it's each card's post: a part placed at **Loop Card Before**, or an element inside a card, tests each card's post with Current Post, while Singular Content still tests the page. For example, a part at **Loop Card Before** with **Current Post** -> **Sticky** **Is** shows only above sticky posts' cards.
{% endtab %}

{% tab title="User" %}
| **User** | **Where it applies** |
| --- | --- |
| Logged In | Visitors who are logged in |
| Logged Out | Visitors who are not logged in |
| User Role | Logged-in users with a role you choose, such as Administrator, Editor, Subscriber or Customer |
{% endtab %}

{% tab title="WooCommerce" %}
| **WooCommerce** | **Where it applies** |
| --- | --- |
| Product Page | Single product pages |
| Shop Archive | The main shop page |
| Product Category Archive | Product category archives |
| Product Tag Archive | Product tag archives |
| Cart Page | The cart page |
| Checkout Page | The checkout page |
| My Account Page | The customer account area |

**Product Category Archive** and **Product Tag Archive** match the pages that list products, not the products. For the products of a category or a tag, use **Current Post** -> **Has** -> **Term**.

{% hint style="info" %}
The WooCommerce group is always listed, but its conditions only match while WooCommerce is active. With WooCommerce deactivated, a WooCommerce condition doesn't match with either operator, so a rule such as **Cart Page** **Is Not** hides the part everywhere.
{% endhint %}
{% endtab %}

{% tab title="Date & Time" %}
| **Date & Time** | **Where it applies** |
| --- | --- |
| Specific Date | Compares today's date with the date you pick. Use **Is** for that day only, or **Before**, **After**, **On or Before** and **On or After** for a range |
| Specific Time | Compares the current time of day with the time you set. **Before** and **After** are the useful operators here, since **Is** matches only that exact minute |
| Specific Days | The weekdays you choose, for example Saturday and Sunday |

Dates and times use your site's timezone from **Settings** -> **General**.
{% endtab %}

{% tab title="Custom Condition" %}
| **Custom Condition** | **Where it applies** |
| --- | --- |
| PHP Callback | Enter the name of a PHP function. The condition matches when it returns true |
| URL Query String | A query key and value in the page address, for example `utm_campaign` and `summer` for `?utm_campaign=summer` |
| Referrer URL | The address of the page or site the visitor came from |
{% endtab %}
{% endtabs %}

***

### Logical operators: AND / OR

Every condition after the first carries its own **OR** / **AND** toggle, shown just above it. **OR** is the default.

<div align="left"><figure><img src="../../.gitbook/assets/logical-conditions.jpg" alt="" width="112"><figcaption></figcaption></figure></div>

The toggle controls how that condition joins the one before it:

* **AND**: this condition and the one above it must both match.\
  _Example: on the **Cart Page** **AND** only for **Logged In** visitors._
* **OR**: this condition starts a fresh alternative, and the part appears if any alternative matches.\
  _Example: on the **Front Page** **OR** the **Blog Page**._

Because the toggle is per condition, you can mix them. A run of conditions joined by **AND** has to match as a whole, and an **OR** begins the next run. Four conditions joined AND, OR, AND read as "(1 and 2) or (3 and 4)".

***

### Where else these rules work

The same groups, choices and **AND** / **OR** logic are used across Kalium, in the same editor:

* **Builder elements:** an element's **Show When**, in the Advanced tab's **Display Conditions** section, shows it only where its rules match. With no rules the element always shows. See [Element Settings](../../builder/element-settings.md).
* **Views:** a view of a builder page, such as an extra **Archive Page** or **Product Page** layout, shows where its Display Conditions match. See [Views](../../builder/views.md).
* **Custom headers and footers:** a header or footer you add in **Appearance** -> **Customize** -> **Header** or **Footer** shows where its Display Conditions match.

A view, custom header or custom footer with no conditions shows on no page, just like a template part.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

{% content-ref url="../../builder/element-settings.md" %}
[element-settings.md](../../builder/element-settings.md)
{% endcontent-ref %}
