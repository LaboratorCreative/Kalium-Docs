---
description: >-
  Add headers beside the Global Header, choose where each one shows with
  Display Conditions, and see which header a page gets.
---

# Custom Headers

A custom header is a second header, shown only on the pages its Display Conditions match. This page covers adding, duplicating and ordering headers, which header a page gets, the Global Header's switch, Header template parts, and the per-page **Header** setting.

Headers follow the same rules as the views of other layouts, described for every layout on [Views](../../builder/views.md).

***

### The Global Header and custom headers

**Appearance** -> **Customize** -> **Header** lists your headers:

* **Global Header**, always first, with its own switch. It's the header every page gets unless something else takes over.
* Each custom header you add, with its own switch.
* **Add Header**, at the end.

Each header is complete on its own, with its own **Header Layout**, **Sticky Header**, **Transparent Header**, **Mobile Menu**, menu panels and **Style** tab. A custom header also has **Display Conditions**, the last setting of its **General** tab.

<figure><img src="../../.gitbook/assets/custom-headers-list.png" alt="The Header section of the Customizer, listing Global Header, two custom headers named Page Header (4.x) and Shop Header with their switches, and the Add Header button"><figcaption><p>Appearance -> Customize -> Header</p></figcaption></figure>

***

### Add a header

{% stepper %}
{% step %}
#### Open the Add Header dialog

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Add Header**.
{% endstep %}

{% step %}
#### Create the header

1. Enter a **Title**, for example "Shop Header".
2. In **Start from**, choose **Blank**, **Global Header** or one of your custom headers.
3. Optional: turn on **Copy display conditions** to give the new header the same conditions as the header you copy.
4. Click **Create**.

<figure><img src="../../.gitbook/assets/custom-headers-add-header-dialog.png" alt="The Add Header dialog with Shop Header entered as the Title and Global Header chosen in Start from, with Title, Start from and the Create button marked 1 to 3"><figcaption><p>The Add Header dialog</p></figcaption></figure>
{% endstep %}

{% step %}
#### Set it up and publish

1. Set the new header's Display Conditions (see [Set where a header shows](#set-where-a-header-shows)).
2. Change its layout in **Header Layout**.
3. Click **Publish**.
{% endstep %}
{% endstepper %}

The Customizer reloads into the new header's settings.

* **Blank** starts the header from the **Standard** template, with every other setting at its default.
* Choosing a header copies its layout and all its settings, except its switch and its Display Conditions.
* **Copy display conditions** shows only when you start from a custom header, since the Global Header has none.

A new header is switched on as soon as it's created. Until it has Display Conditions, it shows nowhere.

{% hint style="warning" %}
Adding a header saves at once, without **Publish**. The new header copies the **published** settings of the header you start from. If that header has changes you haven't published, publish them first. A copy made with **Copy display conditions** on goes live right away.
{% endhint %}

#### Duplicate a header

1. Open the header, from the **Header** list.
2. Click **Duplicate** (the copy icon) in its title bar.
3. Enter a **Title**.
4. Click **Duplicate**.

The copy has the header's layout and settings, and shows where its Display Conditions match. The **Global Header** can be duplicated too.

***

### Set where a header shows

A custom header shows nowhere until it has at least one condition. Its **Display Conditions** say *No display conditions set. Add at least one condition to show this header.*

1. Open the header, from the **Header** list.
2. In the **General** tab, scroll to **Display Conditions**, at the end.
3. Click **Add Condition**. A new condition starts as **General Page**, **Is**, **Entire Site**, which matches every page.
4. In the first field, choose a group, for example **WooCommerce**.
5. In the second, choose **Is** or **Is Not**.
6. In the third, choose what to match, for example **Shop Archive**. Some choices add a field for a value, such as a page or a category.
7. To add a rule, click **Add Condition** again, then pick **AND** (both must match) or **OR** (either can match).
8. Click **Publish**.

<figure><img src="../../.gitbook/assets/custom-headers-display-conditions.png" alt="The General tab of a custom header named Shop Header, with one display condition set to WooCommerce, Is, Shop Archive; the Add Condition button is marked 1 and the three fields of the rule 2 to 4"><figcaption><p>Display Conditions of a custom header</p></figcaption></figure>

The rules are the ones template parts use:

