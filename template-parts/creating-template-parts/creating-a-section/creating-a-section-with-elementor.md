---
description: Build a section with Elementor, without Elementor Pro, and insert it with the Content Section widget.
---

# Creating a Section with Elementor

Template parts open in Elementor like any page, so you can design a section with it and show it anywhere on your site, without **Elementor Pro**. This page covers building the section and inserting it with the **Content Section** widget.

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
#### Publish and open Elementor

1. Enter a title, for example *30% Off Banner*.
2. Click **Publish**.
3. Click **Edit with Elementor**.

<figure><img src="../../../.gitbook/assets/elementor.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Build it in Elementor

1. Build the section in Elementor.
2. Click **Publish** in Elementor.

<figure><img src="../../../.gitbook/assets/elementorr-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

**Display Conditions**, **Placement** and **Container Settings** work the same as for a section built in the block editor. Set them in the block editor's **Section Settings** sidebar, before or after you build. See [Creating a Section](README.md).

In **Kalium** -> **Template Parts**, Elementor marks the section with an **Elementor** label after its title.

{% hint style="info" %}
If **Edit with Elementor** doesn't show, go to **Elementor** -> **Settings**, check **Template Parts** under **Post Types**, and click **Save Changes**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/elementor-1.jpg" alt=""><figcaption></figcaption></figure>

TODO(verify): whether the Post Types checkbox is needed at all. Kalium adds Elementor support to template parts itself (`add_elementor_support()`), so the button may show with the box unchecked.

***

### Insert the section with the Content Section widget

The **Content Section** widget places a section in an Elementor page, with no Placement needed.

1. Edit a page with Elementor.
2. In the elements panel, search for **Content Section**. It's in the **Kalium** category.
3. Drag it to its place in the layout.
4. In **Display Section**, choose the section.
5. Optional: set **Check Display Conditions** to **Yes**.
6. Click **Publish**.

<figure><img src="../../../.gitbook/assets/elementor-2.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/creating-a-section-with-elementor-widget.png" alt="The Content Section widget panel in Elementor, with Display Section (1) and Check Display Conditions (2) marked and the Edit Section button"><figcaption><p>Content Section widget in Elementor</p></figcaption></figure>

The widget's **Section** panel holds:

* **Display Section**: the section to show.
* **Edit Section**: opens the chosen section in a new tab. It shows once a section is chosen.
* **Check Display Conditions**: *Check if this section should be visible based on its Display Conditions.* Off by default, so the section shows wherever you place it. Turned on, the section's own conditions decide, so a section with no conditions shows nowhere.

To place a section in a Kalium builder layout instead, such as a store page, see [Placing a Section with the Builder](placing-a-section-with-the-builder.md).
