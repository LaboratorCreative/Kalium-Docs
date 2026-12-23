---
description: >-
  Build a section, place it at a location on your pages, and insert it with the
  builder, a block, a widget or a shortcode.
---

# Creating a Section

A section is content you build once and show at a spot you choose, such as after the header or below a post. This page walks through a site-wide banner, then covers Placement, Container Settings and the other ways to show a section.

***

### Create a banner after the header

This example builds a sale banner that shows after the header on every page.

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
2. Under **Display Conditions**, click **Add Condition**.
3. Set the condition to **General Page** -> **Is** -> **Entire Site**.

<div><figure><img src="../../../.gitbook/assets/conditions.jpg" alt="" width="276"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/conditions-1.jpg" alt="" width="275"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
#### Place it after the header

1. Under **Placement**, click **Add New Location**.
2. In **Location**, choose **Header After**.
{% endstep %}

{% step %}
#### Publish

Click **Publish**.

<figure><img src="../../../.gitbook/assets/creating-a-section-editor.png" alt="A section open in the block editor with the Section Settings sidebar; the Kalium icon (1), a display condition (2), the Placement location set to Header After (3) and Publish (4) are marked"><figcaption><p>Section Settings in the block editor</p></figcaption></figure>
{% endstep %}
{% endstepper %}

The banner now shows after the header on every page.

<figure><img src="../../../.gitbook/assets/creating-a-section-front-end.png" alt="The sale banner section showing directly below the header on the front end"><figcaption><p>The section below the header</p></figcaption></figure>

{% hint style="info" %}
A placed section needs both at least one display condition and at least one location. Without conditions it shows nowhere.
{% endhint %}

You can build the section with Elementor or WPBakery instead of the block editor:

{% content-ref url="creating-a-section-with-elementor.md" %}
[creating-a-section-with-elementor.md](creating-a-section-with-elementor.md)
{% endcontent-ref %}

{% content-ref url="creating-a-section-with-wpbakery.md" %}
[creating-a-section-with-wpbakery.md](creating-a-section-with-wpbakery.md)
{% endcontent-ref %}

Display conditions can combine several rules with **AND** and **OR**. [Display Conditions](../../settings/display-conditions.md) covers every rule.

***

### Placement

**Placement** decides where on the page the section prints. It's offered for sections and snippets only.

<figure><img src="../../../.gitbook/assets/creating-a-section-placement.png" alt="The Placement panel with the Location list open, showing its Head, Body and Header groups, and the target button in the field"><figcaption><p>Placement -> Location</p></figcaption></figure>

* **Location**: the list groups the locations by area, such as the header, the footer, posts and the store. Click **Add New Location** again to show the same section in more places.
* **Target button**: click the field, then the target icon beside it (**Open hook location selector**). The **Hook Location Selector** opens a preview of your site with the locations marked. Click one to choose it.
* **Custom Location**: enter a hook name that isn't listed. It must exist in your theme or a plugin.
* **Priority**: `10` by default. When several sections share a location, lower numbers print first: a section at `5` prints before one at `10`.

{% hint style="info" %}
Add `?view-theme-hooks=1` to a page's address while you're logged in as an administrator to see the locations marked on the front end.
{% endhint %}

{% content-ref url="../../settings/placement.md" %}
[placement.md](../../settings/placement.md)
{% endcontent-ref %}

#### Sections on store pages

The store's pages, such as a product page, the cart and checkout, are laid out with the builder. Their layouts don't print a section placed at a WooCommerce location they lay out, so those locations aren't offered to sections. To put a section on a store page, add the builder's **Section** element to its layout instead.

**Size Guide**, in the **WooCommerce - Single** group, is an exception: a section placed there is a product's [size guide](../../../post-types/woocommerce/general-settings/size-guide.md), and opens from a link on the product's page. Without display conditions, it's the guide of every product no other guide matches.

{% content-ref url="placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### Container Settings

**Container Settings** decide how the section is wrapped.

<div><figure><img src="../../../.gitbook/assets/container.jpg" alt="" width="277"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/container-settings.jpg" alt="" width="563"><figcaption></figcaption></figure></div>

* **Wrap with Container**: on by default. Turn it off to print the content without a wrapper. The settings below apply only while it's on.
* **Visibility**: the devices the section shows on: **Desktop**, **Tablet** and **Mobile**.
* **Container Classes**: your own classes for the wrapper. Enter `container` to keep the content within your site's width.
* **Tag Name**: the HTML tag of the wrapper, such as `section` or `aside`. Empty means `div`.

{% content-ref url="../../settings/container-settings.md" %}
[container-settings.md](../../settings/container-settings.md)
{% endcontent-ref %}

***

### Other ways to show a section

Besides Placement, you can insert a section exactly where you want it:

| Where | How |
| --- | --- |
| A builder layout or header | The builder's **Section** element |
| A page or post in the block editor | The **Content Section** block |
| An Elementor page | The **Content Section** widget |
| A WPBakery page | The **Content Section** element |
| A widget, or anywhere shortcodes run | `[kalium_section]` |

Inserted this way, a section shows wherever you put it. Its display conditions are checked only when you ask: **Respect Its Conditions** in the Section element, **Check Conditions** in the block, **Check Display Conditions** in the Elementor widget and the WPBakery element, and `check_conditions="yes"` in the shortcode.

Only sections can be inserted. Headers, footers and pages replace part of the site instead.

{% tabs %}
{% tab title="The Section element" %}
The builder's **Section** element places a section inside a layout, such as Page Layout, the blog's pages or a store page, and in the header, footer and menu panels.

{% content-ref url="placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](placing-a-section-with-the-builder.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="The Content Section block" %}
1. Edit a page or post in the block editor.
2. Type `/` or click **+** to add a block.
3. Search for **Content Section** and choose it.
4. In the block's **Select Section** panel, choose the section in **Display Section**.
5. Optional: turn **Check Conditions** on if the section should show only where its display conditions match.
6. Save the page.

<figure><img src="../../../.gitbook/assets/gutenberg-1.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/creating-a-section-content-section-block.png" alt="The Content Section block selected in the block editor, with Display Section (1) and Check Conditions (2) marked and the Edit Section button"><figcaption><p>Content Section block</p></figcaption></figure>

**Edit Section** opens the chosen section in a new tab.
{% endtab %}

{% tab title="The shortcode" %}
```
[kalium_section id="123"]
```

The **Shortcode** column of **Kalium** -> **Template Parts** shows each section's shortcode with its ID. Paste it into a widget, a custom HTML area, or any plugin field that runs shortcodes.

Add `check_conditions` to decide whether the section's display conditions apply:

* `check_conditions="yes"`: the section shows only where its display conditions match.
* `check_conditions="no"`: the section shows wherever the shortcode is. This is the default.

```
[kalium_section id="123" check_conditions="yes"]
```
{% endtab %}
{% endtabs %}
