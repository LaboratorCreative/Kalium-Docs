---
description: >-
  Give some pages a layout of their own: add a view, set where it shows, and
  learn which view wins when two match.
---

# Views

A view is another layout for the same kind of page, shown where its Display Conditions match. With views, one blog category can have its own archive layout, or a group of products a different product page.

Each page the builder lays out starts with one view, its default, which covers every page no other view takes. A view you add has its own layout, an on/off switch and Display Conditions. On an archive, such as **Blog** -> **Archive Page** or **Product Catalog**, it also has its own cards.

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

### Add your first view

A page with one view shows no Add button yet. The first view you add is a copy of the default.

1. Go to **Appearance** -> **Customize** and open the page's section, for example **Blog** -> **Archive Page**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title**, for example "News Archive", and click **Duplicate**.
4. Set where the new view shows (see [Set where a view shows](#set-where-a-view-shows)).
5. Change its layout in the builder.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/views-duplicate-dialog.png" alt="The Duplicate dialog for Default Archive, with its description line, the Title field set to News Archive and the Duplicate button"><figcaption><p>Duplicate a view</p></figcaption></figure>

The copy starts with the default view's layout and its card. The page's section now lists its views: the default first, as a link, then each view you added with its switch, then the Add button.

<figure><img src="../.gitbook/assets/views-list.png" alt="Blog -> Archive Page listing Default Archive, the News Archive view with its switch, and the Add Archive View button"><figcaption><p>Blog -> Archive Page views</p></figcaption></figure>

### Add another view

1. Open the page's section and click the Add button, for example **Add Archive View**.
2. Enter a **Title**.
3. In **Start from**, choose **Blank** or the view to copy. **Blank** starts from the page's default template, and shows the default view's cards until you change them in the new view.
4. Click **Create**.
5. Set where the view shows, change its layout and click **Publish**.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page with one added view, click Add Archive View, and pick the added view in Start from so the Copy display conditions switch shows. Show: the dialog with Title, Start from, Copy display conditions and Create. Caption: "Add Archive View".
{% endhint %}

To copy a view, you can also open it and click **Duplicate** in its title bar.

When you copy a view you added, the dialog offers **Copy display conditions**, off to start with. Leave it off and the copy shows nowhere until you give it conditions, which is the safe way to work on it. Turn it on and the copy goes live at once, ahead of the view it copies.

Adding and duplicating save at once, without **Publish**, and copy the published settings of the view you start from. Publish that view's pending changes first.

### Set where a view shows

A view you add shows nowhere until it has at least one condition.

1. Open the view from the page's list.
2. Scroll to **Display Conditions**, at the end of the section.
3. Click **Add Condition** and build the rule, for example **Taxonomy**, **Is**, **Category Archive** and the category.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/views-display-conditions.png" alt="A custom Archive View's Display Conditions with one rule: Taxonomy, Is, Category Archive and the Magazine category"><figcaption><p>Archive View -> Display Conditions</p></figcaption></figure>

A new condition starts as **General Page**, **Is**, **Entire Site**. A view is checked only on its own kind of page, so in an **Archive Page** view that rule means every archive of the blog. [Display Conditions](display-conditions.md) lists every rule and explains **AND** and **OR**.

### Which view shows

Kalium goes through the views in the order of the list, and the last one that is switched on and whose conditions match wins. When none matches, the default view shows. So put broad views higher and narrow ones lower.

Take two views on **Blog** -> **Archive Page**:

1. "All Archives", with **General Page** **Is** **Entire Site**.
2. "News Archive", below it, with **Taxonomy** **Is** **Category Archive**: News.

The News category shows "News Archive", since both match and it's lower. Every other archive shows "All Archives". Swap the two and "All Archives" wins everywhere.

To change the order, drag a view's switch above or below another in the page's list. The default view always stays first. The new order saves at once and changes which view your live site shows right away.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Archive Page with three added views, one being dragged by its switch. Show: the list of views with the dragged row lifted between two others. Caption: "Drag a view to change the order".
{% endhint %}

### Rename, switch off or delete a view

| To | Do this |
| --- | --- |
| Rename | Open the view and click **Rename** (the pencil) in its title bar. Saves at once |
| Switch off | Turn off the view's switch in the page's list, then click **Publish**. The view keeps its layout and conditions |
| Delete | Open the view and click **Delete** (the bin) in its title bar, then confirm. Its layout and settings go with it, at once |

The default view can't be renamed, switched off or deleted. Six store pages, such as **Cart Page**, have a **Layout Builder** switch above their views: with it off, none of the page's views are used. See [WooCommerce](../post-types/woocommerce/README.md).

### Preview a view

The preview shows the view that wins for the page it's on. **Show Page in Preview** opens a page of that kind, which may belong to another view. To see the view you're editing, browse the preview to a page its conditions match, for example a post in the News category.

### Headers, footers and sidebar styles

Three other lists in the Customizer work the same way, with their own names:

* **Header** lists the **Global Header** and the headers you add with **Add Header**. See [Custom Headers](../general/header/custom-headers.md).
* **Footer** lists the **Global Footer** and the footers you add with **Add Footer**. See [Custom Footers](../general/footer/custom-footers.md).
* **Sidebars** lists the **Global Sidebar Style** and the styles you add with **Add Sidebar Style**. See [Sidebar Styles](../general/sidebars/sidebar-styles.md).

Each has the same dialog, Display Conditions, drag order and last-match-wins rule. Two things differ:

* The **Global Header** and the **Global Footer** have a switch of their own. With it off, pages no other header or footer matches have none.
* A header's or a footer's conditions are checked on every page of the site, where a view is checked only on its own kind of page.

**Header** -> **Mega Menus** has the same dialog and title bar buttons, but a mega menu has no switch and no Display Conditions. It shows under the menu items that pick it. See [Mega Menus](../general/header/mega-menus.md).

Every rule a view, a header or an element can use is on the next page:

{% content-ref url="display-conditions.md" %}
[display-conditions.md](display-conditions.md)
{% endcontent-ref %}
