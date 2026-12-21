---
description: >-
  Add footers of your own, choose where each one shows with Display
  Conditions, and see which footer a page gets.
---

# Custom Footers

A custom footer is a footer you add beside the **Global Footer**, shown where its Display Conditions match. This page covers adding, duplicating, renaming and deleting footers, their conditions and order, which footer wins on a page, and how Footer template parts and a page's own Footer setting fit in.

Footers work like the views of a page layout. The rules they share are on [Views](../../builder/views.md).

***

### Add a footer

{% stepper %}
{% step %}
#### Open the Add Footer dialog

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Click **Add Footer**.
{% endstep %}

{% step %}
#### Create the footer

1. Enter a **Title**, for example "Shop Footer".
2. In **Start from**, choose **Blank**, **Global Footer** or a footer you added.
3. Optional: turn on **Copy display conditions** to give the new footer the same conditions as the one you copy.
4. Click **Create**.

<figure><img src="../../.gitbook/assets/custom-footers-add-footer-dialog.png" alt="The Add Footer dialog with the Title "Shop Footer", Start from set to Blank, and the Cancel and Create buttons"><figcaption><p>Add Footer</p></figcaption></figure>
{% endstep %}

{% step %}
#### Set it up and publish

1. Set the new footer's Display Conditions (see [Set where a footer shows](#set-where-a-footer-shows)).
2. Change its layout in the builder under the preview.
3. Click **Publish**.
{% endstep %}
{% endstepper %}

The Customizer reloads into the new footer's settings.

* **Blank** starts the footer from the **Standard** template, with the default colors. It doesn't take the Global Footer's layout or colors.
* **Copying a footer** copies its layout, its **Fixed Footer** settings and its **Style** tab.
* **Copy display conditions** shows only when you start from a footer you added, since the Global Footer has no conditions.

{% hint style="warning" %}
Adding a footer saves at once, without **Publish**, and copies the **published** settings of the footer you start from. Publish your changes to that footer first. A copy made with **Copy display conditions** on is live right away.
{% endhint %}

#### Duplicate a footer

1. Open the footer, for example **Global Footer**.
2. Click **Duplicate** (the copy icon) in the title bar.
3. Enter a **Title**.
4. Optional: on a footer you added, turn on **Copy display conditions**.
5. Click **Duplicate**.
6. Set the copy's Display Conditions, if you didn't copy them.
7. Click **Publish**.

The copy takes the footer's layout and settings. It takes the Display Conditions only with **Copy display conditions** on.

***

### Set where a footer shows

A footer you add shows nowhere until it has at least one condition. Until then its settings say *No display conditions set. Add at least one condition to show this footer.*

1. Open the footer.
2. Scroll to **Display Conditions**, at the end of the **General** tab.
3. Click **Add Condition**. A new condition starts as **General Page**, **Is**, **Entire Site**, which matches every page.
4. In the first field, choose a group, for example **WooCommerce**.
5. In the second, choose **Is** or **Is Not**.
6. In the third, choose what to match, for example **Checkout Page**. Some choices add a field for a value, such as a page or a category.
7. To add a rule, click **Add Condition** again, then pick **AND** (both must match) or **OR** (either can match).
8. Click **Publish**.

<figure><img src="../../.gitbook/assets/custom-footers-display-conditions.png" alt="A custom footer named Shop Footer, General tab, with Display Conditions holding one rule: WooCommerce, Is, Checkout Page, and the Add Condition button below it"><figcaption><p>Display Conditions</p></figcaption></figure>

The rules are the ones a template part uses, with the same groups and values:

{% content-ref url="../../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

***

### Which footer shows

On each page, Kalium picks one footer:

1. **A Footer template part** whose conditions match the page replaces every footer of the Customizer.
2. Otherwise, **the last footer you added** that is switched on and whose conditions match. The list's order decides which one is last.
3. Otherwise, **the Global Footer**, while its switch is on.
4. Otherwise, the page has no footer.

So put broad footers higher in the list and narrow ones lower. For example, take two footers:

1. "Members Footer", with **User** -> **Logged In** **Is**.
2. "Checkout Footer", below it, with **WooCommerce** -> **Checkout Page** **Is**.

A logged-in customer on the Checkout page gets "Checkout Footer", since both match and it's lower. On every other page, logged-in visitors get "Members Footer", and everyone else the **Global Footer**. Swap the two and logged-in customers get "Members Footer" on the Checkout page too.

A page's own **Footer** setting can change this. See [A page's Footer setting](#a-pages-footer-setting).

#### Change the order

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Drag a footer's switch above or below another.
3. Release it.

The **Global Footer** always stays first.

{% hint style="warning" %}
The new order saves at once, without **Publish**, and changes which footer your live site shows right away.
{% endhint %}

***

### Switch off, rename or delete a footer

{% tabs %}
{% tab title="Switch off" %}
Turn off the footer's switch in the **Footer** list, then click **Publish**. The footer keeps its layout and conditions, and its pages show the next footer that matches. While a footer is off, clicking its name doesn't open it. Turn it back on to edit it.
{% endtab %}

{% tab title="Rename" %}
Open the footer and click **Rename** (the pencil) in its title bar. Enter the **Title** and click **Save**.
{% endtab %}

{% tab title="Delete" %}
Open the footer and click **Delete** (the bin) in its title bar, then confirm. Its layout and settings are removed with it, and the Customizer reloads into the **Footer** list.
{% endtab %}
{% endtabs %}

Rename and Delete, like Add, Duplicate and reordering, save at once. The switch and the Display Conditions save with **Publish**, like the layout.

#### The Global Footer

The **Global Footer** can't be renamed, deleted or moved, and has no Display Conditions. It has a switch: turn it off and pages that no other footer matches have no footer. Its title bar offers **Duplicate** only.

***

### A page's Footer setting

Each page, post and portfolio item has a **Footer** setting in the Kalium sidebar of the block editor, in its **Footer** panel:

* **Inherit**, the default: the page follows [Which footer shows](#which-footer-shows).
* **Hide**: the page shows no footer from the Customizer. A Footer template part that matches the page still shows.
* **Show**: the **Global Footer** shows on the page even while its switch is off. A footer you added whose conditions match still takes its place, and a matching Footer template part still replaces both.

See [Hide the footer on one page](README.md#hide-the-footer-on-one-page) for the steps.

***

### Footer template parts

A Footer template part is a footer built as ordinary content in **Kalium** -> **Template Parts**, with the block editor, Elementor or WPBakery. On the pages its conditions match, it replaces the footers of the Customizer, the Global Footer and the ones you added alike.

{% content-ref url="../../template-parts/creating-template-parts/replace-the-footer.md" %}
[replace-the-footer.md](../../template-parts/creating-template-parts/replace-the-footer.md)
{% endcontent-ref %}

***

### Preview a footer

The preview shows the footer that wins for the page it's showing, which may not be the footer you're editing. Browse the preview to a page the footer's conditions match. You can click links in the preview to get there.

To open the footer a page shows, point at the footer in the preview and click the edit button that appears over it.

***

### Moving footers to another site

**Manage Options** carries your footers, with their layouts, switches and conditions, when it exports, imports, resets or transfers the Customizer settings. See [Manage Options in Customizer](../../troubleshooting/manage-options-in-customizer.md).

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}