{% content-ref url="../../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

A header's conditions are checked on every page of the site, so **General Page** **Is** **Entire Site** matches everywhere.

{% hint style="info" %}
**Transparent Header** has Display Conditions of its own. Those decide where the header is transparent, not where it shows. See [Transparent Header](transparent-header.md).
{% endhint %}

***

### Which header shows

On each page, Kalium decides the header in this order:

1. **A Header template part** whose Display Conditions match replaces every header. See [Header template parts](#header-template-parts).
2. **The custom headers**, in the order of the list. **The last one that is switched on and whose conditions match wins.**
3. **The Global Header**, when no custom header matches and its switch is on.
4. **No header**, when no custom header matches and the Global Header is off.

So put broad headers higher in the list and narrow ones lower. For example, take two custom headers:

1. "Store Header", with **General Page** **Is** **Entire Site**.
2. "Landing Header", below it, with a rule matching one page.

That page shows "Landing Header", since both match and it's lower. Every other page shows "Store Header", and the **Global Header** shows nowhere. Swap the two and "Store Header" wins everywhere.

#### Change the order

1. Open **Appearance** -> **Customize** -> **Header**.
2. Drag a custom header's switch above or below another.
3. Release it.

The **Global Header** always stays first.

{% hint style="warning" %}
The new order saves at once, without **Publish**, and changes which header your live site shows right away.
{% endhint %}

***

### The Global Header's switch

The **Global Header** has a switch, like a custom header. Turn it off and click **Publish**, and every page that no custom header matches has no header. Those pages also have no mobile menu and no menu panels, since both belong to the header.

Custom headers aren't affected. A page that one of them matches still shows it.

***

### Header template parts

A template part of the **Header** type replaces Kalium's header on the pages its Display Conditions match. It takes the place of the Global Header and of every custom header there, whatever their order or switches.

Use a Header template part when you want to build the header in Elementor, WPBakery or the block editor instead of the Customizer.

{% content-ref url="../../template-parts/creating-template-parts/replace-the-header.md" %}
[replace-the-header.md](../../template-parts/creating-template-parts/replace-the-header.md)
{% endcontent-ref %}

***

### Hide or show the header on one page

A single page can override which header it gets:

1. Edit the page in the block editor.
2. Open the Kalium sidebar and its **Header** panel.
3. Set **Header** to **Inherit**, **Show** or **Hide**.
4. Click **Save** or **Update**.

| Choice | On this page |
| --- | --- |
| **Inherit** | The header the rules above choose. The default. |
| **Show** | The Global Header shows, even while its switch is off. A custom header that matches the page still wins over it. |
| **Hide** | No header, and with it no mobile menu and no menu panels. |

A Header template part that matches the page still replaces the header, whatever this setting says.

The panel is offered on posts, pages and portfolio items. TODO(verify): whether products show the **Header** panel; the code registers it for products, while products stay in the classic editor (conflict C4).

The same panel holds **Transparent Header**, **Sticky Header** and the page's own logo. See [In-Page Options](in-page-options.md) and [Kalium Sidebar](../../other/kalium-sidebar.md).

***

### Rename, switch off or delete a header

{% tabs %}
{% tab title="Rename" %}
Open the header and click **Rename** (the pencil) in its title bar. Enter the **Title** and click **Save**.
{% endtab %}

{% tab title="Switch off" %}
Turn off the header's switch in the **Header** list, then click **Publish**. The header keeps its layout and conditions, and its pages show the next header that matches, or the Global Header.
{% endtab %}

{% tab title="Delete" %}
Open the header and click **Delete** (the bin) in its title bar, then confirm. Its layout and settings are removed with it, and the Customizer reloads into the **Header** list.
{% endtab %}
{% endtabs %}

The **Global Header** can't be renamed or deleted. It can be switched off.

Rename and Delete, like Add, Duplicate and reordering, save at once. The switch and the Display Conditions save with **Publish**, like the layout.

***

### A custom header's mobile menu

A custom header's **Mobile Menu** starts with **Inherit from Global Header** on, so it shows the Global Header's mobile menu. Turn it off to give the header a mobile menu of its own. See [Mobile Menu](mobile-menu.md).

***

### Preview a header

The preview shows the header that wins for the page it's showing. To see the header you're editing, browse the preview to a page its Display Conditions match. You can click links in the preview to get there.

***

### Moving headers to another site

**Manage Options** carries your custom headers, with their layouts, switches and Display Conditions, when it exports, imports or transfers the Customizer settings. A reset removes every custom header. See [Manage Options in Customizer](../../troubleshooting/manage-options-in-customizer.md).
