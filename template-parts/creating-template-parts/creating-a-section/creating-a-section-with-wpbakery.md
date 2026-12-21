---
description: Build a section with WPBakery Page Builder and insert it with the Content Section element.
---

# Creating a Section with WPBakery

WPBakery Page Builder, bundled with Kalium, can build template parts. This page covers building a section with it and inserting the section with the **Content Section** element.

***

### Build the section

{% stepper %}
{% step %}
#### Create the section

1. Go to **Kalium** -> **Template Parts**.
2. Click **Add New**.
3. Click **Section**, then **Create Section**.
{% endstep %}

{% step %}
#### Publish and switch to WPBakery

1. Enter a title, for example *Summer Sale - 20% Off*.
2. Click **Publish**.
3. Click **WPBakery Page Builder** to switch the section to WPBakery.

<figure><img src="../../../.gitbook/assets/wpb.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Build it in WPBakery

1. Build the section.
2. Click **Update**.

<figure><img src="../../../.gitbook/assets/wpb2.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

**Display Conditions**, **Placement** and **Container Settings** work the same as for a section built in the block editor. See [Creating a Section](README.md).

{% hint style="info" %}
Template parts are among WPBakery's default post types. If the WPBakery button doesn't show, go to **WPBakery** -> **Role Manager** and make sure template parts are allowed under **Post Types**.
{% endhint %}

***

### Insert the section with the Content Section element

The **Content Section** element places a section in a WPBakery page, with no Placement needed.

1. Edit a page with WPBakery.
2. Click **Add Element**.
3. Open the **Laborator** tab, or search for **Content Section**, and click it.
4. In **Display Section**, choose the section.
5. Optional: check **Check Display Conditions**.
6. Click **Save Changes**.
7. Click **Update**.

<figure><img src="../../../.gitbook/assets/creating-a-section-with-wpbakery-add-element.png" alt="WPBakery Add Element dialog with the Laborator tab (1) and the Content Section element (2) marked"><figcaption><p>WPBakery -> Add Element -> Laborator</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/wpb-1.jpg" alt=""><figcaption></figcaption></figure>

The element's settings:

* **Display Section**: the section to show.
* **Check Display Conditions**: *Check if this section should be visible based on its Display Conditions.* Off by default, so the section shows wherever you place it. Checked, the section's own conditions decide, so a section with no conditions shows nowhere.

To place a section in a Kalium builder layout instead, such as a store page, see [Placing a Section with the Builder](placing-a-section-with-the-builder.md).
