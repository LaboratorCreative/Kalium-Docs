---
description: >-
  Add your social profile links once in the Customizer, keep more than one set
  as groups, and show them with the Social Icons element, block or shortcode.
---

# Social Icons

Your social profile links live in one place, and every Social Icons element, block and shortcode shows them from there. This page covers adding icons, social icons groups, and the ways to show a group on your site.

***

### Add your social icons

1. Go to **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Add Element** below the list.
3. Pick a network, for example **Facebook**. You can search the list.
4. In the icon's settings, enter the **Link**.
5. Click **Publish**.

<figure><img src="../.gitbook/assets/social-icons-network-picker.png" alt="General -> Social Icons with Facebook, Instagram, YouTube and LinkedIn in the list, and the network picker open below Add Element with its search field"><figcaption><p>General -> Social Icons</p></figcaption></figure>

A new site starts with **Facebook**, **Instagram** and **Twitter**, linked to `#facebook`, `#instagram` and `#twitter`. Replace the links with your own, or remove the icons you don't use.

To change an icon later, click its name. Drag icons to change their order. You can add the same network more than once.

#### An icon's settings

<figure><img src="../.gitbook/assets/Social Icon Label and Link.jpg" alt="" width="319"><figcaption><p>An icon's settings</p></figcaption></figure>

* **Label**: the text shown when an element shows labels. Empty, it's the network's name.
* **Link**: the profile's address. For **Email** it's the email address, and for **Phone** the phone number.
* **Brand Color**: the network's color, used wherever an element's **Brand Color** covers a color, or a shortcode's color is `brand`. It starts on the network's official color.

More than 40 networks are listed. If yours isn't, pick **Custom Icon** at the end of the list, then choose **Upload Icon** to use an image or SVG from the media library, or **Inline HTML** to paste SVG code.

***

### Social icons groups

A group is another set of icons, with its own networks and links. Use one when, for example, the footer should link to other profiles than the header.

The icons you add first are the **Global Social Icons**. Every element, block and shortcode shows them unless you pick another group.

#### Add your first group

1. Go to **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title**, for example "Footer Icons".
4. Click **Duplicate**.
5. Change the new group's icons and links.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/social-icons-duplicate-dialog.png" alt="The Duplicate Global Social Icons dialog, with the Title "Footer Icons", its help text, and the Cancel and Duplicate buttons"><figcaption><p>Duplicate a social icons group</p></figcaption></figure>

The Customizer reloads into the new group. From now on, **Social Icons** lists **Global Social Icons** and each group, with an **Add Social Icons Group** button below them.

<figure><img src="../.gitbook/assets/social-icons-groups.png" alt="General -> Social Icons listing Global Social Icons, a group named Footer Icons, and the Add Social Icons Group button"><figcaption><p>Social icons groups</p></figcaption></figure>

#### Add another group

1. Open **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Add Social Icons Group**.
3. Enter a **Title**.
4. In **Start from**, choose **Blank**, or the group to copy.
5. Click **Create**.

**Blank** starts with the same three icons as a new site. A copy starts with the icons of the group you picked.

{% hint style="warning" %}
Adding and duplicating save at once, without **Publish**. The new group copies the **published** icons of the group you start from, so publish your changes first.
{% endhint %}

#### Rename or delete a group

Open the group and use the buttons in its title bar:

* **Rename** (the pencil): enter the **Title** and click **Save**.
* **Delete** (the bin): confirm to remove the group and its icons.

Both save at once. **Global Social Icons** can't be renamed or deleted.

When you delete a group, every element, block and shortcode that showed it shows the **Global Social Icons** instead.

#### The group number

Each group has a number, shown as **Social Icons Group** below its icons, with a shortcode example such as `[kalium_social_icons group="2"]`. The shortcode uses this number. A new group never takes a deleted group's number.

***

### Show your icons

| Where | How |
| --- | --- |
| Header, footer, menu panels and page layouts | The builder's **Social Icons** element |
| Block editor pages and posts | The **Social Icons** block |
| Text fields that run shortcodes | `[kalium_social_icons]` |
| WPBakery pages | **Social Networks** (Global only), or the shortcode in a **Text Block** |

{% tabs %}
{% tab title="The Social Icons element" %}
Add a **Social Icons** element in the builder, then set it up:

* **Content** tab: **Group** and **Display**, what each network shows: **Icon** (the default), **Label** or **Both**. The **Links** section has **Open in New Tab** (on by default) and **Nofollow**.
* **Style** tab, **Icons** section: **Gap**, and **Icon Size** while the icon shows.
* **Style** tab, **Color** section: **Color** and, while labels show, **Label Color**, each with a **Normal** and a **Hover** color. **Brand Color** uses each icon's **Brand Color** in the states you pick: **None**, **Normal**, **Hover** or **Both**.
* **Style** tab, **Shape** section, while the icon shows: **Shape** (**None**, **Circle** or **Square**), **Radius** for a **Square**, and for a shaped icon **Padding**, **Fill** (**Solid** or **Outline**), **Shape Color** and its own **Brand Color**.

**Padding** is the space between the icon and the edge of its shape. Left empty, it's 0.55em, so it grows with **Icon Size**.

A color left empty takes the color around the element, and an empty **Label Color** the icons' color. With no **Shape Color**, a **Solid** shape is filled with the page background color and an **Outline** ring takes the icon's color.

In a header, the **Style** tab adds **Sticky Header** and **Transparent Header** sections while that header's sticky or transparent header is on.

<figure><img src="../.gitbook/assets/social-icons-footer-element-style.png" alt="A Social Icons element selected in the footer builder, with the Style tab open on the Icons section showing Gap and Icon Size, and the Color and Shape sections below"><figcaption><p>Social Icons element, Style tab</p></figcaption></figure>

A group without icons shows nothing.

An element saved in Kalium 4 is read in these settings. Two of its looks have none: **Icon** and **Label** both off now shows the icons, and a **Brand** label color follows the icons' color.

The settings every element shares are covered in [Element Settings](../builder/element-settings.md), and the element in [Elements](../builder/elements.md#social-icons).
{% endtab %}

{% tab title="The Social Icons block" %}
In the block editor, add the **Social Icons** block from the **Kalium** category. It has the element's settings, except the **Sticky Header** and **Transparent Header** colors. See [The WordPress Block Editor](page-builders/block-editor.md#the-social-icons-block).
{% endtab %}

{% tab title="The shortcode" %}
`[kalium_social_icons]` shows the **Global Social Icons**. Add `group` with a group's number to show that group:

```
[kalium_social_icons group="2" shape="circle" color="brand"]
```

The attributes set the look, like the element's settings. They're listed in [Shortcodes](shortcodes.md), with the Kalium 4 attributes that still work.
{% endtab %}
{% endtabs %}
