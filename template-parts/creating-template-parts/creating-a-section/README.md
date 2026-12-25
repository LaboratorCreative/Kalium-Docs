---
description: >-
  Build a section in the block editor, Elementor or WPBakery, choose the pages
  it shows on and place it at a location such as after the header.
---

# Creating a Section

A section is content you build once and print at a spot you choose. The steps below make a sale banner that shows after the header on every page.

<figure><img src="../../../.gitbook/assets/creating-a-section-front-end.png" alt="The sale banner section showing directly below the header on the front end"><figcaption><p>The section below the header</p></figcaption></figure>

### Create a banner after the header

{% stepper %}
{% step %}
#### Create the section

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Sections** tab.
3. Click **Add New**. **Section** is already selected in the dialog.
4. Click **Create Section**.
{% endstep %}

{% step %}
#### Name and build the banner

1. Enter a title, for example *30% Off Summer Sale Banner*.
2. Build the banner in the editor: a message, a button, an image, or a layout of blocks.
{% endstep %}

{% step %}
#### Show it on every page

1. Click the Kalium icon at the top right of the editor. The **Section Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition**. The new condition reads **General Page** -> **Is** -> **Entire Site**, which is what a site-wide banner needs.

<div><figure><img src="../../../.gitbook/assets/conditions.jpg" alt="" width="276"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/conditions-1.jpg" alt="" width="275"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
#### Place it after the header

1. Under **Placement**, click **Add New Location**.
2. In **Location**, choose **Header After**.
{% endstep %}

{% step %}
#### Publish

Click **Publish**, then open any page of your site.

<figure><img src="../../../.gitbook/assets/creating-a-section-editor.png" alt="A section open in the block editor with the Section Settings sidebar; the Kalium icon (1), a display condition (2), the Placement location set to Header After (3) and Publish (4) are marked"><figcaption><p>Section Settings in the block editor</p></figcaption></figure>
{% endstep %}
{% endstepper %}

A placed section needs a condition and a location. With no condition it shows nowhere, and with no location it has no spot to print at.

To show the banner on some pages only, change the condition: [Display Conditions](../../../builder/display-conditions.md) lists every rule.

### Build it in Elementor or WPBakery

Create the section the same way, then switch editors. Elementor Pro isn't needed.

{% tabs %}
{% tab title="Elementor" %}
1. Enter a title and click **Publish**.
2. Click **Edit with Elementor**.
3. Build the section and click **Publish** in Elementor.

<figure><img src="../../../.gitbook/assets/elementor.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/elementorr-1.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="WPBakery" %}
1. Enter a title and click **Publish**.
2. Click **WPBakery Page Builder**.
3. Build the section and click **Update**.

<figure><img src="../../../.gitbook/assets/wpb.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wpb2.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

**Display Conditions**, **Placement** and **Container Settings** stay in the **Section Settings** sidebar of the block editor. Set them before or after you build.

### Placement

<figure><img src="../../../.gitbook/assets/creating-a-section-placement.png" alt="The Placement panel with the Location list open, showing its Head, Body and Header groups, and the target button in the field"><figcaption><p>Placement -> Location</p></figcaption></figure>

* **Location**: where the section prints. The list groups the locations by area: the header, the footer, posts, comments and more.
* **Priority**: `10` by default. When several sections share a location, the lower number prints first.
* **Add New Location**: click it again to print the same section in a second place.

To pick a location by sight, click the **Location** field, then the target icon beside it, and click a spot on a preview of your site. [Placement](../../settings/placement.md) shows how, and lists every location.

The store's pages (product, cart, checkout, account) are built as layouts, and most WooCommerce locations aren't offered to sections. To put a section on one of them, [insert it with the Section element](inserting-a-section.md).

### Container Settings

Kalium wraps a section in an element of its own. **Container Settings** control that wrapper.

<div><figure><img src="../../../.gitbook/assets/container.jpg" alt="" width="277"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/container-settings.jpg" alt="" width="563"><figcaption></figcaption></figure></div>

| Setting | What it does | Default |
| --- | --- | --- |
| **Wrap with Container** | Prints the wrapper. Off, the content prints bare and the three settings below are hidden | On |
| **Visibility** | The devices the section shows on: **Desktop**, **Tablet**, **Mobile** | All three |
| **Container Classes** | Your own CSS classes for the wrapper, separated by spaces | Empty |
| **Tag Name** | The wrapper's HTML tag, such as `section` or `aside` | `div` |

The wrapper sets no width, so a section is as wide as its content. To keep it within your site's content width, enter `container` in **Container Classes**.

If a section shows on your computer and not on your phone, check **Visibility** first.

A section doesn't have to sit at a location. You can also put it inside a page, a layout or a widget.

{% content-ref url="inserting-a-section.md" %}
[inserting-a-section.md](inserting-a-section.md)
{% endcontent-ref %}
