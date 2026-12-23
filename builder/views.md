---
description: >-
  Give a page more than one layout with views, choose where each one shows
  with Display Conditions, and see which view wins.
---

# Views

A view is another layout for the same kind of page, shown where its Display Conditions match. This page covers adding, duplicating, renaming and deleting views, their conditions, which view wins, and how headers and footers use the same idea.

***

### What a view is

Each page the builder lays out starts with one view, its default. Add a view and you can, for example, give one blog category its own archive layout, or lay out a single product differently from the rest.

A view holds its own layout. On an archive page, such as the blog's **Archive Page** or the **Product Catalog**, it also holds its own cards. A view other than the default has two more things:

* **An on/off switch**, in the page's list of views.
* **Display Conditions**, the rules that decide where it shows.

Views exist on every page the builder lays out, except the header and footer, which have headers and footers of their own (see [Headers and footers](#headers-and-footers)):

| Section | Default view | Add button |
| --- | --- | --- |
| **Pages** | **Default Page** | **Add Page View** |
| **Blog** -> **Archive Page**, and a custom post type's | **Default Archive** | **Add Archive View** |
| **Blog** -> **Single Page**, and a custom post type's | **Default Single Page** | **Add Single View** |
| **Search Page** | **Default Search Page** | **Add Search View** |
| **WooCommerce** -> **Product Catalog** | **Default Catalog** | **Add Catalog View** |
| **WooCommerce** -> **Product Page** | **Default Product Page** | **Add Product Page View** |
| **WooCommerce** -> **Cart** -> **Cart Page** | **Default Cart** | **Add Cart View** |
| **WooCommerce** -> **Cart** -> **Empty Cart Page** | **Default Empty Cart** | **Add Empty Cart View** |
| **WooCommerce** -> **Checkout Page** | **Default Checkout** | **Add Checkout View** |
| **WooCommerce** -> **My Account** -> **Login/Register Page** | **Default Login/Register** | **Add Login/Register View** |
| **WooCommerce** -> **My Account** -> **Account Page** | **Default Account** | **Add Account View** |
| **WooCommerce** -> **My Account** -> **Thank You Page** | **Default Thank You** | **Add Thank You View** |

The Add button appears once a page has two views. The first view you add is a copy, made with **Duplicate**.

***

### Add your first view

{% stepper %}
{% step %}
#### Open the page's section

Go to **Appearance** -> **Customize** and open the page's section, for example **Blog** -> **Archive Page**.
{% endstep %}

{% step %}
#### Duplicate it

1. Click **Duplicate** (the copy icon) in the section's title bar.
2. Enter a **Title**, for example "News Archive".
3. Click **Duplicate**.

<figure><img src="../.gitbook/assets/views-duplicate-dialog.png" alt="The Duplicate dialog for Default Archive, with its description line, the Title field set to News Archive and the Duplicate button"><figcaption><p>Duplicate a view</p></figcaption></figure>
{% endstep %}

{% step %}
#### Set it up and publish

1. Set the new view's Display Conditions (see [Set where a view shows](#set-where-a-view-shows)).
2. Change its layout in the builder.
3. Click **Publish**.
{% endstep %}
{% endstepper %}

The Customizer reloads into the new view's section. The page's section now lists its views:

* The default view first, as a link.
* Each view you added, with its on/off switch.
* The Add button, for example **Add Archive View**.

<figure><img src="../.gitbook/assets/views-list.png" alt="Blog -> Archive Page listing Default Archive, the News Archive view with its switch, and the Add Archive View button"><figcaption><p>Blog -> Archive Page views</p></figcaption></figure>

***

### Add another view

{% stepper %}
{% step %}
#### Open the Add dialog

1. Open the page's section, for example **Blog** -> **Archive Page**.
2. Click the Add button, for example **Add Archive View**.
{% endstep %}

{% step %}
#### Create the view

1. Enter a **Title**.
2. In **Start from**, choose **Blank**, or the view to copy.
3. Optional: turn on **Copy display conditions** to give the new view the same conditions as the one you copy.
4. Click **Create**.
{% endstep %}

{% step %}
#### Set it up and publish

1. Set the new view's Display Conditions.
2. Change its layout in the builder.
3. Click **Publish**.
{% endstep %}
{% endstepper %}

**Blank** starts the view from the page's default template, not from an empty layout. **Copy display conditions** shows only when you start from a view you added, since the default view has none.

To copy an existing view, you can also open it and click **Duplicate** in its title bar.

{% hint style="warning" %}
Adding and duplicating save at once, without **Publish**. The new view copies the **published** settings of the view you start from. If that view has changes you haven't published, publish them first. A copy made with **Copy display conditions** on goes live right away, ahead of the view it copies.
{% endhint %}

{% hint style="info" %}
A copy of **Default Archive** on **Blog** -> **Archive Page**, of **Default Search Page**, or of **Default Catalog** takes the layout but not the card. Its card starts from the default template. Rebuild the card in the new view, or copy a view you added, which carries its card along.
{% endhint %}

***

### Set where a view shows

A view you add shows nowhere until it has at least one condition. Its section says *No display conditions set. Add at least one condition to show this archive view.*

1. Open the view, from the page's list.
2. Scroll to **Display Conditions**, at the end of the section.
3. Click **Add Condition**. A new condition starts as **General Page**, **Is**, **Entire Site**, which matches every page.
4. In the first field, choose a group, for example **Taxonomy**.
5. In the second, choose **Is** or **Is Not**.
6. In the third, choose what to match, for example **Category Archive**.
7. In the field that appears, choose the category, for example **Magazine**.
8. To add a rule, click **Add Condition** again, then pick **AND** (both must match) or **OR** (either can match).
9. Click **Publish**.

<figure><img src="../.gitbook/assets/views-display-conditions.png" alt="A custom Archive View's Display Conditions with one rule: Taxonomy, Is, Category Archive and the Magazine category"><figcaption><p>Archive View -> Display Conditions</p></figcaption></figure>

The rules are the ones a template part uses, with the same groups and values:

{% content-ref url="../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

A view is checked only on its own kind of page. An **Archive Page** view is only ever a candidate on the archives its section lays out, and a **Single Page** view on single posts, so a rule such as **General Page** **Is** **Entire Site** means "every page of this kind".

***

### Which view shows

On each page, Kalium goes through the views in the order of the list. **The last view that is switched on and whose conditions match wins.** When none matches, the default view shows.

* A view with no conditions never shows.
* A view switched off never shows, whatever its conditions.
* The default view has no switch and no conditions. It covers every page no other view takes.

So put broad views higher in the list and narrow ones lower. For example, on **Blog** -> **Archive Page**, take two views:

1. "All Archives", with **General Page** **Is** **Entire Site**.
2. "News Archive", below it, with **Taxonomy** -> **Category Archive** **Is** **News**.

The **News** category's archive shows "News Archive", since both match and it's lower. Every other archive of the blog shows "All Archives", and **Default Archive** shows nowhere. Swap the two and "All Archives" wins everywhere, the **News** archive included.

#### Change the order

1. Open the page's section, where the views are listed.
2. Drag a view's switch above or below another.
3. Release it.

The default view always stays first.

{% hint style="warning" %}
The new order saves at once, without **Publish**, and changes which view your live site shows right away.
{% endhint %}

***

### Rename, switch off or delete a view

{% tabs %}
{% tab title="Rename" %}
Open the view and click **Rename** (the pencil) in its title bar. Enter the **Title** and click **Save**.
{% endtab %}

{% tab title="Switch off" %}
Turn off the view's switch in the page's list, then click **Publish**. The view keeps its layout and conditions, and its pages show the next view that matches, or the default.
{% endtab %}

{% tab title="Delete" %}
Open the view and click **Delete** (the bin) in its title bar, then confirm. Its layout and settings are removed with it, and the Customizer reloads into the page's list.
{% endtab %}
{% endtabs %}

The default view can't be renamed, switched off or deleted.

Rename and Delete, like Add, Duplicate and reordering, save at once. The switch and the Display Conditions save with **Publish**, like the layout.

***

### Preview a view

The preview shows the view that wins for the page it's showing. **Show Page in Preview**, the eye icon in the section's title bar, shows a page of that kind, such as the blog's archive or the latest post, and that page may belong to another view.

To see the view you're editing, browse the preview to a page its conditions match, for example a post in the **News** category. You can click links in the preview to get there.

***

### Views and the Layout Builder switch

On the store's **Cart Page**, **Empty Cart Page**, **Checkout Page**, **Login/Register Page**, **Account Page** and **Thank You Page**, the views follow **Layout Builder**. Turn it off and the list of views and its Add button are hidden, and WooCommerce prints the page its own way, whatever view would match.

***

### Headers and footers

Headers and footers work the same way, with their own names. **Header** lists the **Global Header** and any headers you add, and **Footer** the **Global Footer** and any footers you add.

* **Add Header** and **Add Footer** are always in the list. Their dialog has **Title**, **Start from** and **Copy display conditions**, as a view's does.
* A header you add shows where its Display Conditions match. The last one switched on whose conditions match wins, and you drag them to change the order.
* The **Global Header** plays the default view's part, with one difference: it has its own switch. Turn it off and pages no other header matches have no header. The **Global Footer** works the same way.
* A Header or Footer template part with matching conditions takes the place of all of them.

{% content-ref url="../general/header/custom-headers.md" %}
[custom-headers.md](../general/header/custom-headers.md)
{% endcontent-ref %}

{% content-ref url="../general/footer/custom-footers.md" %}
[custom-footers.md](../general/footer/custom-footers.md)
{% endcontent-ref %}

***

### Moving views to another site

**Manage Options** carries your views and their layouts when it exports, imports, resets or transfers the Customizer settings. See [Manage Options in Customizer](../troubleshooting/manage-options-in-customizer.md).
